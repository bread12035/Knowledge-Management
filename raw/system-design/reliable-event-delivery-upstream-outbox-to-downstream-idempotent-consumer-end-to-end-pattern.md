---
source_project: system design & code style
source_file: claude/reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern.md
title: 端到端可靠事件：上游怎麼穩定地發，下游怎麼穩定地收
first_exported: 2026-12-13
updated: 2026-12-13
---
---
name: reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern
aliases: [端到端可靠事件, 上游穩定發送下游穩定接收, outbox relay 到 idempotent consumer, event dispatcher 設計, webhook 可靠送達, at-least-once 加冪等, effectively-once, 上游下游連起來]
date: 2026-12-11
sources: [https://claude.ai/code/session_01BNEgqBQoq8DmAV4SQvGhhf]
related: [[webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison]], [[transactional-outbox-lease-reaper-idempotent-consumer-pattern]], [[webhook-idempotent-worker-outbox-pattern]], [[saga-vs-transaction-compensation-comparison]], [[saga-outbox-idempotent-escalation-checkout-pattern]], [[pubsub-vs-nats-jetstream-comparison]], [[scanner-executor-timingwheel-nooa-pattern]]
---

# 端到端可靠事件：上游怎麼穩定地發，下游怎麼穩定地收

## 一句話版本

上游保證**不丟**（outbox、relay、lease + reaper），所以會**重複**送。下游保證**只生效一次**（驗證、去重、補償）。兩半要一起設計，缺一半都不安全。

## 為什麼需要它（why）

情境：訂單 7 在上游變成 paid。下游要執行 B（例如出貨）。
問題：從「上游改資料」到「下游做完 B」，中間有很多會壞的地方。
之前的討論把上游（outbox、relay、lease + reaper）和下游（去重、Saga）分開講。這份把它們接成一條線。

## 它是什麼（what）

- **Outbox**：業務資料與要發的事件，寫進同一個 DB transaction。
- **Relay**：從 outbox 領出事件並送出的 worker。
- **Lease**：領工作時設的有效期限。**Reaper**：到期沒 ack，就把工作放回去。
- **At-least-once**（至少送一次）：寧可重複，不可丟失。
- **Idempotent consumer**（冪等消費）：用 `event_id` 去重，重複的事件只生效一次。
- **Effectively-once**（實質只一次）：at-least-once 加冪等，得到的業務效果。
- **Saga**：跨服務流程拆成多個小交易，失敗時用補償動作抵銷。
- **Dead letter**：重試用盡後，放一邊交給人處理的事件。

## 怎麼運作（how）

小例子：訂單 7 paid，事件 `e1`，下游要出貨。

**上游（保證不丟）**
- Step 1：一個 transaction 同時改 `orders` 與寫 `outbox(e1)`。
- Step 2：Relay 用 `FOR UPDATE SKIP LOCKED` 領走 e1，設 lease（例：10 秒）。
- Step 3：Relay 送出 e1，之後才標 `sent_at`。
- Step 4：Relay 當機，沒標到。Lease 到期，reaper 放回 e1。別的 relay 重送 e1。

**傳輸（webhook 或 queue）**
- Webhook：下游回 200 才算收到。沒收到就重送。
- Queue（例：Pub/Sub）：`ack` 才刪除。沒回應，等 ack deadline 後重送。重試用盡進 dead letter。

**下游（保證只生效一次）**
- Step 5：驗簽。每一層都自己驗，不相信上一層。
- Step 6：在同一個 transaction 寫 `processed(e1)` 與業務結果。撞主鍵就是重複，直接 ack。
- Step 7：Transaction 成功後才 ack 或回 200。
- Step 8：Monitor 執行 B。B 若跨多個服務，用 Saga：失敗先重試，用盡就反向補償，補償也失敗就進 dead letter 交人。B 若要在未來某時間執行，排進排程表，由 Executor 睡到那一刻觸發。

結果：e1 被送了兩次，B 只執行一次。

## 壞掉的點，由誰負責

| 壞掉的點 | 誰負責 | 保證 |
|---|---|---|
| 資料改了，事件沒記下來 | 上游 outbox | 同一 transaction，同生共死 |
| Relay 領了工作就當機 | 上游 lease + reaper | 到期放回，不卡住 |
| 送出了，但標記前當機 | 上游「先送再標」 | 只會重複，不會丟 |
| 重複送達 | 下游 `event_id` 去重 | 只生效一次 |
| 偽造請求 | 下游每層驗證 | 不信任來源宣稱 |
| 下游處理失敗 | 傳輸的重送與 dead letter | 不卡住主流程 |
| B 跨服務做到一半失敗 | 下游 Saga 補償 | 回到一致狀態 |
| 補償也失敗 | dead letter 加人 | 最後一道防線 |

## 決定與規則

- `[決定]` 每一層都自己驗 token，不相信上一層。（既有決定，2026-12-02）
- `[建議]` 上游的原則：寧可重複，不可丟失。所以 relay 順序是「先送，再標 `sent_at`」。（wiki 討論結論）
- `[建議]` 上游「放心重送」的前提，是下游一定要冪等。兩半要一起設計。
- `[建議]` 去重記錄與業務結果在同一個 transaction，之後才 ack。否則會出現「做了但沒記」或「記了但沒做」。
- `[建議]` 只在 CAS 影響 1 列（狀態真的變了）時才寫 outbox。`event_id` 在寫入時產生一次，重送沿用。
- `[建議]` Saga 的每一步，都用 outbox 發下一步，並帶 idempotency key（例：`{order}:{step}`）。
- `[建議]` 補償是新的業務動作，不是 rollback。補償也要能重複執行。
- `[建議]` 規模小時，用 Postgres 的 outbox 加輪詢 relay。跨團隊或高吞吐才用 Pub/Sub、NATS JetStream、Kafka。（元件表的判斷）
- `[未查證]` Pub/Sub 的 ack deadline 預設 10 秒，重試用盡後進 dead letter topic。取自先前討論，這次沒對照官方文件。

## 容易搞錯 / 失敗診斷

- 症狀：以為 outbox 保證不重複。原因：它保證不丟，不保證不重複。修法：下游一定要去重。
- 症狀：只做了上游，沒做下游去重。原因：重送一定會發生。修法：下游補 `processed_events`，主鍵 `(consumer, event_id)`。
- 症狀：事件丟了。原因：先 ack（或先回 200）再處理，處理中當機。修法：處理成功並寫完 `processed` 之後才 ack。
- 症狀：relay「先標 `sent_at` 再送」，當機後事件永遠丟失。原因：順序反了。修法：先送，再標。
- 症狀：同一個事件被處理兩次。原因：Lease 太短，處理還沒完成就被放回。修法：Lease 大於正常處理時間，且下游冪等。
- 症狀：以為有了 Saga 就不需要 outbox。原因：Saga 只定義「做什麼、怎麼補償」，不保證「下一步事件一定發出」。修法：每一步用 outbox 發下一步。
- 症狀：以為 webhook 與 queue 的設計完全不同。原因：只看到傳輸方式不同。修法：兩者的保證相同，都是 at-least-once。差別只在 ack 的方式（HTTP 200 或 `ack`）。

## 待決與下一步

- `[待決]` Lease 與 ack deadline 該設多長。目前只有原則：大於正常處理時間。
- `[待決]` 事件要帶完整資料，還是只帶 ID 讓下游回查。
- `[待決]` 對外發 webhook 時，重試間隔與退避怎麼設。
- `[待決]` 簽章防重放（例如檢查時間戳）。
- `[待決]` `processed_events` 要保留多久。
- 下一步：寫一個可執行的小範例，把 outbox、relay 當機、重送、下游去重連在一起跑，驗證「重複送、只生效一次」。

---
source_project: system design & code style
source_file: claude/webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison.md
title: 下游怎麼收 event 並執行任務：Webhook、cronjob polling、Scanner + Executor
first_exported: 2026-12-13
updated: 2026-12-13
---
---
name: webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison
aliases: [webhook 推送, cronjob polling, scanner executor event timer, 下游怎麼收 event, 推 vs 拉 vs 計時, push pull timer, outbox relay webhook]
date: 2026-12-11
sources: [https://claude.ai/code/session_01BNEgqBQoq8DmAV4SQvGhhf]
related: [[reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern]], [[event-trigger-cronjob-vs-db-polling-notify-deadline-comparison]], [[scanner-executor-timingwheel-nooa-pattern]], [[webhook-idempotent-worker-outbox-pattern]], [[transactional-outbox-lease-reaper-idempotent-consumer-pattern]], [[dunning-retry-webhook-idempotent-timingwheel-pattern]]
---

# 下游怎麼收 event 並執行任務：Webhook、cronjob polling、Scanner + Executor

## 一句話版本

下游收到「該做 B 了」的方式有三種：上游推給你（webhook）、你定期去問（cronjob polling）、你知道時間所以睡到那一刻（Scanner + Executor）。三種的差別是：**誰發現有事要做**。

## 為什麼需要它（why）

情境：A 發生，下游要做 B。
問題：下游怎麼知道 A 發生了？選錯方式，會晚到、空轉，或漏掉事件。

## 它是什麼（what）

- **Webhook**：事件發生的一方，用 HTTP 把事件推到對方的 URL。它像是「快遞按門鈴」。不同處：門鈴可能響兩次，也可能有人亂按。
- **Cronjob polling**（輪詢）：下游定期去查「有新工作嗎」。它像是「每小時自己下樓看信箱」。
- **Scanner + Executor**：Scanner 讓排程表貼近現實。Executor 用 **min-heap**（最小堆積，堆頂是最早的事件）睡到下一個事件才醒。它像是「設鬧鐘」。不同處：鬧鐘不會自己改時間，所以要有 Scanner 更新。
- **Outbox**：業務資料與要發的事件，寫進同一個 DB transaction。**Relay** 再把它送出去。
- **Idempotent consumer**（冪等消費）：用事件 ID 去重，重複的事件只生效一次。

## 怎麼運作（how）

### 做法 A：上游發 webhook（推）

上游（發送方）：
- Step 1：一個 transaction 同時改業務資料與寫 `outbox` 一列。
- Step 2：Relay 領走 outbox 的列，送出 webhook。
- Step 3：送成功後才標 `sent_at`。當機會重送，所以下游要去重。

下游（接收方）：
- Step 1：Gateway 驗簽。
- Step 2：Worker 查 `event_id`。重複就 ack。新事件在同一 transaction 寫「已處理」與業務結果。
- Step 3：先回 200，處理丟背景。
- Step 4：Monitor 做業務判斷，執行 B。

小例子：
- 輸入：`{event_id: e1, order: 7, status: paid}`。
- 第一次：訂單 7 改 paid，記下 e1，觸發出貨。
- e1 又送一次：查到已處理，直接 ack，不重做。

DB 自己不會發 webhook。DB 只記下事實（outbox）。送出的是 relay。

### 做法 B：下游 cronjob polling（拉）

- Step 1：Cron 每 N 分鐘醒來。
- Step 2：查「新的或到期的」列。例：`status = pending`，用 `FOR UPDATE SKIP LOCKED` 領走。
- Step 3：執行 B，狀態改 `done`。狀態改變用 CAS（條件寫入）。

小例子：Cron 每 10 分鐘一次。
- 10:00 醒來，沒有 pending，結束。
- 10:10 醒來，領到訂單 7，執行，標 `done`。
- 延遲最長一個間隔（這裡是 10 分鐘）。

### 做法 C：Scanner + Executor（計時）

適用：事件時間已知。例：`event_datetime` 12:00，現在 10:00。
- Step 1：事件時間存在 DB 的排程表。
- Step 2：Scanner 定期更新排程表（改期、取消、提前）。
- Step 3：Executor 載入未來事件到 min-heap，睡到堆頂時間。
- Step 4：醒來後，先回 DB 再讀一次這個事件。還在、時間沒變，才觸發 B。

小例子：
- 10:00：E1 在堆頂，睡 2 小時。
- 12:00 醒來，DB 仍是 12:00 → 執行 B。
- 若 Scanner 已把 E1 改成 13:00 → 不執行，改睡到 13:00。

### 三者並用：Dunning（扣款失敗重試）

- Webhook 進來：`payment_failed`（做法 A 的接收流程）。
- Monitor 排「+1、+3、+7 天」重試到排程表。
- Executor 睡到每個時間點觸發（做法 C）。
- Scanner 發現客戶改了卡，就把剩下的重試改成立刻重試一次。

詳見 [[dunning-retry-webhook-idempotent-timingwheel-pattern]]。

## 三種做法比較

| | A. Webhook（推） | B. Cronjob polling（拉） | C. Scanner + Executor（計時） |
|---|---|---|---|
| 誰發現 | 事件發生的一方 | 下游定期問 | 下游算出時間，睡到才醒 |
| 延遲 | 近即時，加 relay 間隔 | 最長一個 cron 間隔 | 準時，加 Executor 被喚醒的間隔 |
| 要上游配合嗎 | 要，上游要能發 | 不用 | 不用，但要知道事件時間 |
| 重複怎麼擋 | `event_id` 去重 | 狀態 `pending → done` 加 CAS | 觸發前重讀 DB，再用狀態擋 |
| 常駐行程 | 接收端的 endpoint | 只在 cron 醒來時 | Executor 睡著時占一個行程 |
| 適合 | 事件在別人系統發生 | 對方沒有 webhook、量小、可晚到 | 在未來某時間點做事 |

## 決定與規則

- `[決定]` Earnings-pipeline 用兩個 cronjob：Scanner 更新事件時間；Executor 每 10 分鐘被喚醒，載入事件到 min-heap，睡到下一個事件。（既有決定，見 [[scanner-executor-timingwheel-nooa-pattern]]）
- `[決定]` 每一層都自己驗 token，不相信上一層。「Gateway 驗過後下游不用重驗」的舊說法已被取代（2026-12-02）。
- `[建議]` 時間不是事件。Postgres 只在「列被寫入」時能推。到時間的事件，要由 cron 或 Executor 盯時鐘。
- `[建議]` 發 webhook 時，用 outbox 加 relay，不要在改 DB 之後直接送。理由：兩步之間當機會漏送。
- `[建議]` 三種做法都是至少送一次（at-least-once）。收的一方一定要去重。
- `[建議]` Executor 的 heap 在記憶體。重啟後從 DB 重建。所以這個行程可以隨時丟掉。
- `[建議]` 單純定時，用託管 cron（K8s CronJob、pg_cron、Cloud Scheduler）就夠。有 deadline 的事件排程才自建 Executor。`[未查證]`
- `[已查證]` `NOTIFY` 在 transaction commit 後才送出。Payload 預設要小於 8000 bytes。來源：https://www.postgresql.org/docs/current/sql-notify.html
- `[已查證]` `LISTEN/NOTIFY` 不保存通知。連線斷掉期間的通知會遺失，所以資料列是真相，通知只負責叫醒，並要有定時補查。來源：https://www.dbos.dev/blog/low-latency-reliable-messaging-with-postgres

## 容易搞錯 / 失敗診斷

- 症狀：以為 DB 會自己發 webhook。原因：DB 只記資料，不會送 HTTP。修法：用 outbox 記，relay 送。
- 症狀：DB 改了，webhook 沒送。原因：dual write，兩步之間當機。修法：outbox，同一個 transaction。
- 症狀：同一筆付款被處理兩次。原因：webhook 是 at-least-once，上游會重送。修法：`event_id` 去重，與業務結果同一個 transaction。
- 症狀：Executor 準時觸發了已改期的事件。原因：睡著期間 Scanner 改了時間。修法：觸發前再讀一次 DB。
- 症狀：worker 斷線後漏掉工作。原因：把 `NOTIFY` 當 queue。修法：資料列是真相，通知只叫醒，並定時補查。
- 症狀：以為時間到了 Postgres 會推。原因：時間不是事件。修法：cron 掃表，或 Executor 睡到下一個 deadline。
- 容易誤解：「webhook 收到後，下游再去看 DB」。只有雙方共用同一個 DB 才成立（狀態即事件，不需要 webhook）。不同系統時，事件要帶下游需要的事實。

## 待決與下一步

- `[待決]` Executor 睡醒執行完後，行程是結束還是繼續睡。
- `[待決]` 事件要帶完整資料，還是只帶 ID 讓下游回查。
- `[待決]` 對外發 webhook 時，重試間隔與退避怎麼設。
- `[待決]` 簽章防重放（例如檢查時間戳）。
- `[未查證]` 託管 cron 加「到期掃表」的延遲取捨，尚未實測。
- 下一步：`lease-reaper`，也就是 relay 領了 outbox 卻當機，工作怎麼被放回去。

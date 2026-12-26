---
source_project: system design & code style
source_file: claude/mediator-progress-reply-queue-vs-task-table-comparison.md
title: Mediator 怎麼派工和收結果：走 queue vs 走 task table
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: mediator-progress-reply-queue-vs-task-table-comparison
aliases: [reply queue, task table, relay, correlation id, mediator 回報機制, DB as queue]
date: 2026-12-22
updated: [2026-12-22 補充 idempotent consumer 去重與 ack 時機]
sources: ["對話：中介式事件驅動架構與 Broker topology（claude.ai Project system design & coding style）, 2026-12-22"]
related: [[event-driven-mediator-vs-broker-topology-comparison]], [[outbox-separate-table-vs-business-table-flag-comparison]], [[reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern]], [[transactional-outbox-lease-reaper-idempotent-consumer-pattern]]
---

# Mediator 怎麼派工和收結果：走 queue vs 走 task table

## 一句話版本
模式 A 用 queue 派工和回覆。模式 B 讓服務直接從 DB 的 task table 領任務。兩者都把進度存在 DB。

## 為什麼需要它（why）
服務和 mediator 分開時，mediator 要知道每步的結果。程式當掉後也要能接著做。

## 它是什麼（what）
| 名詞 | 白話 |
|---|---|
| ack / nack | 告訴 broker 訊息處理完了沒。不是業務結果 |
| Reply queue | 服務回報成功或失敗的 queue |
| Correlation id | 把回覆對回原本請求的編號，例如 `order_id` |
| Task table | 一個步驟一列的任務表 |
| Relay | 只負責把 DB 裡待送的訊息送到 queue |
| Reaper | 定時把超過期限、沒做完的任務放回去 |

## 兩種模式的常見名稱
| 模式 | 常見叫法 |
|---|---|
| A | Message-based orchestration（command / reply） |
| B | Database-backed task queue（DB as queue） |

這兩個是描述性叫法，不是唯一的正式名稱。`[未查證]`

## 怎麼運作（how）
**模式 A：mediator ↔ queue ↔ service**
- Step 1：mediator 記進度「A3：等外送」，發命令到 `delivery.command`。
- Step 2：delivery 回覆 `{"order_id":"A3","step":"deliver","ok":false,"reason":"沒有地址"}`。
- Step 3：delivery 對原命令回 ack。
- Step 4：mediator 更新進度，發退款命令。

**模式 B：mediator ↔ task table ↔ service**
- Step 1：mediator 新增 `A3 / deliver / pending`。
- Step 2：delivery 領走這一列。
- Step 3：delivery 寫 `failed`。
- Step 4：mediator 新增 `refund` 任務。

中間型：mediator 寫 task table，relay 送到 queue，service 用 reply queue 回覆。狀態是 `pending` → `sent` → `done` / `failed`。

## 比較
| 問題 | A：queue | B：task table |
|---|---|---|
| 要維運什麼 | DB 和 queue | 只有 DB |
| DB 和訊息不一致 | 會，要用 Outbox 加 relay 補 | 派工沒有這個縫 |
| 領任務 | 推送或拉取 | 定時查表（可加通知） |
| 延遲和流量 | 延遲低，撐得住大量 | 受查詢間隔和 DB 限制 |
| 耦合 | 只依賴訊息格式 | 還依賴 table schema 和 DB 權限 |
| Relay | 需要 | 幾乎沒工作，需要 reaper |

## Idempotent consumer：重複收到只做一次
**at-least-once**：訊息至少送到一次，所以可能重複。用固定的 event id 去重，例如 `A3:refund`。重送時 id 要一樣。

記 id 和做事要在同一個 transaction（全部成功或全部取消）。

```sql
BEGIN;
INSERT INTO processed_events (event_id) VALUES ('A3:refund');  -- primary key
UPDATE wallet SET balance = balance + 100 WHERE user_id = 'u1';
COMMIT;
```

- Step 1：第一封插入成功，餘額加 100，commit，回 ack。
- Step 2：第二封插入撞到 primary key。
- Step 3：取消 transaction，仍回 ack。
- 外部金流 API 不在 transaction 裡。要把同一個 id 當 idempotency key 傳給對方，前提是對方支援。

## Ack 時機
| 問題 | 收到就 ack | 做完再 ack |
|---|---|---|
| 名稱 | at-most-once | at-least-once |
| 中途當掉 | 漏做 | 重做 |
| 需要去重 | 不需要 | 需要 |
| 適合 | 漏掉沒關係（即時位置更新） | 不能漏（付款、退款） |

- 做完再 ack 加去重，常叫 effectively-once。
- broker 等 ack 有時間限制（NATS JetStream：AckWait；Pub/Sub：ack deadline）。超時會重送，兩個 consumer 可能同時做同一件事。去重要靠 primary key，不能只靠「先查再做」。`[未查證]`

## 決定與規則
- `[建議]` 不能漏的任務：做完、commit 後再 ack，並去重。
- `[建議]` 流量小、同一團隊、能共用 DB：用 B。多團隊、service 不該碰 mediator 的 DB、任務量大：用 A。
- `[建議]` 業務失敗（沒有地址）送回覆訊息，然後 ack。暫時性問題（DB 連不上）才 nack。
- `[建議]` 模式 A 和中間型：只讓 mediator 寫 task table。
- `[建議]` 模式 B：service 只能更新自己的任務列。
- `[建議]` 多個 relay 或 worker 領任務時，用 Postgres `FOR UPDATE SKIP LOCKED`。
- `[建議]` 小型流程用一張 Postgres 表。跨好幾天、分支多，再考慮 Temporal。

## 容易搞錯 / 失敗診斷
- 用 nack 回報業務失敗 → broker 重送 → 一直重做同一張訂單。
- 先記 id 再做事（沒有 transaction）→ 中途當掉 → 漏做。
- 先做事再記 id（沒有 transaction）→ 中途當掉 → 做兩次。
- 超過 deadline 就當失敗 → 退款可能已成功，只是回覆沒到。重送要帶同一個 idempotency key。
- Relay 送出後、改 `sent` 前當掉 → 重啟再送一次。Service 要能接受重複任務。
- 模式 B 也不能保證「動作」和「寫狀態」一起成功。重複執行仍要靠 idempotency。

## 待決與下一步
- 下一步：ack 延長（任務還在做時，告訴 broker 再等一下）。
- 之後：timeout（服務一直不回覆時怎麼辦）、lease（領任務時附到期時間）。

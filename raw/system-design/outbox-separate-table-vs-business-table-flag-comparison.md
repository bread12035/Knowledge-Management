---
source_project: system design & code style
source_file: claude/outbox-separate-table-vs-business-table-flag-comparison.md
title: Outbox 的兩種形狀：獨立 outbox 表 vs 業務表加「已發送」欄位
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: outbox-separate-table-vs-business-table-flag-comparison
aliases: [Outbox 兩種做法, 獨立 outbox 表, 業務表當 outbox, order 表加 sent_at, polling publisher, outbox 狀態旗標]
date: 2026-12-21
sources: [Going, Going, Gone 拍賣系統設計練習, 2026-12-21]
related: [[case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time]], [[reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern]], [[case-study-3c-recycling-service-event-vs-api]], [[case-study-3c-recycling-service-database-schema-design]], [[saga-vs-transaction-compensation-comparison]]
---

# Outbox 的兩種形狀：獨立 outbox 表 vs 業務表加「已發送」欄位

## 一句話版本

- 兩種都做同一件事：「改狀態」和「記下要發的訊息」放在同一個 transaction。
- A：另開一張 outbox 表。一列是一個 event。
- B：不另開表。業務表（例如 `orders`）加欄位，記「這個 event 發了沒」。

## 為什麼需要它（why）

- 資料庫改了，但 event 沒送出去。這叫 dual write（雙重寫入）。
- 例：拍賣成交，order 已寫入。通知請款前，程式當機。得標者永遠不會被請款。
- 先發 event、再寫資料庫，也不行。Event 發出了，資料卻沒寫入。
- 基本版（A）的詳細說明見 [[case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time]]。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Transactional Outbox | 把「要發的訊息」和資料變更，放在同一個 transaction 裡記下來 |
| Relay | 把待發的訊息搬到 NATS 的 worker。它不改業務資料 |
| At-least-once | 至少送達一次。可能重複，不會漏 |
| `event_id` | 事件的編號。收的人靠它去重 |

兩種形狀對照：

| | A：獨立 outbox 表 | B：order 表本身加欄位 |
|---|---|---|
| 成交時寫入 | 新增 order，再 `INSERT` outbox 一列 | 只新增 order。`payment_request_sent_at` 是空的 |
| Relay 掃描 | `outbox WHERE sent_at IS NULL` | `orders WHERE status='PENDING_PAYMENT' AND payment_request_sent_at IS NULL` |
| 一列代表 | 一個 event | 一張 order |
| 多一種 event | 多一列，不改表 | 多一個欄位 |
| Event 內容 | 寫入當下的內容 | 發送時讀到的現在的值 |
| 多個服務（order、付款、出貨） | 每個庫同樣形狀的表，共用一套 relay | 每張業務表各寫一套掃描 |
| 歷史 | 每個 event 都留著 | 只留最後的發送時間 |
| `event_id` | 寫入時產生一次，存在列裡 | 沒有現成的。要由內容決定 |

位置：還有第三種，叫「狀態即事件」。接收端自己去資料庫查狀態，沒有 relay，也不發訊息。它的前提是大家共用同一個 Postgres。見 [[case-study-3c-recycling-service-event-vs-api]]。

## 怎麼運作（how）

小例子：拍賣成交，order `o1`，得標者小華，120。

**A：**

- Step 1：一個 transaction。寫入 `o1`（`PENDING_PAYMENT`），再寫入 outbox `e1`，`OrderCreated(o1)`。Commit。
- Step 2：Relay 讀 `sent_at` 是空的列，發到 NATS。
- Step 3：發送成功後，填 `outbox.sent_at`。

**B：**

- Step 1：一個 transaction。寫入 `o1`（`PENDING_PAYMENT`，`payment_request_sent_at` 是空的）。Commit。
- Step 2：Relay 掃出 `o1`，發到 NATS。`event_id` 用固定值：`o1:PaymentRequested`。
- Step 3：發送成功後，填 `orders.payment_request_sent_at`。

兩種共同的規則：

- 先發送，再標記。當機時，event 重複，不會丟失。
- 重複由收的人去重：同一個 `event_id` 只處理一次。

整條鏈（每個有自己資料庫的服務，各有自己的 outbox 和 relay）：

- Order 庫：`OrderCreated` → 付款系統。
- 付款庫：貨款成功時，改 `PAID` 並寫入 `PaymentSucceeded` → 出貨系統。
- 出貨系統在 `PaymentSucceeded` 之前，完全不知道 `o1`。

## 決定與規則

- `[決定]` Outbox 的目的：防止「資料庫已改、event 沒送出」造成不一致。
- `[決定]` Order 的 outbox 只通知請款。貨款成功後，才發 event 給出貨。（理由：出貨系統不用自己等貨款。不會有「未收款先出貨」。）
- `[決定]` 收 event 的人用 `event_id` 去重。第三方支付另外帶 idempotency key。
- `[待決]` 用 A 還是 B。使用者還沒選。
- `[建議]` 偏向 A。理由：三個庫（order、付款、出貨）可以共用一套 relay。
- `[建議]` 選 B 時，`event_id` 由內容決定，例如 `o1:PaymentRequested`。
- `[建議]` 不做跨庫 transaction。每個庫只做自己的 transaction，加自己的 outbox。

## 容易搞錯 / 失敗診斷

- 「Outbox 一定是獨立的表」：不一定。B 也成立。修法：看 event 種類多不多、有幾個服務要共用 relay。
- 「Outbox 放的是 event，不是狀態」：只對 A 成立。B 的 order 表同時放狀態和「發送進度」。
- 「兩個資料庫要跨庫 transaction」：不用。修法：每個庫各自 transaction 加 outbox，用 event 串起來。
- 「Outbox 保證不重複」：它保證不丟，不保證不重複。修法：收的人去重。
- 「Outbox 保證出貨成功」：它只保證通知會到。出貨一直失敗時，要退款（補償）。見 [[saga-vs-transaction-compensation-comparison]]。
- 症狀：B 重送後，去重失效。原因：`event_id` 在發送時隨機產生，同一個 event 每次的 ID 都不同。修法：用內容決定 `event_id`。

## 待決與下一步

- `[待決]` A 或 B。
- `[待決]` Relay 的掃描頻率。
- `[未查證]` B 在 order 表很大時，掃描的成本（需要部分索引）。
- 下一步：order 逾期未付款時，自動取消（見 [[order-payment-deadline-hold-ttl-reaper-pattern]]）。

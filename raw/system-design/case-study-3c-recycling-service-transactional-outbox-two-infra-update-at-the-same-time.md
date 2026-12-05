---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time.md
title: Case study：3C recycling service（GG）— Transactional outbox：兩個系統不能同時成功或同時失敗
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— Transactional outbox：兩個系統不能同時成功或同時失敗

> 學習筆記。主題：一個動作要同時更新兩個系統（DB 和 queue）時，怎麼避免「一個成功、一個失敗」。
> 來源：2026-12-03 系統設計討論。接續「event vs api」那篇的第三個前提。
> 修正紀錄：`sent` 改成 `sent_at`。Relay 可以有多個。欄位細節見「database schema design」。

## 1. Why：dual write 問題

Inspection 檢查完 #1001，要做兩件事：

1. 把狀態寫入 DB：`INSPECTED`。
2. 發出事件，通知 Payment。

這是兩個不同的系統：一個是 DB，一個是 queue。它們不能「同時成功或同時失敗」。這個問題叫 dual write（雙重寫入）。

**小例子：先寫 DB，再發事件**

| 步驟 | 動作 | 結果 |
|---|---|---|
| Step 1 | 寫入 `INSPECTED`，commit | 成功 |
| Step 2 | 程式在這裡當機 | 事件沒發出 |
| 結果 | 單是 `INSPECTED`，但 Payment 永遠不知道 | 單卡住，沒有人報錯 |

反過來，先發事件再寫 DB 也不行：事件發出了，狀態卻沒寫入。

## 2. What：Transactional outbox

Transactional outbox 的意思是：不直接發事件。先把「要發的事件」寫進 DB 的一張表（outbox 表），和狀態更新放在**同一個 transaction**。之後由另一個程式負責把它送出去。這個程式叫 relay（轉送者）。

類比：寄信前，先把信放進信箱。信一定在信箱裡，之後郵差再去收。
不同之處：郵差可能收了信，但還沒標記「已收」就當機。下次會再收一次，所以事件可能重複。

## 3. How

```sql
BEGIN;
UPDATE orders SET status = 'INSPECTED'
WHERE id = 1001 AND status = 'RECEIVED';
-- 影響 1 列才繼續。影響 0 列就 ROLLBACK，不寫事件。
INSERT INTO outbox(event_id, type, order_id, payload)
VALUES (gen_random_uuid(), 'InspectionDone', 1001, '{"to":"INSPECTED"}');
COMMIT;
```

- Step 1：Inspection 在一個 transaction 裡，做上面兩件事。
- Step 2：commit。兩筆資料同時存在，或同時不存在。
- Step 3：Relay 定期讀 outbox 中 `sent_at` 為空的列，把事件發到 queue。
- Step 4：發送成功後，更新那一列的 `sent_at`。

**如果在 Step 2 當機：** 兩筆都沒寫入。單還是 `RECEIVED`，沒有事件，狀態一致，重做即可。

**如果在 Step 3 和 Step 4 之間當機：** 事件已發出，但 `sent_at` 還是空的。Relay 重啟後會再發一次。這會造成重複事件。所以接收端要能處理重複（idempotent consumer，見 event vs api 那篇）。

**為什麼順序是「先發送，再更新 `sent_at`」：**

- 先發送再更新：在兩步之間當機，事件**重複**。接收端可以去重。
- 先更新再發送：在兩步之間當機，事件**永遠丟失**。沒有人能補救。

重複可以處理，丟失不行。所以選前者。這就是 at-least-once（至少送達一次）。

## 4. 要配的細節

| 細節 | 原因 |
|---|---|
| 只在狀態真的變了才寫事件 | CAS 影響 0 列，代表別人已經做了。這時再寫事件，會產生多餘的事件 |
| `event_id` 在寫入 outbox 時產生一次 | Relay 重送時，用的是同一個 `event_id`。接收端靠它去重 |
| Relay 是 at-least-once | 事件至少送達一次，可能多次 |
| 只有 relay 能直接發布事件 | 其他模組直接發布，就繞過了 outbox。可用 Semgrep 規則檢查 |
| Relay 只能更新 `sent_at` | 用欄位層級的權限，Relay 改不了 `payload` 與 `event_id` |
| 可以有多個 Relay | 用 `FOR UPDATE SKIP LOCKED`，它們不會搶同一列 |

## 5. 對 GG 的簡化

Inspection 交給 Payment 這一段，設計成 worker pool：Payment 的 worker 直接去 DB 找 `INSPECTED` 的單。

這時 DB 裡的狀態**本身就是事件**。不需要另外發訊息，所以沒有 dual write，也不需要 outbox。

需要 outbox 的，是另外要發訊息到 queue 的交接點，例如通知客戶、會計出價。

## 6. 事件不丟的三個前提

| 前提 | 狀態 |
|---|---|
| 佇列要持久（重啟後事件還在） | 待討論 |
| 寫入狀態和發出事件，要是同一個動作 | 本篇：transactional outbox |
| 事件可能重複送達，接收端要能處理重複 | 已討論，見 event vs api 那篇 |

## 7. 待討論

- 持久佇列怎麼選。
- 讓轉換表決定「這個轉換要發哪個事件」（`emits_event`），由 trigger 自動寫 outbox，程式就不會忘。
- `outbox` 的資料保留期限。

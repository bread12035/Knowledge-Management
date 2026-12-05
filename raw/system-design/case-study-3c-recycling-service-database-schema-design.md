---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-database-schema-design.md
title: Case study：3C recycling service（GG）— Database schema design
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— Database schema design

> 學習筆記。主題：把前面的設計落成資料表：每張表的欄位、約束、權限，以及為什麼這樣設計。
> 來源：2026-12-03 系統設計討論。資料庫用 Postgres，見 `db-selection`。

## 1. 原則：每張表只回答一個問題

| 表 | 回答的問題 | 會被修改嗎 |
|---|---|---|
| `orders` | 這張單現在到哪一步？ | 會，每次轉換做一次 CAS |
| `order_transitions` | 哪些轉換合法，誰能做？ | 幾乎不會，只有 migration 能改 |
| `order_audit` | 過去發生了什麼？ | 不會，只追加，只有 trigger 能寫 |
| `outbox` | 還有哪些事件沒送出？ | 會，Relay 只能更新 `sent_at` |
| `processed_events` | 這個事件，這個接收者，處理過了嗎？ | 不會，只追加 |

分開的好處：不同的表，給不同的權限。

## 2. `orders`：目前的狀態

| 欄位 | 型別 | 為什麼 |
|---|---|---|
| `id` | `bigint`，主鍵 | 單號 |
| `customer_id` | 外鍵 | 範圍檢查與 RLS 用 |
| `status` | `text` | 目前狀態，也是 CAS 的 version token |
| `status_changed_at` | `timestamptz` | 以後做卡單偵測用 |
| `device` | `jsonb` | 機型、客戶描述等彈性欄位 |
| `offer_price` | `numeric(12,2)` | 最新出價，付款金額用它。錢不用 `float` |
| `payment_key` | `text`，唯一，可為空 | idempotency key，領單時產生一次 |
| `lease_until` | `timestamptz`，可為空 | lease 到期時間 |
| `attempts` | `int`，預設 0 | 領單次數，同時是 fencing token |
| `claimed_from` | `text`，可為空 | 領單前的狀態，Reaper 靠它知道放回哪裡 |
| `created_at` | `timestamptz` | 建立時間 |

Worker 常常用 `status` 找單，所以 `status` 要有索引。

**小例子：#1001 付款進行中**

| 欄位 | 值 |
|---|---|
| `id` | 1001 |
| `customer_id` | C1 |
| `status` | `PAYING` |
| `offer_price` | 5000.00 |
| `payment_key` | `pay-1001-x` |
| `lease_until` | 10:41:00 |
| `attempts` | 1 |
| `claimed_from` | `REACCEPTED` |

付款完成後，`lease_until` 和 `claimed_from` 清空。

### 領單、完成、回收的 SQL

```sql
-- 領單：記下領單前的狀態，attempts 加 1
UPDATE orders
SET status       = 'PAYING',
    claimed_from = status,
    lease_until  = now() + interval '60 seconds',
    attempts     = attempts + 1,
    payment_key  = COALESCE(payment_key, 'pay-' || id || '-' || gen_random_uuid())
WHERE id = 1001 AND status IN ('INSPECTED', 'REACCEPTED')
RETURNING attempts;                  -- worker 記住這個編號

-- 完成：帶上自己領單時的 attempts
UPDATE orders
SET status = 'PAID', lease_until = NULL, claimed_from = NULL
WHERE id = 1001 AND status = 'PAYING' AND attempts = 1;

-- Reaper：lease 過期，放回領單前的狀態
UPDATE orders
SET status = claimed_from, claimed_from = NULL, lease_until = NULL
WHERE status = 'PAYING' AND lease_until < now() AND attempts < 5;

-- Reaper：次數用盡，轉 PAY_FAILED
UPDATE orders
SET status = 'PAY_FAILED', claimed_from = NULL, lease_until = NULL
WHERE status = 'PAYING' AND lease_until < now() AND attempts >= 5;
```

### `attempts` 是 fencing token

只用 `WHERE status='PAYING'` 有一個洞：慢的 worker 在被接手之後，仍可能寫入。

| 時間 | 事件 | `status` | `attempts` |
|---|---|---|---|
| t=0 | A 領單 | `PAYING` | 1 |
| t=61 | Reaper 發現 lease 過期，放回 | `INSPECTED` | 1 |
| t=62 | B 領單 | `PAYING` | 2 |
| t=70 | A 付款失敗，嘗試寫 `PAY_FAILED`，`WHERE attempts = 1` | `PAYING` | 2，**影響 0 列**，A 停手 |
| t=75 | B 完成，`WHERE attempts = 2` | `PAID` | 2 |

沒有 `attempts`，t=70 的 A 會把 B 正在進行的單改成 `PAY_FAILED`。

## 3. `order_transitions`：轉換表（單一真實來源）

欄位：`from_status`、`to_status`、`writer_role`。主鍵是三者的組合。新單的 `from_status` 是空的。

| from | to | 誰能寫（DB 服務身份） |
|---|---|---|
| （新單） | `DRAFT` | `customer_service` |
| `DRAFT` | `QUOTED` | `valuation_service` |
| `QUOTED` | `OFFERED` | `valuation_service` |
| `OFFERED` | `ACCEPTED` | `customer_service` |
| `ACCEPTED` | `RECEIVED` | `inspection_service` |
| `RECEIVED` | `INSPECTED` | `inspection_service` |
| `RECEIVED` | `MISMATCH` | `inspection_service` |
| `MISMATCH` | `REOFFERED` | `valuation_service` |
| `REOFFERED` | `REACCEPTED`、`REJECTED` | `customer_service` |
| `REJECTED` | `RETURNING` | `inspection_service` |
| `RETURNING` | `RETURNED` | `inspection_service` |
| `INSPECTED`、`REACCEPTED` | `PAYING` | `payment_worker` |
| `PAYING` | `PAID`、`PAY_FAILED` | `payment_worker` |
| `PAYING` | `INSPECTED`、`REACCEPTED`、`PAY_FAILED` | `payment_reaper` |
| `PAID` | `RESOLD`、`RECYCLED` | `disposition_worker` |

**流程：**

- Step 1：模組執行 CAS：`UPDATE orders SET status = ... WHERE ...`。
- Step 2：DB 的 trigger（更新前自動執行的檢查）查表：有沒有「舊狀態、新狀態、目前的 DB 身份」這一列？
- Step 3：有，放行。沒有，丟出錯誤，整個 transaction 回滾。

**小例子：同一個 DB，四種嘗試**

| 誰 | 嘗試 | 結果 |
|---|---|---|
| `payment_worker` | `INSPECTED` → `PAYING` | 通過。表裡有這一列 |
| `payment_worker` | `OFFERED` → `PAID` | 拒絕。表裡沒有這個轉換 |
| `inspection_service` | `INSPECTED` → `PAYING` | 拒絕。轉換合法，但這個身份不能寫 |
| 工程師的個人帳號 | `UPDATE orders SET status='PAID'` | 拒絕。個人帳號沒有 `orders` 的 `UPDATE` 權限，只有服務身份有 |

這張表只管「角色」和「轉換」。「這張單是不是你的」是範圍條件，由 RLS 處理。

**這是 SSOT（Single Source of Truth）：**

| SSOT 的規則 | 在轉換表的對應 |
|---|---|
| 只有一處可以修改 | 只有 `order_transitions` 能改。改規則就是改一列 |
| 下游單向產生或讀取 | trigger 即時讀這張表。狀態圖、權限說明、測試案例，都可以從它產生 |
| 不一致時，以 SSOT 為準 | 程式碼與表不同時，以表為準，因為 DB 會直接擋住 |
| 下游可以重建 | 狀態圖遺失了，從表重新產生就好 |
| 人不能直接改下游 | 不要在程式裡另外寫一份轉換規則 |
| 下游不回寫 SSOT | 模組只能讀這張表，不能改它 |

注意：

- 轉換表本身也要受保護。只有 migration（經過審查的 schema 變更）或管理員角色能改它。
- 文件裡的狀態圖與狀態表是下游，目前是手寫的。長期做法是用腳本從轉換表產生，並在 CI 檢查有沒有過期。

## 4. `order_audit`：由 trigger 寫入

| 欄位 | 型別 | 為什麼 |
|---|---|---|
| `id` | `bigserial`，主鍵 | 順序 |
| `order_id` | 外鍵 | 哪張單 |
| `from_status`、`to_status` | `text` | 從哪個狀態到哪個狀態 |
| `writer` | `text` | DB 的 `current_user`，程式無法偽造 |
| `actor` | `text` | 驗過 token 的真人或服務，由程式傳入 |
| `detail` | `jsonb` | 為什麼，例如 `{"offer":"7500→5000"}`、`payment_key` |
| `at` | `timestamptz`，預設現在 | 什麼時候 |

索引：`(order_id, at)`，查一張單的歷史很快。

**為什麼用 trigger，不用程式寫：** 程式可能忘了寫，維護腳本可能繞過模組，有人可能不小心刪掉那一行。我們要的規則是：不管是誰、用什麼方式改狀態，一定有紀錄。

**actor 怎麼傳給 trigger：** DB 只知道連線的服務身份，不知道背後的真人。程式在 transaction 開始時設定變數：

```sql
SELECT set_config('app.actor', 'customer:C1', true);
```

最後的 `true` 表示變數只在這個 transaction 內有效，結束就消失。這很重要：連線池會重複使用連線。如果變數留在連線上，下一個請求會被記成上一個人。

**流程：**

- Step 1：程式開始 transaction，設定 `app.actor` 和 `app.detail`。
- Step 2：程式執行 CAS。
- Step 3：更新前的 trigger 查轉換表。
- Step 4：更新後的 trigger 寫入 `order_audit`。
- Step 5：`COMMIT`。狀態和紀錄，一起成功或一起失敗。

**小例子：**

| 情況 | 結果 |
|---|---|
| 客戶 Wang 接受 #1001：設定 `actor=customer:C1`，CAS 影響 1 列 | 狀態變 `ACCEPTED`。自動寫一列：`OFFERED` → `ACCEPTED`，`writer=customer_service`，`actor=customer:C1` |
| Wang 重複點了一次：CAS 影響 0 列 | 沒有更新，trigger 不觸發，沒有多餘的紀錄 |
| 維護腳本沒設定 `actor`，直接改狀態 | 拒絕。`actor` 是空的，trigger 丟出錯誤 |
| 維護腳本設定 `actor=admin:ming`，`detail=修正錯誤的狀態` | 通過，紀錄寫著是誰、為什麼 |

**權限：**

- 服務身份對 `order_audit` 沒有 `INSERT`、`UPDATE`、`DELETE`。只有 trigger 函式能寫。
- 稽查人員只有 `SELECT`。

`writer` 與 `actor` 兩個欄位一起記，稽查時才能對照。`writer` 可信，`actor` 靠程式誠實。

## 5. `outbox`：待送出的事件

| 欄位 | 型別 | 為什麼 |
|---|---|---|
| `id` | `bigserial`，主鍵 | Relay 照順序送 |
| `event_id` | `uuid`，唯一，不可為空 | 寫入時產生一次。Relay 重送時用同一個，接收端靠它去重 |
| `type` | `text` | 事件種類，例如 `OfferAccepted` |
| `order_id` | 外鍵 | 哪張單 |
| `payload` | `jsonb` | 只放事實，例如 `{"to":"ACCEPTED"}`。接收端要細節，自己去讀 DB |
| `created_at` | `timestamptz` | 寫入時間 |
| `sent_at` | `timestamptz`，可為空 | 空的代表還沒送出 |

`sent_at` 取代之前的 `sent=true`。多一個好處：現在時間減去最舊的未送出事件的 `created_at`，就是事件延遲，可以拿來監控。

**索引：** 對 `id` 建一個「只含 `sent_at IS NULL`」的部分索引。Relay 只掃未送出的列，表再大也很快。

**權限：** Relay 只能讀，而且只能更新 `sent_at`：

```sql
GRANT UPDATE (sent_at) ON outbox TO relay;
```

**Relay 的查詢：**

```sql
SELECT * FROM outbox WHERE sent_at IS NULL
ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED;
```

可以有多個 Relay。`SKIP LOCKED` 讓它們不會搶同一列。就算有重複送出，接收端也會去重。

## 6. `processed_events`：已處理的事件

| 欄位 | 型別 | 為什麼 |
|---|---|---|
| `consumer` | `text`，不可為空 | 哪個接收者 |
| `event_id` | `uuid`，不可為空 | 哪個事件 |
| `processed_at` | `timestamptz`，預設現在 | 處理時間 |

**主鍵是 `(consumer, event_id)`，不是只有 `event_id`。** 同一個事件如果有兩個接收者，其中一個處理完寫入 `event_id`，另一個就會誤以為已處理，直接跳過。加上 `consumer` 才對。

## 7. 完整例子：客戶 Wang 接受 #1001

| 步驟 | 動作 | 碰到的表 |
|---|---|---|
| 1 | 程式開始 transaction，設定 `app.actor = customer:C1` | |
| 2 | CAS：`OFFERED` → `ACCEPTED`，影響 1 列 | `orders` |
| 3 | 更新前的 trigger 查表，合法，且 `customer_service` 有權限 | `order_transitions` |
| 4 | 更新後的 trigger 寫入一列紀錄 | `order_audit` |
| 5 | 程式寫入一列 outbox：`OfferAccepted`，`evt-90` | `outbox` |
| 6 | `COMMIT`。以上全部成功，或全部失敗 | |
| 7 | Relay 領走 `evt-90`，發到 queue，更新 `sent_at` | `outbox` |
| 8 | Notification 寫入 `processed_events('notification-service','evt-90')`，成功，寄信 | `processed_events` |
| 9 | queue 重送 `evt-90`：主鍵衝突，跳過 | `processed_events` |

## 8. 對前面文件的修正

| 文件 | 修正內容 |
|---|---|
| sequential vs worker pool | 完成時的 CAS 要帶 `attempts`（fencing token）。Reaper 放回 `claimed_from` |
| audit log | 從「程式寫入」改成「trigger 寫入」。多了 `writer` 欄位 |
| event vs api | `processed_events` 的主鍵改成 `(consumer, event_id)` |
| transactional outbox | `sent` 改成 `sent_at`。Relay 可以有多個 |

## 9. 已決定與假設

- Reaper 放回哪裡：用 `claimed_from`。備案是新增 `PAYABLE` 狀態。如果要改，只需改轉換表的幾列。
- 轉換表的內容是草稿。

## 10. 待討論

- 讓轉換表決定「這個轉換要發哪個事件」：加一欄 `emits_event`，由 trigger 自動寫 `outbox`，程式就不會忘。
- `outbox` 與 `processed_events` 的資料保留期限。保留期限要比事件最久可能重送的時間更長，否則去重會失效。
- 檢查結果（實測狀況）存在哪裡：新表 `inspections`，或放進 `orders.device`。
- 出價歷史存在哪裡：目前只有 `orders.offer_price`（最新）加上 audit 的 `detail`。估價可重現的需求，在「估價模組內部」時討論。
- RLS 的具體規則、各 DB 角色的 `GRANT`、migration 流程。

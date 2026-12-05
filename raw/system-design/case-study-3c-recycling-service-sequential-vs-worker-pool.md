---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-sequential-vs-worker-pool.md
title: Case study：3C recycling service（GG）— Sequential vs Worker pool
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— Sequential vs Worker pool

> 學習筆記。主題：誰來推進訂單狀態，以及兩個 worker 拿到同一張單時怎麼不撞。
> 來源：2026-12-03 系統設計討論。接續「workflow to module & state」那篇。
> 修正紀錄：完成時的 CAS 要帶 `attempts`（fencing token）。Reaper 放回 `claimed_from`。見「database schema design」。

## 1. 一句話版本

這是兩個獨立的問題，不要混在一起：

- **並行模型：** 誰來推進狀態？要幾個 worker？
- **防撞：** 兩個 worker 拿到同一張單時，怎麼只讓一個成功？

## 2. 名詞

| 名詞 | 白話 |
|---|---|
| Sequential | 一個 worker，依序處理，做完一張再做下一張 |
| Worker pool | 多個 worker，一起從同一份待辦清單領單 |
| Partition by key | 用 key 分組，同一個 key 永遠給同一個 worker |
| CAS（Compare-And-Swap） | 「現在還是舊值，才改成新值」。檢查與修改在同一個動作裡 |
| Atomic | 不可拆開的一個動作。要嘛整個做完，要嘛沒做 |
| Lease（租約） | 領單時寫下「我最晚到幾點要做完」。時間到沒完成，單視為被放棄 |
| Reaper（回收者） | 定期執行的小程式。找出 lease 過期的單，放回可領取的狀態 |
| Idempotency key（冪等鍵） | 固定編號。同一個編號送出多次，對方只處理一次 |
| Fencing token | 每次領單遞增的編號。完成時帶上它，過期的 worker 就寫不進去 |
| Head-of-line blocking | 排在前面的單卡住，後面的單全部等 |

## 3. 三種方案

### 方案 1：單一 worker，sequential

- Step 1：單進 DB 或佇列。
- Step 2：唯一的 worker 依序取出。
- Step 3：處理，寫入狀態。

優點：沒有衝突，最簡單。
缺點：一張單卡住（例如付款 API 很慢），全部都等。吞吐量只有一個 worker。

### 方案 2：多 worker，sequential + hash 分流（partition by key）

- Step 1：單到達，帶著 key（例如 `order_id`）。
- Step 2：算 `hash(order_id) % N`，得到分區編號。
- Step 3：單放進該分區的佇列。
- Step 4：該分區唯一的 worker，依序取出處理。沒有人跟它搶。

優點：同一張單依序處理。不同單並行。通常不用搶單。
缺點：

- 同分區有單卡住時，後面的單都被擋住（head-of-line blocking）。
- 負載可能不均（某個分區特別忙）。
- worker 數量改變時，要重新分區。
- worker 掛了，要有人接手那個分區。
- 通常需要分區的訊息系統（例如 Kafka）。

分區的 key 也可以是「產品類別」。例如 Pod A 只處理 iPhone，Pod B 只處理 Mac。要注意：

- iPhone 的單可能遠多於 Mac，負載不均。
- Pod A 當機，iPhone 的單沒人處理。
- 換版時，新舊 pod 可能短暫同時認為自己擁有同一個分區。所以分區之外，建議保留 CAS 當保險。

### 方案 3：Worker pool

- Step 1：單進 DB，狀態是 `INSPECTED`（或 `REACCEPTED`）。
- Step 2：任何空閒 worker 去 DB 找待處理的單。
- Step 3：用 CAS 搶單（改成 `PAYING`）。搶到才做。
- Step 4：付款。
- Step 5：用 CAS 改成 `PAID`，並帶上自己領單時的 `attempts`。

優點：可並行。一個 worker 掛了，其他繼續。一張單卡住，不影響其他單。負載自動平均。
缺點：要防止領到同一張單（CAS）。要處理 worker 當機（lease + reaper）。要防止重複付款（idempotency key）。要擋住過期的 worker（fencing token）。

## 4. 防撞：CAS 與那句 SQL

只做「讀，再改」會有空隙：

| 步驟 | 動作 | 結果 |
|---|---|---|
| Step 1 | A 讀到 #1001 是 `INSPECTED` | 繼續 |
| Step 2 | B 也讀到 #1001 是 `INSPECTED` | 繼續 |
| Step 3 | A 執行 `UPDATE ... SET status='PAYING'` | 成功 |
| Step 4 | B 執行同一句 `UPDATE` | 也成功，因為沒有檢查 |
| Step 5 | A、B 都去付款 | 付了兩次 |

CAS 把「檢查」和「修改」放進同一句 SQL：

```sql
UPDATE orders
SET    status = 'PAYING'          -- Swap：換成新值
WHERE  id = 1001
  AND  status = 'INSPECTED';      -- Compare：現在還是舊值嗎？
```

- `WHERE status='INSPECTED'` 是 Compare。
- `SET status='PAYING'` 是 Swap。
- 「影響幾列」是結果：1 列表示搶到，0 列表示別人先做了。

資料庫把這一句當成 atomic 執行，所以 A 和 B 之間沒有空隙。是否搶到，由這句 SQL 的結果決定，不是靠事先讀到的狀態。

關鍵觀念：**狀態欄位本身就是 version token。** 所以狀態機的每一次轉換，就是一次 CAS。這一句同時做兩件事：檢查轉換合不合法，並防止兩個 worker 撞在一起。

不要在持有 DB 鎖的時候呼叫外部付款 API。外部呼叫可能很慢。所以我們把「搶到」寫成一個中間狀態 `PAYING`，而不是持鎖。

## 5. Worker pool 的完整保護：Lease、Reaper、Idempotency key、Fencing token

**問題：** Worker A 把單改成 `PAYING` 後當機。單永遠卡住。我們也不知道 A 當機前有沒有付款成功。

領單的 CAS：

```sql
UPDATE orders
SET status       = 'PAYING',
    claimed_from = status,
    lease_until  = now() + interval '60 seconds',
    attempts     = attempts + 1,
    payment_key  = COALESCE(payment_key, 'pay-' || id || '-' || gen_random_uuid())
WHERE id = 1001 AND status IN ('INSPECTED', 'REACCEPTED')
RETURNING attempts;
```

- `claimed_from` 記下領單前的狀態。Payment 的來源狀態有兩個（`INSPECTED`、`REACCEPTED`），Reaper 靠它知道該放回哪一個。
- `RETURNING attempts` 把本次的編號交給 worker。worker 要記住它。
- `payment_key` 只在第一次領單時產生，之後重用。如果每次重試都產生新的 key，保護就失效。

完成時的 CAS，要帶上自己的編號：

```sql
UPDATE orders
SET status = 'PAID', lease_until = NULL, claimed_from = NULL
WHERE id = 1001 AND status = 'PAYING' AND attempts = 1;
```

`attempts` 就是 fencing token。每次領單都加 1。過期的 worker 手上的編號比較舊，影響 0 列，就停手。

Reaper 的 SQL 也是 CAS：

```sql
-- lease 過期，放回領單前的狀態
UPDATE orders
SET status = claimed_from, claimed_from = NULL, lease_until = NULL
WHERE status = 'PAYING' AND lease_until < now() AND attempts < 5;

-- 次數用盡，轉 PAY_FAILED，交給人處理
UPDATE orders
SET status = 'PAY_FAILED', claimed_from = NULL, lease_until = NULL
WHERE status = 'PAYING' AND lease_until < now() AND attempts >= 5;
```

如果 A 剛好在 reaper 執行前寫入了 `PAID`，這兩句的 `WHERE` 不成立，影響 0 列。Reaper 不會蓋掉已完成的結果。

**小例子：#1001 付款途中當機**

| 時間 | 事件 | 狀態 |
|---|---|---|
| t=0 | A 領單。`lease_until`=60，`payment_key`=`pay-1001-x`，`attempts`=1，`claimed_from`=`INSPECTED` | `PAYING` |
| t=5 | A 用 `pay-1001-x` 呼叫付款 API，付款系統扣款成功 | `PAYING` |
| t=6 | A 當機，還沒寫入 `PAID` | `PAYING` |
| t=61 | Reaper 發現 lease 過期，放回 `claimed_from` | `INSPECTED` |
| t=62 | B 領單，`attempts`=2，沿用 `pay-1001-x` | `PAYING` |
| t=63 | B 呼叫付款 API。付款系統回應「這個 key 已處理，成功」，不再扣款 | `PAYING` |
| t=64 | B 寫入完成，`WHERE attempts = 2` | `PAID` |

結果：錢只轉出一次。沒有 idempotency key，t=63 會再扣一次款。

第二種情況：A 沒有當機，只是很慢。Lease 過期後 B 接手。A 之後無論成功或失敗，想寫入狀態時，`attempts = 1` 對不上目前的 2，影響 0 列，A 停手。就算兩個 worker 都呼叫了付款系統，同一個 key 還是只扣一次。所以 idempotency key 與 fencing token 都是必要的，不是可選的。

類比：lease 像租會議室，到時間沒續約，房間就釋出。
不同之處：會議室釋出時，人已經離開。Lease 過期時，worker 可能只是很慢，還在做。所以過期不代表它真的停了。

Lease 的長度要取捨：太短，稍慢的 worker 的單會被搶走，造成多餘的重試。太長，當機後要等很久才恢復。

## 6. 「都寫入同一個位置」的兩種情況

| 情況 | 例子 | 怎麼處理 |
|---|---|---|
| 各寫各的那一列 | 訂單 #1001 的估價欄位 | 只要同一張單不被兩個 pod 處理，就沒有 race。分區或 CAS 都可以 |
| 都寫同一個共用位置 | 某型號的市場熱度表、全部訂單的計數 | 就算單分流了，兩個 pod 仍會寫到同一列。要對這個共用位置做 CAS，或讓它只有一個寫入者 |

規則：分區的 key，要和你要保護的資源是同一種 key。如果熱度表是「每個型號一列」，用型號分區才能讓每一列只有一個寫入者。

## 7. Sync / Async 與 Sequential / Pool：兩條獨立的軸

- 軸 1：呼叫的人要不要等結果？這是 sync 或 async。
- 軸 2：有幾個 worker 在處理？這是 sequential 或 pool。

單一 worker 加上佇列，是 async，也是 sequential。所以 worker pool 不等於 async。

需要 worker pool 的原因不只「量大」：

- 量大，需要更多吞吐量。
- 某一步很慢，會堵住後面。
- 要容錯：一個 worker 掛了，其他的繼續做。

`PAYING` 這類中間狀態，不是 worker pool 造成的。它的來源是兩件事：步驟可能中途當機，而且動作有外部副作用（付款）。就算只有一個 worker，它在付款途中當機，重啟後也需要知道「付款做到一半，付了沒有」。

Sync 能省掉「搶單的狀態」，省不掉「當機後不知道付了沒」的問題。付款這種要可稽查的步驟，中間狀態同時是稽查紀錄：誰、何時、開始付款。

## 8. 比較

| 項目 | 方案 1：單一 sequential | 方案 2：partition by key | 方案 3：worker pool |
|---|---|---|---|
| 防撞方式 | 不需要，只有一個 worker | 分區規則，同一張單只有一個 worker | CAS 搶單，加 lease 與 fencing token |
| 同一張單的順序 | 天生依序 | 天生依序 | 靠狀態機擋掉亂序 |
| 一張單卡住時 | 全部都等 | 同分區後面的單被擋住 | 其他 worker 照常處理其他單 |
| 負載分配 | 只有一個 worker | 可能不均 | 自動平均，誰閒誰領 |
| worker 增減 | 不適用 | 要重新分區 | 直接增減 |
| 需要的基礎設施 | 最少 | 通常要有分區的訊息系統 | 只需要 Postgres |
| 當機後重做 | 要防重複 | 要防重複 | 要 lease，要防重複 |

方案 2 沒有免除重複執行的風險。當機後重做，三種方案都要 idempotency。

## 9. 怎麼選

| 情況 | 建議 |
|---|---|
| 量很小，步驟都很快 | 方案 1 |
| 同一個 key 連續進來很多事件，順序重要（例如帳戶餘額、庫存），量大，已有 Kafka | 方案 2 |
| 單與單互相獨立，事件少，處理時間差很大（外部 API），基礎設施只有 Postgres | 方案 3 |

## 10. 對 GG 各步驟的草稿建議

| 步驟 | 特性 | 建議 |
|---|---|---|
| 人工步驟（會計審核、倉庫簽收、客戶接受） | 由人的動作觸發 | 不需要 worker。各做一次 CAS |
| 估價 | 純計算、很快、失敗可重算 | sync（API）。不需要中間狀態。模組間溝通的決定見 workflow 那篇 |
| 付款 | 外部 API、慢、不能重複 | 方案 3，加中間狀態、idempotency key 與 fencing token。Inspection 交給 Payment 用 event（見 workflow 那篇） |
| 轉售/回收的執行 | 外部動作、慢 | 方案 3 |

GG 目前沒有必須用方案 2 的場景。同一張單的事件很少，順序已由狀態機守住。

## 11. 待討論

- 付款系統需要支援 idempotency key（已決定）。如何支援，以及不支援時的做法（重試前先查詢「這筆付了沒」，即對帳 reconcile），在模組設計時討論。
- 模組之間用 API 還是 event 溝通：已決定，見 event vs api 那篇。
- audit log：已決定，見 audit log 那篇。
- Reaper 放回哪個狀態：已用 `claimed_from` 解決（備案是新增 `PAYABLE` 狀態）。見 database schema design。

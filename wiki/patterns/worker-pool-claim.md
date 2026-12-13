---
id: worker-pool-claim
title: Worker pool 搶單與四件保護（Worker pool claim）
type: pattern
summary: 誰推進狀態（sequential、partition、worker pool）和怎麼不撞是兩個問題；worker pool 用狀態欄位 CAS 搶單，加 lease + reaper、idempotency key、fencing token（attempts）四件保護
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-sequential-vs-worker-pool.md#3, raw/system-design/case-study-3c-recycling-service-sequential-vs-worker-pool.md#4, raw/system-design/case-study-3c-recycling-service-sequential-vs-worker-pool.md#5, raw/system-design/case-study-3c-recycling-service-sequential-vs-worker-pool.md#6, raw/system-design/case-study-3c-recycling-service-sequential-vs-worker-pool.md#7, raw/system-design/case-study-3c-recycling-service-sequential-vs-worker-pool.md#8, raw/system-design/case-study-3c-recycling-service-database-schema-design.md#2]
evidence: [討論結論, 示意]
related: [lease-reaper, seat-hold, idempotent-consumer, versioned-write, state-machine-ownership, gg-recycling-case-study]
status: active
created: 2026-12-06
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# Worker pool 搶單與四件保護（Worker pool claim）

> 誰推進狀態（sequential、partition、worker pool）和怎麼不撞是兩個問題；worker pool 用狀態欄位 CAS 搶單，加 lease + reaper、idempotency key、fencing token（attempts）四件保護

## 重點
- 並行模型（誰推進狀態、幾個 worker）與防撞（同一張單只讓一個成功）是兩個獨立問題 {討論結論}
- 狀態欄位本身就是 version token：`UPDATE orders SET status='PAYING' WHERE id=1001 AND status='INSPECTED'`，影響 1 列是搶到、0 列是別人先做了；看這句 SQL 的結果，不看事先讀到的狀態 {討論結論}
- 不要持有 DB 鎖時呼叫外部付款 API；改用中間狀態 `PAYING` 表示「已搶到」{討論結論}
- Idempotency key（防重複副作用）與 fencing token（擋過期 worker 寫狀態）兩者都必要：`payment_key` 只在第一次領單時產生、之後重用；`attempts` 每次領單加 1，完成時 CAS 要帶自己的編號 {討論結論}
- Lease 過期不代表 worker 停了，它可能只是很慢；所以最後一道檢查要在寫入端 {討論結論}

## 細節
**三種方案** {討論結論}：
| | 單一 sequential | partition by key | worker pool |
| --- | --- | --- | --- |
| 防撞 | 不需要 | 分區規則 | CAS + lease + fencing token |
| 同單順序 | 天生依序 | 天生依序 | 靠狀態機擋亂序 |
| 代價 | 一張卡住全部等 | head-of-line blocking、負載不均、改 worker 數要重新分區、通常要 Kafka 類系統 | 四件保護 |
| 基礎設施 | 最少 | 分區訊息系統 | 只要 Postgres |

- 分區換版時新舊 pod 可能短暫都認為擁有同一分區，所以分區之外仍建議保留 CAS；以產品類別分區會負載不均 {討論結論}
- 領單 CAS 同時寫 `status='PAYING'`、`claimed_from=<舊狀態>`、`lease_until=now()+60 秒`、`attempts=attempts+1`、`payment_key=COALESCE(payment_key, ...)`，並 `RETURNING attempts` {討論結論}
- 完成 CAS：`SET status='PAID' ... WHERE id=? AND status='PAYING' AND attempts=<自己的編號>`；Reaper 也是 CAS：lease 過期且 `attempts < 5` 放回 `claimed_from`，`>= 5` 改 `PAY_FAILED` 交人 {討論結論}
- `claimed_from` 是因為付款有兩個來源狀態（`INSPECTED`、`REACCEPTED`），reaper 要知道放回哪個 {討論結論}
- 寫共用位置（某型號的熱度表）時，就算單已分流兩個 pod 仍會撞；分區 key 要和要保護的資源同一種 key，或讓它只有一個寫入者 {討論結論}
- Sync/async（呼叫者要不要等）與 sequential/pool（幾個 worker）是兩條獨立的軸；`PAYING` 這類中間狀態來自「可能中途當機且有外部副作用」，不是 worker pool 造成的 {討論結論}
- 只用 `WHERE status='PAYING'` 有洞：被接手後的慢 worker 仍可能把別人正在進行的單改成 `PAY_FAILED`；所以完成與標失敗都要帶 `attempts` {討論結論}
- 當機例子：A 付款成功後、寫 `PAID` 前當機 → reaper 放回 → B 以 `attempts=2` 沿用同一個 `payment_key`，付款系統回「已處理」不再扣款 {示意}

## 在設計中怎麼用
- 什麼情況用：外部、慢、不能重複的步驟（付款、處置），而且一張卡住不能拖住其他張。
- 怎麼用：中間狀態 + 領單 CAS；lease 大於正常處理時間；外部 API 一律帶首次產生的 idempotency key；完成與回收都是帶 `attempts` 的 CAS；重試上限後進交人狀態。
- 代價：lease 太短會多餘重試、太長當機恢復慢；外部系統必須支援 idempotency key。

## 相關
- [[lease-reaper]]：同一套 lease 與回收
- [[seat-hold]]：同結構，回收的是資源
- [[idempotent-consumer]]：重做不重複副作用
- [[versioned-write]]：fencing token 的儲存端版本
- [[state-machine-ownership]]：狀態欄位就是 CAS 的比較值
- [[gg-recycling-case-study]]：案例脈絡

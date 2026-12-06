---
raw: raw/system-design/case-study-3c-recycling-service-sequential-vs-worker-pool.md
raw_sha256: 738770c835e8c29c17137648bef4a97993d5ba533c979403079dba3956475563
source: system-design
title: Case study：3C recycling service（GG）— Sequential vs Worker pool
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— Sequential vs Worker pool（note）

## 一句話
「誰來推進訂單狀態」（sequential、partition by key、worker pool）與「兩個 worker 拿到同一張單怎麼不撞」是兩個獨立問題；GG 的付款這類外部、慢、不能重複的步驟用 worker pool，靠狀態欄位 CAS 搶單，加 lease、reaper、idempotency key 與 fencing token（`attempts`）四件保護。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記，一律標 {討論結論}；原文寫「已決定」的項目保留「已決定」字樣，原文沒寫明是使用者決定，所以不升級為 {使用者決定}。#1001、`pay-1001-x`、t=0…64 等是教學示意值。

### 修正紀錄（文首）
- 完成時的 CAS 要帶 `attempts` 當 fencing token；reaper 把單放回 `claimed_from` 記錄的狀態；細節在「database schema design」那篇 {討論結論} (文首修正紀錄)

### §1 一句話版本
- 並行模型（誰推進狀態、幾個 worker）與防撞（同一張單只讓一個 worker 成功）是兩個獨立問題，不要混在一起 {討論結論} (§1)

### §3 三種方案
- 方案 1 單一 sequential worker：沒有衝突、最簡單；但一張單卡住（例如付款 API 慢）全部都等，吞吐量只有一個 worker {討論結論} (§3 方案 1)
- 方案 2 partition by key：用 `hash(order_id) % N` 決定分區，每個分區只有一個 worker 依序處理，同一張單依序、不同單並行、通常不用搶單 {討論結論} (§3 方案 2)
- 方案 2 的代價：同分區 head-of-line blocking、負載可能不均、worker 數量改變要重新分區、worker 掛了要有人接手分區、通常需要分區的訊息系統（例如 Kafka） {討論結論} (§3 方案 2)
- 以產品類別分區（Pod A 只做 iPhone、Pod B 只做 Mac）會負載不均，且 Pod A 當機時 iPhone 的單沒人處理 {討論結論} (§3 方案 2)
- 換版時新舊 pod 可能短暫同時認為自己擁有同一個分區，所以分區之外建議保留 CAS 當保險 {討論結論} (§3 方案 2)
- 方案 3 worker pool：單在 DB 中狀態為 `INSPECTED` 或 `REACCEPTED`，空閒 worker 用 CAS 改成 `PAYING` 搶單，搶到才付款，完成時用帶 `attempts` 的 CAS 改成 `PAID` {討論結論} (§3 方案 3)
- 方案 3 的好處是可並行、單一 worker 掛掉或單一張單卡住不影響其他、負載自動平均；代價是要 CAS、lease + reaper、idempotency key、fencing token 四件保護 {討論結論} (§3 方案 3)

### §4 CAS
- 「先讀再改」有空隙：兩個 worker 都讀到 `INSPECTED`，沒有檢查的 `UPDATE` 都成功，結果付款兩次 {討論結論} (§4)
- CAS 把檢查與修改放進同一句 SQL：`UPDATE orders SET status='PAYING' WHERE id=1001 AND status='INSPECTED'`；`WHERE` 是 Compare，`SET` 是 Swap {討論結論} (§4)
- 影響 1 列表示搶到、0 列表示別人先做了；是否搶到看這句 SQL 的結果，不看事先讀到的狀態 {討論結論} (§4)
- 狀態欄位本身就是 version token，狀態機的每一次轉換就是一次 CAS，同時檢查轉換是否合法並防止兩個 worker 相撞 {討論結論} (§4)
- 不要在持有 DB 鎖時呼叫外部付款 API；改用中間狀態 `PAYING` 表示「已搶到」，而不是持鎖 {討論結論} (§4)

### §5 Lease、Reaper、Idempotency key、Fencing token
- 要解的問題：worker 改成 `PAYING` 後當機，單會永遠卡住，也不知道當機前付款是否成功 {討論結論} (§5)
- 領單 CAS 同時寫 `status='PAYING'`、`claimed_from=status`、`lease_until=now()+60 秒`、`attempts=attempts+1`、`payment_key=COALESCE(payment_key, 'pay-'||id||'-'||gen_random_uuid())`，條件 `status IN ('INSPECTED','REACCEPTED')`，並 `RETURNING attempts` {討論結論} (§5)
- `claimed_from` 記下領單前狀態，因為 Payment 有兩個來源狀態（`INSPECTED`、`REACCEPTED`），reaper 靠它知道放回哪一個 {討論結論} (§5)
- worker 要記住 `RETURNING attempts` 拿到的編號 {討論結論} (§5)
- `payment_key` 只在第一次領單時產生、之後重用；每次重試產生新 key 會讓保護失效 {討論結論} (§5)
- 完成 CAS：`SET status='PAID', lease_until=NULL, claimed_from=NULL WHERE id=1001 AND status='PAYING' AND attempts=<自己的編號>` {討論結論} (§5)
- `attempts` 是 fencing token：每次領單加 1，過期 worker 的編號較舊，完成時影響 0 列就停手 {討論結論} (§5)
- Reaper 也是 CAS：lease 過期且 `attempts < 5` 放回 `claimed_from`；`attempts >= 5` 改成 `PAY_FAILED` 交給人處理 {討論結論} (§5)
- 若 worker 剛好在 reaper 執行前寫入 `PAID`，reaper 的 `WHERE status='PAYING'` 不成立、影響 0 列，不會蓋掉已完成的結果 {討論結論} (§5)
- 當機例子：A 付款成功後、寫 `PAID` 前當機；reaper 放回，B 以 `attempts=2` 領單並沿用同一個 `payment_key`，付款系統回「已處理」不再扣款；沒有 idempotency key 就會扣兩次 {示意} (§5)
- 慢 worker 情況：lease 過期後 B 接手，A 之後寫入時 `attempts=1` 對不上目前的 2，影響 0 列；兩邊都呼叫付款時同一個 key 也只扣一次 {討論結論} (§5)
- idempotency key（防重複副作用）與 fencing token（擋過期 worker 寫狀態）兩者都必要，不是可選 {討論結論} (§5)
- Lease 過期不代表 worker 真的停了，它可能只是很慢還在做（與租會議室的類比不同之處） {討論結論} (§5)
- Lease 長度取捨：太短，稍慢的 worker 被搶單、造成多餘重試；太長，當機後要等很久才恢復 {討論結論} (§5)

### §6 寫入同一個位置
- 各寫各的那一列（例如訂單 #1001 的估價欄位）：只要同一張單不被兩個 pod 處理就沒有 race，分區或 CAS 都可以 {討論結論} (§6)
- 寫同一個共用位置（某型號的市場熱度表、全部訂單計數）：就算單已分流，兩個 pod 仍會寫同一列，要對共用位置做 CAS 或讓它只有一個寫入者 {討論結論} (§6)
- 分區的 key 要和要保護的資源是同一種 key；熱度表是每個型號一列，就用型號分區，才能讓每一列只有一個寫入者 {討論結論} (§6)

### §7 兩條獨立的軸
- Sync/async（呼叫者要不要等結果）與 sequential/pool（幾個 worker）是兩條獨立的軸；單一 worker 加佇列是 async 也是 sequential，worker pool 不等於 async {討論結論} (§7)
- 需要 worker pool 的理由不只量大：還有某一步很慢會堵住後面、要容錯讓一個 worker 掛了其他繼續 {討論結論} (§7)
- `PAYING` 這類中間狀態不是 worker pool 造成的，而是因為步驟可能中途當機且有外部副作用；只有一個 worker 時，當機重啟後一樣要知道「付了沒」 {討論結論} (§7)
- Sync 能省掉搶單的狀態，省不掉當機後不知道付了沒的問題 {討論結論} (§7)
- 付款這種要可稽查的步驟，中間狀態同時是稽查紀錄：誰、何時、開始付款 {討論結論} (§7)

### §8 比較
- 防撞：方案 1 不需要、方案 2 靠分區規則、方案 3 靠 CAS 加 lease 與 fencing token {討論結論} (§8)
- 同一張單的順序：方案 1、2 天生依序；方案 3 靠狀態機擋掉亂序 {討論結論} (§8)
- 基礎設施：方案 1 最少、方案 2 通常要分區訊息系統、方案 3 只需要 Postgres；worker 增減在方案 2 要重新分區、方案 3 直接增減 {討論結論} (§8)
- 方案 2 沒有免除重複執行的風險；當機後重做，三種方案都需要 idempotency，方案 3 另外需要 lease {討論結論} (§8)

### §9 怎麼選
- 量很小、步驟都很快 → 方案 1 {討論結論} (§9)
- 同一個 key 連續進來很多事件且順序重要（帳戶餘額、庫存）、量大、已有 Kafka → 方案 2 {討論結論} (§9)
- 單與單互相獨立、事件少、處理時間差很大（外部 API）、基礎設施只有 Postgres → 方案 3 {討論結論} (§9)

### §10 GG 各步驟草稿建議
- 人工步驟（會計審核、倉庫簽收、客戶接受）由人的動作觸發，不需要 worker，各做一次 CAS {討論結論} (§10)
- 估價是純計算、很快、失敗可重算，用 sync API，不需要中間狀態 {討論結論} (§10)
- 付款是外部 API、慢、不能重複，用方案 3 加中間狀態、idempotency key 與 fencing token；Inspection 交給 Payment 用 event {討論結論} (§10)
- 轉售/回收的執行是外部、慢的動作，用方案 3 {討論結論} (§10)
- GG 目前沒有必須用方案 2 的場景：同一張單的事件很少，順序已由狀態機守住 {討論結論} (§10)
- 以上是草稿建議，不是定案 {討論結論} (§10 標題)

### §11 待討論
- 付款系統需要支援 idempotency key（原文標為已決定）；如何支援、以及不支援時的做法（重試前先查「這筆付了沒」，即 reconcile 對帳）留到模組設計時討論 {討論結論} (§11)
- 模組間用 API 還是 event、audit log：原文標為已決定，內容見其他篇（event vs api、audit log） {討論結論} (§11)
- Reaper 放回哪個狀態已用 `claimed_from` 解決；備案是新增 `PAYABLE` 狀態 {討論結論} (§11)

## 變更
- （首次產生）

## 候選連結
- wiki：lease-reaper（lease、reaper 放回、次數用盡轉失敗；本文用狀態欄位 CAS 而非 `FOR UPDATE SKIP LOCKED` 領單）、seat-hold（CAS 暫占加到期釋放，確認與釋放都用條件寫入）、idempotent-consumer（`payment_key` 重用、重試只生效一次）、optimistic-concurrency 與 optimistic-concurrency-x-pessimistic-lock（狀態欄位當 version token、不持鎖呼叫外部 API）、pessimistic-lock、single-writer（共用位置只有一個寫入者、分區 key 對齊要保護的資源）、postgres-hub（方案 3 只需要 Postgres）、reliable-event-processing（at-least-once 下讓效果只發生一次）、saga-compensation（`PAY_FAILED` 交人）、completion-marker（用明確信號而非時間判斷完成）、transactional-outbox（Inspection → Payment 的 event）、event-log-current-state（中間狀態兼稽查紀錄、audit log）、worker-monitor-split
- 可能新頁：fencing-token（`attempts` 當 fencing token，與 idempotency key 互補）、partition-by-key vs worker pool 的選擇（decision 或 pattern）
- system-design raw：「workflow to module & state」、「database schema design」、「event vs api」、「audit log」等 GG 系列文章
- ai-new-tech 概念：km-dreaming-design（analyzer 做成 worker pool）、dreaming 排程的單一寫入者與防重複處理（`dream/state.json` 依 sha256 標記已處理、`km.py fail` 的連續失敗次數對應 `attempts` 上限）、agent-system-memory-layers-x-saga-compensation（次數用盡停下交人）、agent 並行 subagent 領工作時的 lease 與防重複副作用

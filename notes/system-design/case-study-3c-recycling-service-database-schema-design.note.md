---
raw: raw/system-design/case-study-3c-recycling-service-database-schema-design.md
raw_sha256: 2d60ad54e1565a48745de9ca1030742d0087857de46af66b3781e609a9709b6f
source: system-design
title: Case study：3C recycling service（GG）— Database schema design
generated: 2026-12-13
---
# Case study：3C recycling service（GG）— Database schema design（note）

## 一句話
GG 的設計落成五張 Postgres 表，每張表只回答一個問題、各給不同權限：`orders` 用 `status` 做 CAS 並以 `attempts` 當 fencing token，`order_transitions` 是 trigger 強制的轉換規則 SSOT，`order_audit` 只由 trigger 追加，`outbox` 的 Relay 只能改 `sent_at`，`processed_events` 以 `(consumer, event_id)` 去重。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記，一律標 {討論結論}；#1001、C1、Wang、`pay-1001-x`、`evt-90`、`admin:ming`、時間與金額等例子值是教學示意。§9「已決定與假設」未標為使用者決定，故不標 {使用者決定}。

### 前言
- 資料庫用 Postgres（見 `db-selection`），本篇把前面的設計落成資料表的欄位、約束、權限與理由 {討論結論} (前言)

### §1 原則：每張表只回答一個問題
- `orders` 回答「這張單現在到哪一步」，每次轉換做一次 CAS 修改 {討論結論} (§1)
- `order_transitions` 回答「哪些轉換合法、誰能做」，幾乎不改，只有 migration 能改 {討論結論} (§1)
- `order_audit` 回答「過去發生了什麼」，只追加、只有 trigger 能寫 {討論結論} (§1)
- `outbox` 回答「還有哪些事件沒送出」，Relay 只能更新 `sent_at` {討論結論} (§1)
- `processed_events` 回答「這個事件、這個接收者處理過了嗎」，只追加 {討論結論} (§1)
- 表分開的好處是可以給不同的表不同的權限 {討論結論} (§1)

### §2 `orders`：目前的狀態
- `status`（`text`）同時是目前狀態與 CAS 的 version token，Worker 常用它找單所以要建索引 {討論結論} (§2)
- `customer_id` 外鍵用於範圍檢查與 RLS；`status_changed_at` 預留給卡單偵測 {討論結論} (§2)
- `device` 用 `jsonb` 放機型、客戶描述等彈性欄位 {討論結論} (§2)
- `offer_price` 用 `numeric(12,2)` 存最新出價、付款金額用它；錢不用 `float` {討論結論} (§2)
- `payment_key` 是 `text`、唯一、可為空的 idempotency key，領單時用 `COALESCE(payment_key, 'pay-' || id || '-' || gen_random_uuid())` 只產生一次 {討論結論} (§2)
- `lease_until` 記 lease 到期時間；`claimed_from` 記領單前的狀態，讓 Reaper 知道放回哪裡；付款完成後兩者清空 {討論結論} (§2)
- `attempts`（`int`，預設 0）是領單次數，同時是 fencing token {討論結論} (§2)
- 領單 SQL：`UPDATE ... SET status='PAYING', claimed_from=status, lease_until=now()+interval '60 seconds', attempts=attempts+1 WHERE status IN ('INSPECTED','REACCEPTED') RETURNING attempts`，worker 記住回傳的編號 {討論結論} (§2)
- 完成 SQL 帶上自己領單時的 attempts：`WHERE id=... AND status='PAYING' AND attempts=<領單時的值>`，並清空 `lease_until`、`claimed_from` {討論結論} (§2)
- Reaper 對 lease 過期且 `attempts < 5` 的單把 `status` 放回 `claimed_from`；`attempts >= 5` 則轉 `PAY_FAILED` {討論結論} (§2)
- 只用 `WHERE status='PAYING'` 有洞：被接手後的慢 worker 仍可能寫入；例如 A 在 t=70 嘗試寫 `PAY_FAILED` 時 B 已在 t=62 領單使 `attempts=2`，`WHERE attempts=1` 影響 0 列、A 停手 {討論結論} (§2)
- 沒有 `attempts` 時，慢 worker 會把別人正在進行的單改成 `PAY_FAILED` {討論結論} (§2)

### §3 `order_transitions`：轉換表（SSOT）
- 欄位 `from_status`、`to_status`、`writer_role`，主鍵為三者組合；新單的 `from_status` 為空 {討論結論} (§3)
- 轉換表列出每個轉換與能寫的 DB 服務身份，例如 `INSPECTED`/`REACCEPTED`→`PAYING` 與 `PAYING`→`PAID`/`PAY_FAILED` 屬 `payment_worker`，`PAYING`→`INSPECTED`/`REACCEPTED`/`PAY_FAILED` 屬 `payment_reaper`，`PAID`→`RESOLD`/`RECYCLED` 屬 `disposition_worker` {討論結論} (§3)
- 例外支線也在表中：`RECEIVED`→`MISMATCH`（`inspection_service`）、`MISMATCH`→`REOFFERED`（`valuation_service`）、`REOFFERED`→`REACCEPTED`/`REJECTED`（`customer_service`）、`REJECTED`→`RETURNING`→`RETURNED`（`inspection_service`） {討論結論} (§3)
- 流程：模組執行 CAS → 更新前 trigger 查是否有「舊狀態、新狀態、目前 DB 身份」這一列 → 有就放行，沒有就丟錯、整個 transaction 回滾 {討論結論} (§3)
- 表中沒有的轉換（例：`OFFERED`→`PAID`）被拒；轉換合法但身份不符（例：`inspection_service` 做 `INSPECTED`→`PAYING`）也被拒 {討論結論} (§3)
- 工程師個人帳號沒有 `orders` 的 `UPDATE` 權限，只有服務身份有，所以直接改狀態會被拒 {討論結論} (§3)
- 轉換表只管角色與轉換；「這張單是不是你的」是範圍條件，由 RLS 處理 {討論結論} (§3)
- 轉換表是 SSOT：只有它能改規則；trigger 即時讀它；狀態圖、權限說明、測試案例都可從它產生；程式與表不一致時以表為準；下游不回寫、程式裡不另寫一份轉換規則 {討論結論} (§3)
- 轉換表本身要受保護，只有 migration（經審查的 schema 變更）或管理員角色能改 {討論結論} (§3)
- 文件中的狀態圖與狀態表是下游、目前手寫；長期做法是用腳本從轉換表產生並在 CI 檢查是否過期 {討論結論} (§3)

### §4 `order_audit`：由 trigger 寫入
- 欄位：`id`（`bigserial`）、`order_id`、`from_status`、`to_status`、`writer`、`actor`、`detail`（`jsonb`）、`at`（`timestamptz` 預設現在）；索引 `(order_id, at)` 讓查單一訂單歷史很快 {討論結論} (§4)
- `writer` 是 DB 的 `current_user`，程式無法偽造；`actor` 是驗過 token 的真人或服務，由程式傳入；兩者一起記才能稽查對照 {討論結論} (§4)
- 用 trigger 而非程式寫入，因為程式可能忘了寫、維護腳本可能繞過模組、有人可能誤刪那一行 {討論結論} (§4)
- 程式在 transaction 開始時用 `SELECT set_config('app.actor', '<actor>', true);` 傳入 actor；第三參數 `true` 讓變數只在本 transaction 有效，避免連線池重用連線時把下一個請求記成上一個人 {討論結論} (§4)
- 流程：設 `app.actor`、`app.detail` → CAS → 更新前 trigger 查轉換表 → 更新後 trigger 寫 `order_audit` → `COMMIT`，狀態與紀錄一起成功或一起失敗 {討論結論} (§4)
- CAS 影響 0 列（重複點擊）時 trigger 不觸發，沒有多餘紀錄；未設 `actor` 的維護腳本被 trigger 拒絕；設了 `actor` 與 `detail` 則通過並留下是誰、為什麼 {討論結論} (§4)
- 服務身份對 `order_audit` 沒有 `INSERT`、`UPDATE`、`DELETE`，只有 trigger 函式能寫；稽查人員只有 `SELECT` {討論結論} (§4)

### §5 `outbox`：待送出的事件
- `event_id` 是 `uuid`、唯一、不可為空，寫入時產生一次；Relay 重送用同一個，接收端靠它去重 {討論結論} (§5)
- `payload`（`jsonb`）只放事實，例如 `{"to":"ACCEPTED"}`；接收端要細節自己讀 DB {討論結論} (§5)
- `sent_at`（可為空）取代之前的 `sent=true`；現在時間減最舊未送出事件的 `created_at` 就是事件延遲，可用來監控 {討論結論} (§5)
- 對 `id` 建只含 `sent_at IS NULL` 的部分索引，Relay 只掃未送出的列 {討論結論} (§5)
- 權限用 `GRANT UPDATE (sent_at) ON outbox TO relay;`，Relay 只能讀並只能更新 `sent_at` {討論結論} (§5)
- Relay 查詢 `SELECT * FROM outbox WHERE sent_at IS NULL ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED;`，可多個 Relay 並行不搶同一列，重複送出由接收端去重 {討論結論} (§5)

### §6 `processed_events`：已處理的事件
- 欄位 `consumer`、`event_id`、`processed_at`；主鍵是 `(consumer, event_id)` {討論結論} (§6)
- 主鍵只用 `event_id` 是陷阱：同一事件有兩個接收者時，一個處理完寫入後，另一個會誤以為已處理而跳過 {討論結論} (§6)

### §7 完整例子：客戶接受 #1001
- 一次接受出價依序碰到：設 `app.actor` → `orders` CAS → `order_transitions` 檢查 → `order_audit` 寫入 → 程式寫 `outbox` → `COMMIT`（全成功或全失敗）→ Relay 送出並更新 `sent_at` → 接收端寫 `processed_events` 後才做事 → queue 重送時主鍵衝突而跳過 {討論結論} (§7)
- outbox 列目前由程式在同一 transaction 寫入，不是 trigger {討論結論} (§7 Step 5)

### §8 對前面文件的修正
- sequential vs worker pool：完成時的 CAS 要帶 `attempts`（fencing token），Reaper 放回 `claimed_from` {討論結論} (§8)
- audit log：從「程式寫入」改成「trigger 寫入」，並新增 `writer` 欄位 {討論結論} (§8)
- event vs api：`processed_events` 主鍵改成 `(consumer, event_id)` {討論結論} (§8)
- transactional outbox：`sent` 改成 `sent_at`，Relay 可以有多個 {討論結論} (§8)

### §9 已決定與假設
- Reaper 放回 `claimed_from`；備案是新增 `PAYABLE` 狀態，要改只需改轉換表幾列 {討論結論} (§9)
- 轉換表內容目前是草稿 {討論結論} (§9)

### §10 待討論
- 未定：轉換表加 `emits_event` 欄，由 trigger 自動寫 `outbox`，讓程式不會忘 {討論結論} (§10)
- 未定：`outbox` 與 `processed_events` 的保留期限；保留期限必須比事件最久可能重送的時間更長，否則去重會失效 {討論結論} (§10)
- 未定：檢查結果存新表 `inspections` 還是 `orders.device` {討論結論} (§10)
- 未定：出價歷史存哪裡；目前只有 `orders.offer_price`（最新）加 audit 的 `detail`，估價可重現需求留待估價模組內部討論 {討論結論} (§10)
- 未定：RLS 具體規則、各 DB 角色的 `GRANT`、migration 流程 {討論結論} (§10)

## 變更
- （首次產生）

## 候選連結
- wiki：gg-recycling-case-study（topic）、gg-recycling-decisions、state-machine-ownership（`order_transitions` 由 trigger 強制）、state-transition-authz（轉換表加 writer 角色即權限表、RLS 管範圍）、single-source-of-truth（轉換表 SSOT 對照、下游可重建）、worker-pool-claim（CAS 領單、lease、idempotency key、fencing token）、lease-reaper、seat-hold（CAS 條件寫入）、trigger-audit-log、transactional-outbox、idempotent-consumer（`(consumer, event_id)` 主鍵）、event-log-current-state（`orders` 現況 vs `order_audit` 明細）、exception-state-branch（MISMATCH/REOFFERED/RETURNING 支線）、event-vs-api、bff-token-handler 與 every-layer-authn-authz（DB RLS 與 `set_config` 傳身份）、single-writer、postgres-hub、reliable-event-processing（topic）、golden-regression-gate（從轉換表產生測試案例、CI 檢查過期）
- system-design raw：case-study-3c-recycling-service-audit-log、case-study-3c-recycling-service-workflow-to-module-and-state、case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time、case-study-3c-recycling-service-authn-authz、db-selection（原文引用，未確認是否存在）
- ai-new-tech 概念：optimistic-concurrency（version token 條件寫入、不符即失敗）、single-writer（guide 6.2）、injected-context 與 SSOT 下游（從單一來源產生、可重建的複本）、agent memory transcript 層（只追加、供事後重建的紀錄）

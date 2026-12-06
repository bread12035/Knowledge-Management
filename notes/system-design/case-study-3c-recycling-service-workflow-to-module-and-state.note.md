---
raw: raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md
raw_sha256: 70d6e9e8ff06aef2430a46649118619dc4b4a2d2158b6e2a0b4eadcbeeec0206
source: system-design
title: Case study：3C recycling service（GG）— 從需求流程到模組與狀態
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— 從需求流程到模組與狀態（note）

## 一句話
把「估價 → 出價 → 收貨檢查 → 付款 → 轉售/回收」的回收流程拆成五個模組，用一份存在 DB 的 state machine 串起來；每個狀態只有一個寫入者，轉換規則由 DB trigger 強制，模組透過 seam 對外以便單獨測試。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記，一律標 {討論結論}。§5 與 §8 原文稱為「決定」，但沒有寫明是使用者做的決定，因此仍標 {討論結論}，條文中註明「原文列為設計決定」。單號 #1001、`pay-1001-x`、60 秒 lease 等是教學例子，標 {示意}。原文範圍只有軟體層面架構，是主文件，其他決定的細節在另外幾篇（sequential vs worker pool、event vs api、transactional outbox、audit log、DB selection、authn-authz、exception handling、database schema design、system design catalog）。

### §1–§2 題目與初始模組
- 業務流程：GG 先給客戶估價、會計審核後出價、客戶寄出設備、GG 收貨檢查、檢查後付款、設備轉售或回收 {討論結論} (§1)
- 初始四個模組：Customer（記錄客戶資料、好操作、可擴展）、Valuation（獨特演算法，考慮市場熱度與會計的成本與利潤）、Payment（可靠、可稽查、transactional）、Disposition（可稽查、可靠、transactional） {討論結論} (§2)

### §3–§4 為什麼要 state machine
- 多個模組處理同一台設備時，沒有共同狀態規則就沒人知道它到哪一步 {討論結論} (§3)
- 沒有 state machine 會出現三種錯誤：會計未審核就付款、同一張單付兩次、設備未收到就轉售 {討論結論} (§3)
- State machine 寫明一張單有哪些狀態、哪些狀態可以跳到哪些狀態；系統必須自己擋住不合法的跳轉 {討論結論} (§4)
- 轉換規則放在 DB 的 `order_transitions` 表，由 trigger 在每次更新前檢查 {討論結論} (§4)

### §5 付款在收貨檢查之後
- 原文列為設計決定：付款放在收貨檢查之後，設備收到前不付任何錢 {討論結論} (§5)
- 原本四個模組沒人負責收貨與檢查，因此新增第五個模組 Inspection {討論結論} (§5)

### §6 狀態順序與唯一寫入者
- 主線：`DRAFT` → `QUOTED` → `OFFERED` → `ACCEPTED` → `RECEIVED` → `INSPECTED` → `PAYING` → `PAID` → `RESOLD` / `RECYCLED` {討論結論} (§6)
- 價格不符支線：`RECEIVED` → `MISMATCH` → `REOFFERED` →（`REACCEPTED` → `PAYING`）或（`REJECTED` → `RETURNING` → `RETURNED`） {討論結論} (§6)
- `PAYING` 是付款進行中的中間狀態；可走到 `PAID` 或 `PAY_FAILED`（重試多次仍失敗，交給人處理） {討論結論} (§6)
- 終態是 `RETURNED`、`RESOLD`、`RECYCLED` {討論結論} (§6)
- 唯一寫入者：Customer 寫 `DRAFT`、`ACCEPTED`、`REACCEPTED`、`REJECTED`；Valuation（含會計審核）寫 `QUOTED`、`OFFERED`、`REOFFERED`；Inspection 寫 `RECEIVED`、`INSPECTED`、`MISMATCH`、`RETURNING`、`RETURNED`；Payment 寫 `PAYING`、`PAID`、`PAY_FAILED`；Disposition 寫 `RESOLD`、`RECYCLED` {討論結論} (§6)

### §7 State ownership
- 兩個模組能改同一個狀態會互相覆蓋，出事也查不出是誰改的 {討論結論} (§7)
- 每個狀態只有一個模組有權寫入，其他模組只能讀取或提出請求；靠程式與 DB 在入口擋住，不靠人遵守 {討論結論} (§7)
- 轉換要同時滿足兩個條件才通過：寫入者是該狀態的擁有者，且目前狀態是合法的前一狀態（例：單在 `OFFERED` 時 Payment 請求 `PAID` 被拒，因為 `PAID` 的前一狀態必須是 `PAYING`） {示意} (§7)

### §8 設計決定紀錄
- 原文列為設計決定：付款在檢查後，降低寄丟或與描述不符的風險；代價是客戶要等，且檢查後可能改價 {討論結論} (§8)
- 原文列為設計決定：會計出價（`OFFERED`）屬於 Valuation，因為出價是定價決定 {討論結論} (§8)
- 原文列為設計決定：Payment 只管「錢有沒有真的轉出去」，讓邊界清楚 {討論結論} (§8)
- 原文列為設計決定：付款系統需要支援 idempotency key，worker 當機或 lease 過期後重做不會付兩次；如何支援、不支援時怎麼辦留到模組設計 {討論結論} (§8)
- 原文列為設計決定：自動步驟（付款、處置）用 worker pool，估價用 sync，人工步驟不用 worker {討論結論} (§8)
- 原文列為設計決定：領單與完成的 CAS 都帶 `attempts` 當 fencing token，被接手後的慢 worker 無法把狀態寫壞 {討論結論} (§8)
- 原文列為設計決定：領單時記下 `claimed_from`，Reaper 把單放回該狀態，因為 Payment 的來源狀態有兩個（`INSPECTED`、`REACCEPTED`）；備案是新增 `PAYABLE` 狀態 {討論結論} (§8)
- 原文列為設計決定：模組間自動交接用「狀態即事件」，通知客戶用 outbox 加訊息；前提是所有模組共用同一個 Postgres {討論結論} (§8)
- 原文列為設計決定：`processed_events` 的主鍵是 `(consumer, event_id)`，同一事件有多個接收者時不會互相誤判為已處理 {討論結論} (§8)
- 原文列為設計決定：每次狀態轉換由 DB trigger 寫 audit log，與狀態更新同一個 transaction，記 `writer`（DB 身份）與 `actor`（真人或服務），不靠程式記得寫 {討論結論} (§8)
- 原文列為設計決定：`order_transitions` 是轉換規則的單一真實來源（SSOT），只有 migration 能改，個人帳號也改不了 {討論結論} (§8)
- 原文列為設計決定：主資料用 Postgres、彈性欄位用 `jsonb`，因為設計依賴 CAS、多筆同 transaction、唯一鍵、`SKIP LOCKED`、跨表查詢 {討論結論} (§8)
- 原文列為設計決定：授權檢查 = 角色 + 範圍 + 目前狀態；同一人同一動作在不同狀態下結果不同 {討論結論} (§8)
- 原文列為設計決定：例外流程是狀態機的支線，要有自己的狀態、唯一寫入者、權限與出口 {討論結論} (§8)
- 原文列為設計決定：價格不符走支線、客戶拒絕新價就寄回設備，避免照原價付款或手動改資料；付款金額用最新出價 {討論結論} (§8)

### §9 Seam 與測試介面
- Seam 是「不改這裡的程式就能改變行為」的地方，即模組介面所在；adapter 是站在 seam 上的具體實作（正式版連真系統，測試版是假的） {討論結論} (§9)
- 規則 1：介面就是測試面，只透過介面測試；想測介面後面的東西通常代表模組切錯 {討論結論} (§9)
- 規則 2：依賴從外面傳進來，模組不自己建立付款系統或時鐘 {討論結論} (§9)
- 規則 3：一個 adapter 是假想的 seam，兩個（正式 + 測試）才是真的；沒有東西會變動就不開 seam {討論結論} (§9)
- 各模組 seam 草稿：Customer 的 `ValuationPort`；Valuation 的 `MarketHeatSource`、`CostPolicy`；Payment 的 `PaymentGateway`、`Clock`（測試用 `FakePaymentGateway` 可模擬成功、逾時、相同 key 重複，`FakeClock` 可快轉）；狀態機的轉換表是純資料，可載入記憶體不用 DB 測；Disposition 待設計 {討論結論} (§9)
- 重複付款測試：同一 key 呼叫 `pay` 兩次，fake gateway 只扣款 1 次，兩次都回成功 {示意} (§9)
- lease 過期測試：用 `FakeClock` 快轉超過 lease 後執行 reaper，狀態回到 `claimed_from`，測試只花幾毫秒 {示意} (§9)
- 可用 Semgrep 規則禁止 domain 程式碼 import infra 模組，防止 seam 被悄悄繞過 {討論結論} (§9)

### §10 模組間溝通：API 還是 event
- 三個判斷問題：呼叫者要馬上拿答案才能繼續 → 偏 API；對方暫時掛了可晚點處理 → 偏 event；多個模組想知道同一件事 → 偏 event {討論結論} (§10)
- 交接方式：Customer → Valuation（`DRAFT` → `QUOTED`）用 API；客戶按接受（`ACCEPTED`）用 API；會計出價（`OFFERED`）用 event（草稿）；`ACCEPTED` 之後、`INSPECTED` → `PAYING`、`PAID` 之後用 event {討論結論} (§10)
- 模組間自動交接用「狀態即事件」：接收端自己去 DB 找特定狀態的單，不需要 outbox {討論結論} (§10)
- 通知客戶用訊息事件：outbox 加 idempotent consumer {討論結論} (§10)
- 訊息事件不丟的三個前提：佇列持久（待討論）、寫狀態與發事件是同一個動作（transactional outbox）、接收端能處理重複送達 {討論結論} (§10)

### §12–§13 待討論與下一步
- 待討論：模組是否放同一個 pod、程式碼與部署邊界怎麼切（進行中）；讓轉換表決定要發哪個事件（`emits_event`）；時間造成的例外（客戶太久沒回應、逾期沒寄出）與中途取消；持久佇列選型；Notification 是否獨立成模組；idempotency key 與各模組介面、adapter、測試案例留到模組設計 {討論結論} (§12)
- 下一步是程式碼設計：模組與 pod 的切分 {討論結論} (§13)

## 變更
- （首次產生）

## 候選連結
- wiki：single-writer（每個狀態唯一寫入者）、single-source-of-truth（`order_transitions` 為 SSOT、只有 migration 能改）、lease-reaper（`claimed_from`、`attempts` fencing token、`SKIP LOCKED`）、idempotent-consumer（`processed_events (consumer, event_id)`、付款 idempotency key）、transactional-outbox（通知客戶）、seat-hold（CAS 條件寫入決定唯一贏家）、pessimistic-lock、worker-monitor-split（hexagonal 的 adapter/core/port，對應 seam）、golden-regression-gate（透過介面的可執行測試）、gateway-authn-service-authz 與 identity-and-access（授權 = 角色 + 範圍 + 目前狀態）、event-log-current-state（audit log 與目前狀態）、saga-compensation（`PAY_FAILED` 交人、例外支線與出口）、postgres-hub（單一 Postgres 承擔 CAS、queue、SKIP LOCKED）、reliable-event-processing（topic）
- system-design raw：transactional-outbox-lease-reaper-idempotent-consumer-pattern、seat-hold-cas-timingwheel-outbox-ticketing-pattern、saga-outbox-idempotent-escalation-checkout-pattern、structured-rag-golden-eval-hexagonal-pattern（hexagonal / port）、pessimistic-lock-vs-occ-cas-comparison
- ai-new-tech 概念：skill-state（結構化狀態與合法轉換，對應 state machine）、optimistic-concurrency（帶版本寫入，對應 `attempts` fencing token）、agent-system-memory-layers-x-saga-compensation（自動化走到盡頭時停下交人，對應 `PAY_FAILED`）、harness 中以 fake/adapter 隔離外部工具做可重現測試

---
raw: raw/system-design/case-study-3c-recycling-service-system-design-catalog.md
raw_sha256: 78e562019c2840e6ac8b90d3344ed7e121b31165e5257aa09bebc23b9cf8f6df
source: system-design
title: Case study：3C recycling service（GG）— System design catalog
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— System design catalog（note）

## 一句話
3C 回收服務（GG）案例研究系列的設計項目總表：列出 9 份子文件、22 個已討論項目的問題與決定、8 個尚未討論項目、12 個留到模組設計時討論的項目，以及更新目錄的規則。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的總表，沒有證據標記，也沒有寫明哪些是使用者本人做的決定，一律標 {討論結論}；原文標為「草稿」的項目在主張中註明。各項決定的完整理由在對應子文件，本 note 只記總表層級的決定與指向。

### §0 目錄用途
- 這份目錄是設計項目總表，每個項目列出要解決的問題、目前的決定、狀態與記錄在哪份文件；來源是 2026-12-03 的系統設計討論 {討論結論} (§0)

### §1 文件清單
- 系列共 9 份子文件：workflow（需求流程、模組切分、狀態機、狀態所有權、seam）、seq-vs-pool（並行模型、CAS、lease 與 reaper、idempotency key、fencing token）、event-vs-api（模組間溝通、event 兩種做法、idempotent consumer）、outbox（dual write）、audit-log（trigger 寫入的稽查）、db-selection（為什麼用 Postgres）、authn-authz（權限跟狀態一起看、服務身份、事件不帶權限）、exception-handling（例外流程與價格不符支線）、schema（五張表的欄位、約束、權限、轉換表 SSOT） {討論結論} (§1)

### §2 已討論的項目：模組與狀態
- #1 模組切分：Customer、Valuation、Payment、Disposition，另外新增 Inspection（收貨與檢查） {討論結論} (§2 #1)
- #2 狀態機主線：`DRAFT` → `QUOTED` → `OFFERED` → `ACCEPTED` → `RECEIVED` → `INSPECTED` → `PAYING` → `PAID` → `RESOLD` 或 `RECYCLED`，另有 `PAY_FAILED` 與價格不符支線；要解決的是四個模組處理同一台手機時沒人知道它到哪一步 {討論結論} (§2 #2)
- #3 狀態所有權：每個狀態只有一個模組能寫入，例如 `OFFERED` 屬於 Valuation；避免兩個模組互相覆蓋又查不出是誰改的 {討論結論} (§2 #3)
- #4 付款時機：付款在收貨檢查之後，設備收到前不付錢 {討論結論} (§2 #4)
- #5 Seam（草稿）：每個模組透過 seam 對外，介面同時是測試面；一個 adapter 是假想的 seam，兩個才是真的 {討論結論} (§2 #5)

### §2 已討論的項目：並行與防撞
- #6 並行模型：自動步驟（付款、處置）用 worker pool，估價用 sync，人工步驟不用 worker；partition by key 目前用不到 {討論結論} (§2 #6)
- #7 CAS：狀態欄位本身就是 version token，每次轉換是一次 CAS；不在持有 DB 鎖時呼叫外部 API，所以用 `PAYING` 中間狀態 {討論結論} (§2 #7)
- #8 Lease 與 reaper：領單時寫入 lease，reaper 回收過期的單放回 `claimed_from`（預設；`PAYABLE` 為備案），`attempts` 超過上限轉 `PAY_FAILED` {討論結論} (§2 #8)
- #8 Idempotency key：`payment_key` 在領單時產生、存進 DB、重試時重用，解決 worker 當機後不知道付了沒 {討論結論} (§2 #8)
- #9 寫入共用位置：分區的 key 要和被保護的資源是同一種 key；共用位置要做 CAS，或只有一個寫入者 {討論結論} (§2 #9)
- #10 Sync/async 與 sequential/pool 是兩條獨立的軸；需要中間狀態的原因是「可能當機」加上「外部副作用」，不是 worker pool {討論結論} (§2 #10)
- #20 Fencing token：領單與完成的 CAS 都帶 `attempts`，被接手後的慢 worker 更新影響 0 列，於是停手 {討論結論} (§2 #20)

### §2 已討論的項目：模組間溝通與事件
- #11 API 或 event：交接點 1、3 用 API，2、4、5、6 用 event（2 是草稿），判斷用三個問題 {討論結論} (§2 #11)
- #12 Event 兩種做法：模組之間的自動交接用「狀態即事件」（前提是共用同一個 Postgres），通知客戶用「訊息事件」（outbox） {討論結論} (§2 #12)
- #13 Transactional outbox：狀態更新和事件寫入同一個 transaction；relay 先發送再標記，所以是 at-least-once；CAS 影響 1 列才寫事件 {討論結論} (§2 #13)
- #14 Idempotent consumer：接收端用 `processed_events`，主鍵 `(consumer, event_id)`，和處理動作同一個 transaction；外部副作用靠外部系統的 idempotency key {討論結論} (§2 #14)
- #22 表設計：`outbox` 有 `sent_at` 與部分索引，relay 只能更新 `sent_at`；`processed_events` 主鍵 `(consumer, event_id)` {討論結論} (§2 #22)

### §2 已討論的項目：稽查、儲存、權限
- #15 Audit log：只能追加的表，由 DB trigger 寫入；記 `writer`（DB 身份）與 `actor`（真人或服務），缺 `actor` 就拒絕；服務身份沒有 `INSERT` 權限 {討論結論} (§2 #15)
- #16 DB 選擇：Postgres，彈性欄位用 `jsonb`；MongoDB 可行但不建議；單一 JSON 不行 {討論結論} (§2 #16)
- #17 權限與狀態：授權檢查 = 角色 + 範圍 + 目前狀態；權限表與轉換表是同一張表的兩個面向（權限表為草稿）；每一層都做 AuthN 與 AuthZ 是沿用既有決定 {討論結論} (§2 #17)
- #18 服務身份：每個服務一個 service account、最小權限，reaper 與 worker 分開（服務身份表為草稿） {討論結論} (§2 #18)
- #18 事件不帶權限：事件只帶事實，接收者用自己的身份行動，真相以 DB 為準 {討論結論} (§2 #18)
- #21 轉換表（SSOT）：`order_transitions` 放在 DB，trigger 每次更新前檢查，只有 migration 能改，狀態圖從它產生（內容為草稿）；解決轉換規則散在程式碼、DB 擋不住不合法轉換與個人帳號直接改 {討論結論} (§2 #21)

### §2 已討論的項目：例外流程
- #19 價格不符：例外要和狀態一起設計；支線 `MISMATCH` → `REOFFERED` → `REACCEPTED` 或 `REJECTED` → `RETURNING` → `RETURNED`，客戶拒絕後寄回設備，付款金額用最新出價（新狀態與權限列為草稿） {討論結論} (§2 #19)

### §3 尚未討論的項目
- #23 程式碼設計：模組與 pod 切分（程式碼邊界與部署邊界怎麼切）進行中，尚未記錄 {討論結論} (§3 #23)
- #24 轉換表驅動 outbox：加 `emits_event` 欄，由 trigger 自動寫 outbox，程式不會忘；尚未開始 {討論結論} (§3 #24)
- #25 例外流程的時間與取消：客戶久未回應新價、逾期沒寄出設備、中途取消；時間也會觸發狀態轉換 {討論結論} (§3 #25)
- #26 估價模組內部：存下演算法版本與輸入以便重現與稽查、估價有效期限、市場熱度資料來源 {討論結論} (§3 #26)
- #27 卡單偵測與告警：`PAYING` 有 reaper，其他狀態卡太久（例如 `ACCEPTED` 久未簽收）由誰發現、誰通知人仍未定 {討論結論} (§3 #27)
- #28 持久佇列選型：訊息事件要用重啟後事件仍在的 queue，可參考 `pubsub-vs-nats-jetstream-comparison` {討論結論} (§3 #28)
- #29 驗證案例（golden cases）：改規則前先跑固定案例，至少含全成功、付款中途當機、價格不符 {討論結論} (§3 #29)
- #30 資料保留：`outbox`、`processed_events`、`order_audit` 的保留期限要比事件最久可能重送的時間更長 {討論結論} (§3 #30)

### §4 留到模組設計時討論的項目
- 付款系統必須支援 idempotency key（已決定）；如何支援、以及不支援時重試前先查詢「這筆付了沒」（對帳）留待模組設計 {討論結論} (§4)
- Notification 是否獨立成模組、交接點 2（會計審核是人工動作）的輸入方式、各模組介面與 adapter 與測試案例，留待模組設計 {討論結論} (§4)
- 設備資料抹除（回收手機含客戶資料）是否在範圍內，需要使用者確認 {討論結論} (§4)
- CAS 影響 0 列的被拒絕嘗試要不要記在別處（例如應用程式 log），未定 {討論結論} (§4)
- 稽查人員角色是否需要與其範圍、權限名稱與 scope 如何對應到每個 API，未定 {討論結論} (§4)
- 寄回費用與流程、價格不符的容忍範圍是業務決定 {討論結論} (§4)
- 檢查結果存新表 `inspections` 或放進 `orders.device`，未定 {討論結論} (§4)
- 出價歷史目前只有最新出價加 audit 的 `detail`，估價可重現需求在「估價模組內部」時討論 {討論結論} (§4)
- RLS 規則、各 DB 角色的 `GRANT`、migration 流程（把權限設計落成 DB 設定）留待模組設計 {討論結論} (§4)

### §5 目錄維護規則
- 新設計主題加到「已討論」表並寫明問題、決定、記錄文件；未討論項目討論完從第 3 節移到第 2 節；新待討論項目加到第 3 或第 4 節 {討論結論} (§5)

## 變更
- （首次產生）

## 候選連結
- wiki：reliable-event-processing（topic，本案例幾乎所有並行與事件決定）、transactional-outbox（#13、#22、#24）、idempotent-consumer（#14）、lease-reaper（#8）、seat-hold（同樣 CAS 占住 + reaper）、optimistic-concurrency 與 pessimistic-lock（#7 狀態即 version token 的 CAS）、single-writer（#3 狀態所有權、#9）、single-source-of-truth（#21 轉換表）、event-log-current-state（#15 只追加 audit）、postgres-hub（#16、#12 共用 Postgres）、golden-regression-gate（#29）、completion-marker（#13 relay 標記、#20）、saga-compensation（#19 價格不符與寄回、#25）、identity-and-access 與 gateway-authn-service-authz 與 bff-token-handler（#17、#18 每層 AuthN/AuthZ、RLS）、worker-monitor-split（#23 模組與 pod 切分）、event-driven-timer（#25 時間觸發轉換、#27 卡單偵測）、pubsub-delivery（#28）
- 案例系列其他篇（raw/system-design/）：case-study-3c-recycling-service-workflow-to-module-and-state、case-study-3c-recycling-service-sequential-vs-worker-pool、case-study-3c-recycling-service-event-vs-api、case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time、case-study-3c-recycling-service-audit-log、case-study-3c-recycling-service-db-selection、case-study-3c-recycling-service-authn-authz、case-study-3c-recycling-service-exception-handling、case-study-3c-recycling-service-database-schema-design
- 其他 system-design raw：pubsub-vs-nats-jetstream-comparison（#28 持久佇列選型）
- ai-new-tech 概念：km-dreaming-design（analyzer worker pool 與 sequential 的取捨，對應 #6、#10）、optimistic-concurrency（寫入附版本 hash）、single-writer（wiki 的單一寫入者原則對應狀態所有權）、golden-dataset（#29 固定案例）、agent-system-memory-layers-x-saga-compensation（停止條件後交人，對應 `PAY_FAILED` 與卡單告警）、memory 的 audit/transcript 保留（#30 資料保留）

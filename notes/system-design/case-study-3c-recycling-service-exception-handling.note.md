---
raw: raw/system-design/case-study-3c-recycling-service-exception-handling.md
raw_sha256: 9d2591505bd04ec7ab304ff41022be573b4ab194e4796910ac6c60ec428e5c6c
source: system-design
title: Case study：3C recycling service（GG）— Exception handling：例外流程要和狀態一起設計
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— Exception handling：例外流程要和狀態一起設計（note）

## 一句話
例外是狀態機的支線，不是出錯時補的程式碼：每個例外都要設計新狀態、轉換、唯一寫入者、權限列與出口；以「檢查後價格不符」為例，走 `MISMATCH` → `REOFFERED` → 客戶接受（回主線付款）或拒絕（寄回到終態）。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記；§8「已確認的決定」標 {使用者決定}，§4–§6 標為「草稿」的狀態表與權限表標 {討論結論}，其餘 {討論結論}。單 #1001、客戶 Wang、NT$7,500→5,000 是教學例子，標 {示意}。

### §1 核心觀念
- 例外是狀態機的支線，不是「出錯時再補的程式碼」 {討論結論} (§1)
- 每個例外都要同時設計五件事：新狀態、狀態之間的轉換、每個新狀態的唯一寫入者、權限表要加的列、出口（回到主線或到終態） {討論結論} (§1)
- 例外不放進狀態機，就只能靠人手動改資料，沒有紀錄，也繞過所有保護 {討論結論} (§1)

### §2 Why
- 主線只處理「一切順利」時，檢查後發現與描述不符（例：說狀況良好的 iPhone 13 螢幕有裂）沒有任何狀態能表示「價格要重談」 {討論結論} (§2)
- 缺這個狀態時只剩兩種結果：照原價付款讓 GG 虧損，或有人手動改資料、沒有紀錄也繞過狀態機 {討論結論} (§2)

### §3 What
- Exception flow 從主線某一點分出去、有自己的狀態，最後回到主線或到終態（terminal state，不再變化，例：`PAID`、`RETURNED`） {討論結論} (§3)
- 支線上的每個狀態一樣要有唯一寫入者、CAS 與 audit log；不能因為是例外就放寬規則 {討論結論} (§3)
- 規則：每個狀態都要有出口，沒有狀態可以永遠等下去 {討論結論} (§3)

### §4 價格不符的支線
- 轉換：`RECEIVED` → `INSPECTED`（符合描述）或 `MISMATCH`（不符）；`MISMATCH` → `REOFFERED` → `REACCEPTED` 或 `REJECTED`；`REJECTED` → `RETURNING` → `RETURNED`；`INSPECTED` 與 `REACCEPTED` 都 → `PAYING` {討論結論} (§4)
- 新狀態的唯一寫入者（草稿）：`MISMATCH` 由 Inspection（附實測狀況）、`REOFFERED` 由 Valuation（含會計審核）、`REACCEPTED` 與 `REJECTED` 由 Customer、`RETURNING` 與 `RETURNED` 由 Inspection {討論結論} (§4)
- `RETURNED` 是終態（設備已寄回），沒有下一步 {討論結論} (§4)
- Inspection 檢查時記下實測狀況，Valuation 依實測狀況重新估價 {討論結論} (§4 Step 1–2)
- Payment 的付款轉換有兩個來源狀態：`INSPECTED` 或 `REACCEPTED` {討論結論} (§4)
- 付款金額用最新的出價，舊出價留在 audit log {討論結論} (§4)

### §5 例子
- 單 #1001 原出價 NT$7,500，檢查發現螢幕裂痕 → `MISMATCH`；重新估價 NT$5,000 經會計審核 → `REOFFERED`（audit detail=7500→5000）；客戶接受 → `REACCEPTED`；payment-worker 付 NT$5,000 → `PAYING` → `PAID` {示意} (§5)
- audit 記錄每步的 actor（倉庫人員、會計、`customer:C1`、payment-worker）與 detail {示意} (§5)
- 「照原價付款」的風險由狀態機擋住：Payment 的 CAS 不接受 `MISMATCH` 與 `REOFFERED` 兩個來源狀態 {討論結論} (§5)

### §6 權限同步
- 新狀態要同步加進權限表，「權限跟狀態一起看」 {討論結論} (§6)
- 權限表（草稿）：倉庫人員可寫 `MISMATCH`（任何已簽收的單）；會計經 Valuation 可寫 `REOFFERED`（任何 `MISMATCH` 的單）；客戶可寫 `REACCEPTED`、`REJECTED`（只限自己的單）；倉庫人員可寫 `RETURNING`、`RETURNED`（任何 `REJECTED` 的單） {討論結論} (§6)
- 這些轉換寫進 DB 的 `order_transitions` 表（細節在 database schema design 那篇） {討論結論} (§6)

### §7 設計例外的檢查問題
- 每個新狀態有唯一寫入者嗎？有出口（回主線或到終態）嗎？ {討論結論} (§7)
- 權限表同步更新了嗎？ {討論結論} (§7)
- 既有轉換的來源狀態要不要改（例：Payment 的來源狀態變成兩個）？ {討論結論} (§7)
- audit 的 `detail` 有記下變化嗎（例：7500→5000）？ {討論結論} (§7)
- 原本的風險被擋住了嗎？ {討論結論} (§7)

### §8 已確認的決定
- 檢查後價格不符走支線：`MISMATCH` → `REOFFERED` → 客戶選擇 {使用者決定} (§8)
- 客戶拒絕新價後，GG 把設備寄回 {使用者決定} (§8)
- 付款金額用最新的出價 {使用者決定} (§8)

### §9 待討論
- 已解決：Reaper 放回單時，用領單時記下的 `claimed_from` 決定放回哪個狀態；備案是新增共同狀態 `PAYABLE`（價格已確定，可付款）（見 database schema design 與 sequential vs worker pool 兩篇） {討論結論} (§9)
- 未決：時間造成的例外（客戶太久沒回應新價、逾期沒寄出設備） {討論結論} (§9)
- 未決：客戶中途取消，哪些狀態可以取消；已付款之後不行 {討論結論} (§9)
- 未決：寄回的費用與流程，屬於業務決定 {討論結論} (§9)
- 未決：價格不符的容忍範圍，小差異是否自動接受 {討論結論} (§9)
- 未決：`RETURNING`、`RETURNED` 的寫入者是 Inspection 還是獨立的物流角色 {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- wiki：single-writer（每個新狀態一個唯一寫入者）、seat-hold（CAS 條件寫入決定狀態轉換）、lease-reaper（Reaper 依 `claimed_from` 放回）、saga-compensation（拒絕後寄回是反向流程；停止條件交人）、event-log-current-state（audit log 保留舊出價、狀態由轉換推出）、gateway-authn-service-authz 與 identity-and-access（權限表與狀態一起設計、客戶只能改自己的單）、reliable-event-processing（topic）、worker-monitor-split（payment-worker 與業務判斷分工）、golden-regression-gate（例外路徑寫成 golden case）
- system-design raw：同系列的「workflow to module & state」「authn-authz」「database schema design」「sequential vs worker pool」（目前 raw 中可能尚無對應檔）
- ai-new-tech 概念：agent 狀態機與 typed state（skill-state）、agent-system-memory-layers-x-saga-compensation（自動化走到盡頭時事先寫好出口、交人）、human-in-the-loop 審核步驟（會計審核新價）

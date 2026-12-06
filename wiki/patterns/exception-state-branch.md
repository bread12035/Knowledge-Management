---
id: exception-state-branch
title: 例外是狀態機的支線（Exception as state branch）
type: pattern
summary: 例外不是出錯時補的程式碼，而是狀態機的支線；每個例外都要設計新狀態、轉換、唯一寫入者、權限列與出口，否則只能靠人手改資料、繞過所有保護
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-exception-handling.md#1, raw/system-design/case-study-3c-recycling-service-exception-handling.md#2, raw/system-design/case-study-3c-recycling-service-exception-handling.md#3, raw/system-design/case-study-3c-recycling-service-exception-handling.md#4, raw/system-design/case-study-3c-recycling-service-exception-handling.md#7]
evidence: [討論結論, 示意]
related: [state-machine-ownership, state-transition-authz, saga-compensation, gg-recycling-decisions, gg-recycling-case-study]
status: active
created: 2026-12-06
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# 例外是狀態機的支線（Exception as state branch）

> 例外不是出錯時補的程式碼，而是狀態機的支線；每個例外都要設計新狀態、轉換、唯一寫入者、權限列與出口，否則只能靠人手改資料、繞過所有保護

## 重點
- 每個例外同時設計五件事：新狀態、轉換、每個新狀態的唯一寫入者、權限表要加的列、出口（回主線或到終態）{討論結論}
- 例外不進狀態機，就只能靠人手動改資料：沒有紀錄，也繞過 CAS、權限與稽查 {討論結論}
- 支線上的狀態一樣要有唯一寫入者、CAS 與 audit log，不能因為是例外就放寬 {討論結論}
- 每個狀態都要有出口，沒有狀態可以永遠等下去 {討論結論}

## 細節
**價格不符支線（3C 回收案例）** {討論結論}：`RECEIVED` → `MISMATCH`（Inspection 記實測狀況）→ `REOFFERED`（Valuation 依實測重估、會計審核）→ `REACCEPTED`（回主線付款）或 `REJECTED` → `RETURNING` → `RETURNED`（終態，寄回）。

- 付款因此有兩個來源狀態（`INSPECTED`、`REACCEPTED`）；Payment 的 CAS 不接受 `MISMATCH` 與 `REOFFERED`，「照原價付款」的風險由狀態機擋住 {討論結論}
- 付款金額用最新出價，舊出價留在 audit `detail`（例 7500 → 5000）{討論結論}{示意}

**設計一個例外時的檢查問題** {討論結論}：
- 每個新狀態有唯一寫入者嗎？有出口嗎？
- 權限表同步更新了嗎？
- 既有轉換的來源狀態要不要改？
- audit 的 `detail` 有記下變化嗎？
- 原本的風險被擋住了嗎？

## 在設計中怎麼用
- 什麼情況用：主線之外會發生、而且有業務後果的情況（價格不符、客戶拒絕、逾期）。
- 怎麼用：先畫主線，再對每個「如果不是這樣」問一次上面的檢查問題；新狀態一起進轉換表與權限表。
- 和 [[saga-compensation]] 的差別：Saga 的補償是自動反向動作；這裡的支線常有人參與（會計重估、客戶選擇），而且是正式的業務流程 {我的判斷}
- 代價：狀態數變多；時間造成的例外（客戶久未回應、逾期沒寄出）還沒設計 {討論結論}

## 相關
- [[state-machine-ownership]]：主線狀態機
- [[state-transition-authz]]：新狀態要進權限表
- [[saga-compensation]]：自動補償的另一種失敗處理
- [[gg-recycling-decisions]]：價格不符的三個已確認決定
- [[gg-recycling-case-study]]：案例脈絡

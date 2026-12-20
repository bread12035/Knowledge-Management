---
id: state-machine-ownership
title: 流程拆成模組與 DB 狀態機（State machine ownership）
type: pattern
summary: 把業務流程拆成模組，用存在 DB 的狀態機串起來；每個狀態只有一個寫入者，合法轉換放在 order_transitions 表由 trigger 強制，模組只透過 seam 測試
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#3, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#4, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#6, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#7, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#8, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#9, raw/system-design/case-study-3c-recycling-service-database-schema-design.md#3]
evidence: [討論結論, 示意]
related: [single-writer, worker-pool-claim, state-transition-authz, exception-state-branch, trigger-audit-log, event-vs-api, worker-monitor-split, gg-recycling-case-study, pm-agent-system-x-state-machine-ownership]
status: active
created: 2026-12-06
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 流程拆成模組與 DB 狀態機（State machine ownership）

> 把業務流程拆成模組，用存在 DB 的狀態機串起來；每個狀態只有一個寫入者，合法轉換放在 order_transitions 表由 trigger 強制，模組只透過 seam 測試

## 重點
- 多個模組處理同一張單時，沒有共同狀態規則會出現三種錯：未審核就付款、同一張單付兩次、未收到就轉售 {討論結論}
- 狀態機寫明有哪些狀態、哪些能跳到哪些；系統要自己擋住不合法的跳轉，規則放在 DB 的 `order_transitions` 表，由 trigger 在每次更新前檢查 {討論結論}
- 每個狀態只有一個模組能寫（state ownership），其他模組只能讀或提出請求；轉換要同時滿足「寫入者是擁有者」與「目前狀態是合法的前一狀態」{討論結論}
- `order_transitions` 是轉換規則的單一真實來源，只有 migration 能改，個人帳號也改不了 {討論結論}
- Seam 是「不改這裡的程式就能改變行為」的地方；介面就是測試面，依賴從外面傳入，一個 adapter 是假想的 seam、兩個（正式 + 測試）才是真的 {討論結論}

## 細節
- 3C 回收案例主線：`DRAFT` → `QUOTED` → `OFFERED` → `ACCEPTED` → `RECEIVED` → `INSPECTED` → `PAYING` → `PAID` → `RESOLD` / `RECYCLED`；`PAYING` 失敗多次走 `PAY_FAILED` 交人 {討論結論}
- 五個模組與擁有的狀態：Customer（`DRAFT`、`ACCEPTED`、`REACCEPTED`、`REJECTED`）、Valuation 含會計審核（`QUOTED`、`OFFERED`、`REOFFERED`）、Inspection（`RECEIVED`、`INSPECTED`、`MISMATCH`、`RETURNING`、`RETURNED`）、Payment、Disposition {討論結論}
- 原本四個模組沒人負責收貨與檢查，所以「付款在檢查之後」的決定催生了第五個模組 Inspection {討論結論}
- Seam 草稿：Payment 的 `PaymentGateway`、`Clock`；用 `FakePaymentGateway` 測同一 key 呼叫兩次只扣一次、用 `FakeClock` 快轉測 lease 過期，測試只花幾毫秒 {示意}
- 轉換表的每一列是「舊狀態、新狀態、能寫的 DB 服務身份」；工程師個人帳號沒有 `orders` 的 UPDATE 權限，直接改狀態會被拒；範圍（這張單是不是你的）由 RLS 處理 {討論結論}
- 文件中的狀態圖與權限說明是轉換表的下游，長期用腳本從轉換表產生並在 CI 檢查是否過期 {討論結論}
- 可用 Semgrep 規則禁止 domain 程式 import infra 模組，防止 seam 被繞過 {討論結論}

## 在設計中怎麼用
- 什麼情況用：一張單會經過多個模組、多個人與自動 worker，而且錯一步有金錢後果。
- 怎麼用：先列狀態與轉換表，標出每個狀態的唯一寫入者；轉換一律 CAS；表與 trigger 放 DB；例外也畫進狀態機（[[exception-state-branch]]）；權限與稽查掛在同一張轉換表（[[state-transition-authz]]、[[trigger-audit-log]]）。
- 代價：狀態變多後轉換表要維護；DB trigger 讓邏輯分散在程式與 DB 兩處。

## 相關
- [[single-writer]]：每個狀態一個寫入者
- [[worker-pool-claim]]：狀態欄位當 CAS 比較值
- [[state-transition-authz]]：權限表是轉換表加兩欄
- [[exception-state-branch]]：例外是狀態機的支線
- [[trigger-audit-log]]：每次轉換自動留紀錄
- [[event-vs-api]]：模組之間怎麼交接
- [[worker-monitor-split]]：seam 與 adapter 的分層
- [[gg-recycling-case-study]]：案例脈絡
- [[pm-agent-system-x-state-machine-ownership]]：跨領域：PM agent 的 db 流程

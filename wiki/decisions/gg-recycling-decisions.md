---
id: gg-recycling-decisions
title: 3C 回收案例（GG）的設計決定
type: decision
summary: GG 案例已定的選擇：付款在收貨檢查之後、6 個交接點的 API / event 選擇、模組間用狀態即事件、通知客戶用 outbox、價格不符走支線並以最新出價付款
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-event-vs-api.md#5, raw/system-design/case-study-3c-recycling-service-event-vs-api.md#6, raw/system-design/case-study-3c-recycling-service-event-vs-api.md#7, raw/system-design/case-study-3c-recycling-service-exception-handling.md#8, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#8, raw/system-design/case-study-3c-recycling-service-system-design-catalog.md#2, raw/system-design/case-study-3c-recycling-service-db-selection.md#2, raw/system-design/case-study-3c-recycling-service-db-selection.md#3, raw/system-design/case-study-3c-recycling-service-db-selection.md#5, raw/system-design/case-study-3c-recycling-service-database-schema-design.md#1]
evidence: [使用者決定, 討論結論]
related: [gg-recycling-case-study, event-vs-api, exception-state-branch, state-machine-ownership, worker-pool-claim, trigger-audit-log, state-transition-authz, btree-vs-lsm]
status: active
created: 2026-12-06
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 3C 回收案例（GG）的設計決定

> GG 案例已定的選擇：付款在收貨檢查之後、6 個交接點的 API / event 選擇、模組間用狀態即事件、通知客戶用 outbox、價格不符走支線並以最新出價付款

## 重點
- 模組間自動交接用「狀態即事件」，通知客戶用訊息事件（outbox）{使用者決定}
- 價格不符走支線 `MISMATCH` → `REOFFERED` → 客戶選擇；客戶拒絕就寄回設備；付款金額用最新出價 {使用者決定}
- 付款放在收貨檢查之後，設備收到前不付錢；代價是客戶要等、檢查後可能改價 {討論結論}
- 自動步驟（付款、處置）用 worker pool，估價用 sync，人工步驟不用 worker；領單與完成的 CAS 都帶 `attempts` 當 fencing token，領單記 `claimed_from` {討論結論}
- 每次狀態轉換由 DB trigger 寫 audit；`order_transitions` 是轉換規則的 SSOT，只有 migration 能改；主資料用 Postgres，彈性欄位用 `jsonb` {討論結論}

## 細節
**6 個交接點** {使用者決定}：
| # | 交接 | 方式 | 理由 |
| --- | --- | --- | --- |
| 1 | Customer → Valuation（`DRAFT` → `QUOTED`） | API | 估價是純計算、客戶要馬上看到、逾時可安全重試 |
| 2 | 會計出價（`OFFERED`） | event（草稿） | 人工審核，可能等數小時 |
| 3 | 客戶按接受（`ACCEPTED`） | API | 一次呼叫、一次 CAS，客戶要馬上看到 |
| 4 | `ACCEPTED` 之後 | event | 不需馬上答案、多個模組想知道 |
| 5 | Inspection → Payment（`INSPECTED` → `PAYING`） | event | 付款是動作，Payment 掛了要保留晚點處理 |
| 6 | `PAID` 之後 | event | 轉售與回收很慢、多個模組想知道 |

**證據標記說明：** 交接點、事件做法與價格不符三項，原文寫明「GG 選了／已確認的決定」，標 {使用者決定}。其他項目原文列在「設計決定紀錄」，但沒寫明由使用者決定，標 {討論結論}，不升級。

- 付款系統要支援 idempotency key（原文寫「已決定」）；如何支援、不支援時先對帳再重試，留到模組設計 {討論結論}
- 會計出價屬於 Valuation（出價是定價決定）；Payment 只管「錢有沒有真的轉出去」{討論結論}
- 授權 = 角色 + 範圍 + 目前狀態（[[state-transition-authz]]）{討論結論}
- DB 選型：先列設計依賴的五種保證（CAS、多筆同 transaction、唯一鍵、`SKIP LOCKED` 領單、跨表查詢）再比較。MongoDB 做得到 CAS，但狀態、audit、outbox 一起成功要靠多文件 transaction 或把 audit 塞進訂單文件（失去「獨立表、只給 INSERT」的保護）；單一 JSON 或 GCS 條件寫入只保證一個物件，不夠 {討論結論}
- 結論會改變的條件：資料結構極不固定且不需要跨紀錄 transaction，或寫入量大到單一 Postgres 要分片；GG 目前都不是 {討論結論}
- 五張表各回答一個問題、各給不同權限：`orders`（現況，CAS）、`order_transitions`（合法轉換，只有 migration 能改）、`order_audit`（只由 trigger 追加）、`outbox`（relay 只能改 `sent_at`）、`processed_events`（`(consumer, event_id)` 去重）{討論結論}

## 在設計中怎麼用
- 在 GG 後續設計（模組與 pod 切分、資料表、程式碼）中引用這頁，不再重談已定的交接方式與價格不符處理。
- 新增交接點或例外時，照同樣的方式記理由並加進這頁。

## 未解與衝突
- 「付款在檢查後」等設計決定紀錄沒有寫明是使用者決定；若是，下次 revisit 可升為 {使用者決定} {我的判斷}

## 相關
- [[gg-recycling-case-study]]：案例總覽與尚未討論的項目
- [[event-vs-api]]：交接選擇的三個問題
- [[exception-state-branch]]：價格不符支線
- [[state-machine-ownership]]：狀態與模組
- [[worker-pool-claim]]：付款的 worker pool
- [[trigger-audit-log]]：轉換自動留紀錄
- [[state-transition-authz]]：權限
- [[btree-vs-lsm]]：DB 底層結構的取捨

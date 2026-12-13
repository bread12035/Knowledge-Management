---
id: gg-recycling-case-study
title: 3C 回收服務案例研究（GG case study）
type: topic
summary: 用一個 3C 回收服務（估價 → 出價 → 收貨檢查 → 付款 → 轉售或回收）把狀態機、CAS、worker pool、outbox、audit、權限、例外流程串成一套完整設計
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-system-design-catalog.md#1, raw/system-design/case-study-3c-recycling-service-system-design-catalog.md#2, raw/system-design/case-study-3c-recycling-service-system-design-catalog.md#3, raw/system-design/case-study-3c-recycling-service-system-design-catalog.md#4, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#1, raw/system-design/case-study-3c-recycling-service-database-schema-design.md#8]
evidence: [討論結論]
related: [gg-recycling-decisions, state-machine-ownership, worker-pool-claim, event-vs-api, transactional-outbox, trigger-audit-log, state-transition-authz, exception-state-branch, golden-regression-gate, btree-vs-lsm, build-vs-buy]
status: active
created: 2026-12-06
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 3C 回收服務案例研究（GG case study）

> 用一個 3C 回收服務（估價 → 出價 → 收貨檢查 → 付款 → 轉售或回收）把狀態機、CAS、worker pool、outbox、audit、權限、例外流程串成一套完整設計

## 重點
- 業務流程：GG 先給客戶估價、會計審核後出價、客戶寄出設備、GG 收貨檢查、檢查後付款、設備轉售或回收 {討論結論}
- 系列共 9 份子文件，由一份目錄追蹤 22 個已討論項目、8 個尚未討論、12 個留到模組設計 {討論結論}
- 每個主題對應到一個可重用的 pattern（見下表）；已定的選擇集中在 [[gg-recycling-decisions]] {討論結論}

## 細節
| 主題 | 可重用的 pattern |
| --- | --- |
| 模組、狀態機、狀態所有權、seam | [[state-machine-ownership]] |
| 誰推進狀態、怎麼不撞 | [[worker-pool-claim]] |
| 模組交接 | [[event-vs-api]] |
| 狀態與事件同時寫 | [[transactional-outbox]] |
| 稽查 | [[trigger-audit-log]] |
| 權限 | [[state-transition-authz]] |
| 例外 | [[exception-state-branch]] |

**尚未討論** {討論結論}：
- #23 模組與 pod 切分（進行中）
- #24 轉換表加 `emits_event`，由 trigger 自動寫 outbox
- #25 時間造成的例外與取消（客戶久未回應、逾期沒寄出、中途取消）
- #26 估價模組內部：存演算法版本與輸入以便重現、估價有效期限
- #27 卡單偵測與告警：`PAYING` 有 reaper，其他狀態卡太久由誰發現
- #28 持久佇列選型（參考 [[pubsub-delivery]]）
- #29 golden cases：至少全成功、付款中途當機、價格不符（[[golden-regression-gate]]）
- #30 `outbox`、`processed_events`、`order_audit` 的保留期限要長於事件最久可能重送的時間

**留到模組設計** {討論結論}：付款不支援 idempotency key 時先對帳再重試、Notification 是否獨立、設備資料抹除是否在範圍內、稽查人員角色、RLS 與 DB 角色的 `GRANT`。

## 在設計中怎麼用
- 當成「一個有金流的多步驟業務流程」的參考設計：從狀態機開始，依序決定寫入者、並行、交接、稽查、權限、例外。
- 資料表設計與 DB 選型已整理（見 [[gg-recycling-decisions]] 的五張表與選型理由）；一般選型見 [[btree-vs-lsm]]、[[build-vs-buy]]。

## 相關
- [[gg-recycling-decisions]]：已定的選擇
- [[state-machine-ownership]]、[[worker-pool-claim]]、[[event-vs-api]]、[[transactional-outbox]]、[[trigger-audit-log]]、[[state-transition-authz]]、[[exception-state-branch]]：各主題的 pattern
- [[golden-regression-gate]]：#29 的驗證案例
- [[btree-vs-lsm]]、[[build-vs-buy]]：DB 與元件選型

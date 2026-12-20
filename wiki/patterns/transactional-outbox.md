---
id: transactional-outbox
title: Transactional outbox（業務資料與事件同交易）
type: pattern
summary: 業務變更與要發出的事件寫進同一個 DB transaction，再由 relay 送出，避免資料改了事件沒發
domains: [system-design]
sources: [raw/system-design/transactional-outbox-lease-reaper-idempotent-consumer-pattern.md#使用場景, raw/system-design/price-watch-tiered-fetch-cas-outbox-freshness-pattern.md#Why, raw/system-design/saga-outbox-idempotent-escalation-checkout-pattern.md#4, raw/system-design/dunning-retry-webhook-idempotent-timingwheel-pattern.md#4, raw/system-design/case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time.md#3, raw/system-design/case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time.md#4, raw/system-design/case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time.md#5, raw/system-design/case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time.md#7, raw/system-design/case-study-3c-recycling-service-database-schema-design.md#5]
evidence: [討論結論, 我的判斷]
related: [reliable-event-processing, idempotent-consumer, lease-reaper, saga-compensation, event-vs-api, trigger-audit-log, downstream-trigger-modes]
status: active
created: 2026-11-18
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# Transactional outbox（業務資料與事件同交易）

> 業務變更與要發出的事件寫進同一個 DB transaction，再由 relay 送出，避免資料改了事件沒發

## 重點
- 「先寫 DB 再發訊息」兩個動作不能同時成功；outbox 讓它們變成一個動作，同生共死 {討論結論}
- Producer 在一個 transaction 寫 `orders` 與 `outbox`，兩筆同時存在或同時不存在 {討論結論}
- Relay 是 at-least-once，所以 consumer 必須是 [[idempotent-consumer]] {討論結論}
- 在 Saga 中，「狀態更新」和「發下一步事件」要同一個交易，否則流程會中途斷掉 {討論結論}
- 價格監控：新價 ≠ 舊價才在同一 transaction 寫 `outbox(sku, old, new)`，變了一定發、沒變不發 {討論結論}

## 細節
- 出處：Chris Richardson（microservices.io）{討論結論}
- Worker 領 outbox 用 `FOR UPDATE SKIP LOCKED` 加 lease，當機由 [[lease-reaper]] 回收 {討論結論}
- Relay 順序必須是「先發送、再更新 `sent_at`」：反過來在兩步之間當機，事件永遠丟失；重複可以去重，丟失不行 {討論結論}
- 只在 CAS 影響 1 列（狀態真的變了）時才寫 outbox；`event_id` 寫入時產生一次，重送沿用 {討論結論}
- 只有 relay 能發布事件（可用 Semgrep 檢查）；relay 用欄位層級權限只能改 `sent_at`；多個 relay 用 `FOR UPDATE SKIP LOCKED` 不搶同一列 {討論結論}
- 消費者直接讀 DB 狀態時（狀態即事件），沒有 dual write、不需要 outbox；只有要另外發到 queue 的交接才需要（[[event-vs-api]]）{討論結論}
- 表設計：`event_id` 是 `uuid`、寫入時產生一次；`payload`（`jsonb`）只放事實，細節讓接收端自己讀 DB；只對 `sent_at IS NULL` 建部分索引；`GRANT UPDATE (sent_at) ON outbox TO relay` {討論結論}
- 監控：現在時間減最舊未送出事件的 `created_at` 就是事件延遲 {討論結論}
- 構想：轉換表加 `emits_event`，由 trigger 自動寫 outbox，程式不會忘（未開始）{討論結論}
- 高吞吐時才考慮 Debezium CDC 讀 WAL 取代輪詢 outbox {我的判斷}
- 範例 golden cases：normal (1,1,1)、producer_crash (0,0,0)、worker_crash_then_retry (1,1,1)（orders, outbox, shipments 筆數）{討論結論}

## 在設計中怎麼用
- 什麼情況用：資料變更後必須通知下游（出貨、通知、下一步 Saga）。
- 怎麼用：outbox 表欄位至少 `event_id`、`payload`、`status`、`lease_until`、`attempts`；relay 領取、送出、ack；`attempts` 超過上限進 dead-letter。
- 代價：多一張表與一個 relay；事件有延遲。

## 相關
- [[reliable-event-processing]]：整體脈絡
- [[idempotent-consumer]]：outbox 的必要搭檔
- [[lease-reaper]]：relay 當機的回收
- [[saga-compensation]]：每一步都用 outbox
- [[event-vs-api]]：何時需要 outbox、何時狀態本身就是事件
- [[trigger-audit-log]]：同一個 transaction 的稽查表
- [[downstream-trigger-modes]]：webhook 從 outbox 由 relay 送出

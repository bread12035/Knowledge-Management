---
id: event-vs-api
title: 模組交接用 API 還是 event（Event vs API）
type: pattern
summary: 要馬上拿答案才能繼續用 API；可以晚點處理、或多個模組想知道就用 event；共用一個 DB 時模組間交接用「狀態即事件」，要發到 queue 的訊息才用 outbox
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-event-vs-api.md#2, raw/system-design/case-study-3c-recycling-service-event-vs-api.md#3, raw/system-design/case-study-3c-recycling-service-event-vs-api.md#4, raw/system-design/case-study-3c-recycling-service-event-vs-api.md#7, raw/system-design/case-study-3c-recycling-service-event-vs-api.md#8, raw/system-design/case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time.md#5]
evidence: [討論結論]
related: [transactional-outbox, idempotent-consumer, pubsub-delivery, state-machine-ownership, gg-recycling-decisions]
status: active
created: 2026-12-06
last_dreamed: 2026-12-20
review_count: 1
next_review: 2026-12-27
---
# 模組交接用 API 還是 event（Event vs API）

> 要馬上拿答案才能繼續用 API；可以晚點處理、或多個模組想知道就用 event；共用一個 DB 時模組間交接用「狀態即事件」，要發到 queue 的訊息才用 outbox

## 重點
- 三個判斷問題：呼叫者要馬上拿到答案才能繼續 → 偏 API；對方暫時掛了可以晚點處理 → 偏 event；多個模組想知道同一件事 → 偏 event {討論結論}
- 「狀態即事件」：接收端自己去 DB 找特定狀態的單（例：Payment 的 worker 找 `INSPECTED`），DB 狀態本身就是事件，沒有 dual write、不需要 outbox {討論結論}
- 「訊息事件」：要另外發到 queue 的交接（通知客戶、人工步驟）才用 [[transactional-outbox]]，接收端用 `(consumer, event_id)` 去重 {討論結論}
- 事件不丟的三個前提：佇列持久、寫狀態與發事件是同一個動作（outbox）、接收端能處理重複 {討論結論}

## 細節
- `processed_events` 的主鍵是 `(consumer, event_id)`：同一事件有多個接收者時，不會互相誤判為已處理 {討論結論}
- 估價這類純計算、沒有副作用的 API，逾時可以安全重試 {討論結論}
- 人工步驟（會計審核可能等數小時）沒有人能同步等待，所以用 event {討論結論}
- 3C 回收案例 6 個交接點的實際選擇見 [[gg-recycling-decisions]]。

## 在設計中怎麼用
- 什麼情況用：拆模組時，對每個交接點各問一次三個問題，不要整個系統一律 API 或一律 event。
- 怎麼用：模組共用同一個 Postgres 時優先「狀態即事件」；只有要離開 DB 的通知才走 outbox + relay + 冪等消費；佇列要選重啟後事件仍在的（[[pubsub-delivery]]）。
- 代價：「狀態即事件」的前提是所有模組共用一個 DB；接收端要輪詢或被喚醒。

## 相關
- [[transactional-outbox]]：訊息事件的寫法
- [[idempotent-consumer]]：`(consumer, event_id)` 去重
- [[pubsub-delivery]]：持久佇列的選擇
- [[state-machine-ownership]]：狀態即事件的前提
- [[gg-recycling-decisions]]：案例中 6 個交接點的決定

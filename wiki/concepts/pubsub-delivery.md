---
id: pubsub-delivery
title: Pub/Sub 的 subscription 與送達語意（Pub/Sub delivery semantics）
type: concept
summary: Pub/Sub 的 queue、ack 狀態與 filter 都在 subscription 上；同一 subscription 的 listener 分工、不同 subscription 各收一份；ack deadline 重送加 dead letter 得到 at-least-once
domains: [system-design]
sources: [raw/system-design/pubsub-vs-nats-jetstream-comparison.md#2, raw/system-design/pubsub-vs-nats-jetstream-comparison.md#3, raw/system-design/pubsub-vs-nats-jetstream-comparison.md#4, raw/system-design/pubsub-vs-nats-jetstream-comparison.md#5, raw/system-design/pubsub-vs-nats-jetstream-comparison.md#6, raw/system-design/pubsub-vs-nats-jetstream-comparison.md#7]
evidence: [討論結論]
related: [idempotent-consumer, lease-reaper, worker-monitor-split, saga-compensation, reliable-event-processing, event-vs-api]
status: active
created: 2026-11-29
last_dreamed: 2026-12-13
review_count: 1
next_review: 2026-12-20
---
# Pub/Sub 的 subscription 與送達語意（Pub/Sub delivery semantics）

> Pub/Sub 的 queue、ack 狀態與 filter 都在 subscription 上；同一 subscription 的 listener 分工、不同 subscription 各收一份；ack deadline 重送加 dead letter 得到 at-least-once

## 重點
- Publisher 只認識 topic；topic 只負責把訊息複製給每個 subscription，不記誰讀了什麼 {討論結論}
- 沒有獨立的 queue 物件：所謂 queue 就是各 subscription 的 backlog，進度互不影響；一個 subscription 卡住不拖慢其他 subscription {討論結論}
- 同一 subscription 下多個 listener 是分工（一則只給一個）；要兩邊都收到就建兩個 subscription {討論結論}
- `ack` 才從 backlog 刪除；`nack` 立刻重送；沒回應就等 ack deadline（預設 10 秒，最長 600 秒）後重送，可能換一個 listener {討論結論}
- 失敗超過 max delivery attempts（5 到 100）轉到 dead letter topic，不再卡住主流程 {討論結論}
- 會重送，所以是 at-least-once，listener 必須冪等（[[idempotent-consumer]]）{討論結論}

## 細節
- Filter 設在 subscription 上，只比對 attributes、不看內容，建立後不能改 {討論結論}
- Service Account 只是身分，不擁有 topic；topic 屬於 project，權限由 IAM 決定 {討論結論}
- Pull：listener 主動取、自己控制速度，適合常駐 worker。Push：Pub/Sub 打 HTTPS 端點，回 2xx 即 ack，適合 Cloud Run 這類 HTTP 服務 {討論結論}
- 保存：subscription 保存到 ack 為止，預設最多 7 天、可調到 31 天 {討論結論}

**和 NATS 比較** {討論結論}：
| | GCP Pub/Sub | NATS JetStream | Core NATS |
| --- | --- | --- | --- |
| 對應 subscription | subscription | consumer | queue group |
| 保存 | 到 ack 為止 | `stream` 依大小、時間、筆數 | 不保存 |
| ack 種類 | ack / nack | `Ack`、`Nak`（可延遲）、`InProgress`、`Term`、`AckWait` | 沒有 |
| dead letter | 內建 dead letter topic | 超過 `MaxDeliver` 只發通知，要自己存 | — |
| 送達 | at-least-once（可選 exactly-once） | at-least-once，發送端可用訊息 ID 去重 | at-most-once |
| 維運 | 託管、延遲較高 | 自架、延遲很低 | 自架 |

## 在設計中怎麼用
- 什麼情況用：一個事件要給多個下游、各自進度獨立（email、billing 各一個 subscription）。
- 怎麼用：每個下游一個 subscription；listener 冪等；設 ack deadline 大於正常處理時間；設 max delivery attempts 與 dead letter topic；ack/nack 由 worker 層處理（[[worker-monitor-split]]）。
- ack deadline 到期重送和 [[lease-reaper]] 的 lease 到期放回是同一個機制：領走的工作沒在期限內完成就回到可領狀態 {我的判斷}
- 代價：重送一定會發生；dead letter 裡的訊息要有人處理（[[saga-compensation]] 的 escalation）。

## 未解與衝突
- 原文的下一步：retry policy（nack 後等多久重送）與 dead letter 的設定細節 {討論結論}

## 相關
- [[idempotent-consumer]]：at-least-once 下的去重
- [[lease-reaper]]：ack deadline 與 lease 同機制
- [[worker-monitor-split]]：worker 管 ack/nack
- [[saga-compensation]]：dead letter 之後交人
- [[reliable-event-processing]]：整體脈絡
- [[event-vs-api]]：什麼交接需要持久佇列

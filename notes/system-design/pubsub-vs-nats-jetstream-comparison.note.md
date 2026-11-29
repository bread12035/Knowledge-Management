---
raw: raw/system-design/pubsub-vs-nats-jetstream-comparison.md
raw_sha256: a3d2f9557aef42b9d3932479d982e9d4d96ce91b2e2bcb2a946e3fafd48e1b97
source: system-design
title: Pub/Sub vs NATS JetStream：topic、subscription、filter、listener、ack/nack
generated: 2026-11-29
---
# Pub/Sub vs NATS JetStream：topic、subscription、filter、listener、ack/nack（note）

## 一句話
Google Cloud Pub/Sub 的 queue、ack 狀態與 filter 都在 subscription 上：同一 subscription 的 listener 分工、不同 subscription 各收一份；靠 ack deadline、重送與 dead letter topic 做到 at-least-once。NATS 要開 JetStream 才有保存與 ack，Core NATS 是 at-most-once。

## 主張
證據標記對照：原文是與 Claude 問答整理的學習筆記，沒有證據標記，一律標 {討論結論}；數字（10 秒、600 秒、5 到 100、7 天、31 天）未附官方來源，照原文保留。

### §1 一句話版本
- Pub/Sub 的 publisher 只認識 topic，不認識收訊息的一方；誰讀、讀幾次由 subscription 決定 {討論結論} (§1)
- 同一個 subscription 底下的多個 listener 是分工，不同 subscription 是各收一份完整訊息 {討論結論} (§1)

### §2 五個角色
- Topic 只負責把訊息複製給各 subscription，不記錄誰讀了什麼 {討論結論} (§2)
- 每個 subscription 各拿一份完整訊息，自己保存 backlog 與 ack 狀態 {討論結論} (§2)
- Filter 設在 subscription 上，只比對 attributes、不看訊息內容，建立後不能修改 {討論結論} (§2)
- Listener（官方稱 subscriber client）在同一個 subscription 下，一則訊息只交給其中一個 {討論結論} (§2)
- 訊息 ack 之後才從該 subscription 的 backlog 消失 {討論結論} (§2)

### §3 兩個常見誤解
- Service Account 只是身分，不擁有 topic；topic 屬於 project，SA 能發或讀什麼由 IAM 決定 {討論結論} (§3.1)
- Pub/Sub 沒有獨立的 queue 物件，所謂 queue 就是各 subscription 的 backlog，彼此進度互不影響 {討論結論} (§3.2)
- 一個 subscription 的 listener 當機（例：`email` 卡在 `[m1, m2, m3]`）不會拖慢同一 topic 的其他 subscription（例：`billing` 只剩 `[m3]`） {討論結論} (§3.2)
- Subscription 負責五件事：保存自己那份訊息、記 ack 狀態、套用 filter、管 ack deadline / retry / dead letter、把訊息分給 listener {討論結論} (§3.2)

### §4 ack / nack 流程
- `ack` 表示處理完成，Pub/Sub 刪除該訊息 {討論結論} (§4)
- `nack` 表示處理失敗，Pub/Sub 立刻重送並將 attempt +1 {討論結論} (§4)
- Listener 沒回應時等到 ack deadline 才重送；ack deadline 預設 10 秒，最長 600 秒 {討論結論} (§4)
- Retry policy 可把立即重送改成 exponential backoff {討論結論} (§4)
- 失敗超過 max delivery attempts（可設 5 到 100）時，訊息轉到 dead letter topic，不再卡住主流程 {討論結論} (§4)
- 因為會重送，Pub/Sub 是 at-least-once，listener 的處理必須 idempotent {討論結論} (§4)

### §5 一則訊息只給一個 listener
- 同一 subscription 內由 Pub/Sub 選擇交給哪個 listener，使用者不能指定 {討論結論} (§5)
- 訊息被 nack 或逾時後重送，可能換成另一個 listener 收到 {討論結論} (§5)
- 要讓兩個 listener 都收到同一則訊息，就建兩個 subscription {討論結論} (§5)
- JetStream 的 `consumer` 對應 Pub/Sub 的 subscription：同一 consumer 多個 client 是分工，多個 consumer 是各收一份 {討論結論} (§5)
- JetStream push consumer 沒設 queue group 時只能綁一個 client，要分工必須加 queue group {討論結論} (§5)

### §6 push 與 pull subscription
- Pull subscription 由 listener 主動取訊息並自己控制速度；ack / nack 用 API 呼叫 {討論結論} (§6)
- Push subscription 由 Pub/Sub 送到 listener 的 HTTPS 網址，依回應成功率與速度自動調整送量 {討論結論} (§6)
- Push 模式回 HTTP 成功狀態碼（如 200）即 ack，回其他狀態碼或不回即 nack {討論結論} (§6)
- 選擇規則：有常駐 worker 用 pull；服務本身是 HTTP endpoint（如 Cloud Run）用 push {討論結論} (§6)
- JetStream pull consumer 由 client 呼叫 `Fetch`，push consumer 由 server 送到指定 subject {討論結論} (§6)

### §7 和 NATS 比較
- NATS 分兩層：Core NATS 只做即時轉送、不保存、沒有 ack；JetStream 才提供保存與 ack {討論結論} (§7)
- Pub/Sub 是 GCP 託管、免維運、自動擴充但延遲較高；NATS 要自己架 server、管容量與叢集，延遲很低 {討論結論} (§7)
- Pub/Sub 的 `topic` 名稱固定；NATS 的 `subject` 是階層式（如 `orders.us.new`），可用 `*`、`>` 萬用字元 {討論結論} (§7)
- Pub/Sub subscription 保存訊息到 ack 為止，預設最多 7 天、可調到 31 天；JetStream `stream` 依大小、時間、筆數等設定保存；Core NATS 不在線就收不到 {討論結論} (§7)
- JetStream 的 subject 本身就是 filter，consumer 可再設 filter subject；Pub/Sub filter 比對 attributes 且建立後不能改 {討論結論} (§7)
- JetStream ack 種類比 Pub/Sub 多：`Ack`、可延遲的 `Nak`、延長時間的 `InProgress`、不再重送的 `Term`，以及 `AckWait` 逾時 {討論結論} (§7)
- JetStream 超過 `MaxDeliver` 只發通知事件，沒有內建 dead letter，要自己接去存；Pub/Sub 有內建 dead letter topic {討論結論} (§7)
- 送達保證：Pub/Sub 是 at-least-once（可選 exactly-once）；JetStream 是 at-least-once，發送端可用訊息 ID 去重；Core NATS 是 at-most-once，可能掉訊息 {討論結論} (§7)
- Core NATS 用 queue group 讓多個 subscriber 分工 {討論結論} (§7)

### §8 下一步
- 待學：retry policy 與 dead letter topic 的設定（nack 後等多久重送、失敗幾次後放棄） {討論結論} (§8)

## 變更
- （首次產生）

## 候選連結
- wiki：idempotent-consumer（at-least-once 下 listener 必須冪等、訊息 ID 去重）、saga-compensation（重試用盡進 dead-letter）、lease-reaper（ack deadline 到期重送 ≈ lease 到期放回）、worker-monitor-split（worker 管訊息傳輸與 ack/nack）、transactional-outbox（relay 發事件到 topic）、reliable-event-processing（topic 總覽）、completion-marker（ack 作為明確完成信號）、single-writer（一則訊息只交給一個 listener）、earnings-gcp-onprem-handover（GCP 側事件觸發）
- system-design notes：webhook-idempotent-worker-outbox-pattern、transactional-outbox-lease-reaper-idempotent-consumer-pattern、dunning-retry-webhook-idempotent-timingwheel-pattern
- ai-new-tech 對應概念：km-dreaming-design 的 analyzer worker pool（多個 worker 分工同一佇列）、optimistic-concurrency（重試與衝突處理）、agent-system-memory-layers 的失敗記憶（≈ dead letter 留下失敗供人處理）

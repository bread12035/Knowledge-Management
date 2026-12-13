---
raw: raw/system-design/reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern.md
raw_sha256: 3858561146a13bf4e94efa84b3248cb67bef5cb9c082dc4931a60ed79c25195d
source: system-design
title: 端到端可靠事件：上游怎麼穩定地發，下游怎麼穩定地收
generated: 2026-12-13
---
# 端到端可靠事件：上游怎麼穩定地發，下游怎麼穩定地收（note）

## 一句話
上游用 outbox、relay、lease + reaper 保證事件不丟，代價是會重複送；下游用驗證、`event_id` 去重與 Saga 補償保證只生效一次；兩半必須一起設計，缺一半都不安全。

## 主張
證據標記對照：原文是 2026-12-11 系統設計討論的學習筆記。`[決定]` 標為既有決定（2026-12-02），標 {使用者決定}；`[建議]`、`[待決]` 與無標記內容標 {討論結論}；`[未查證]` 標 {討論結論} 並在主張中寫明未查證。訂單 7、事件 `e1`、lease 10 秒等例子值是教學示意。

### 一句話版本與 why
- 上游保證不丟，所以會重複送；下游保證只生效一次；兩半要一起設計 {討論結論} (一句話版本)
- 從「上游改資料」到「下游做完 B」中間有很多會壞的點；本篇把先前分開講的上游（outbox、relay、lease + reaper）與下游（去重、Saga）接成一條線 {討論結論} (why)

### What：名詞
- Outbox：業務資料與要發的事件寫進同一個 DB transaction {討論結論} (what)
- Relay 是從 outbox 領出事件並送出的 worker；lease 是領工作時設的有效期限，reaper 在到期沒 ack 時把工作放回 {討論結論} (what)
- At-least-once 是「寧可重複，不可丟失」；idempotent consumer 用 `event_id` 去重讓重複事件只生效一次；兩者相加得到 effectively-once 的業務效果 {討論結論} (what)
- Dead letter 是重試用盡後放一邊交給人處理的事件 {討論結論} (what)

### How：上游（保證不丟）
- Step 1：一個 transaction 同時改 `orders` 與寫 `outbox(e1)` {討論結論} (how Step 1)
- Step 2–3：Relay 用 `FOR UPDATE SKIP LOCKED` 領走事件並設 lease，送出之後才標 `sent_at` {討論結論} (how Step 2–3)
- Step 4：Relay 送出後、標記前當機時，lease 到期由 reaper 放回，別的 relay 重送，因此只會重複不會丟 {討論結論} (how Step 4)

### How：傳輸
- Webhook 以下游回 200 才算收到，沒收到就重送 {討論結論} (how 傳輸)
- Queue（例：Pub/Sub）`ack` 才刪除；沒回應時等 ack deadline 後重送，重試用盡進 dead letter {討論結論} (how 傳輸)

### How：下游（保證只生效一次）
- Step 5：先驗簽，每一層都自己驗，不相信上一層 {討論結論} (how Step 5)
- Step 6：在同一個 transaction 寫 `processed(e1)` 與業務結果；撞主鍵就是重複，直接 ack {討論結論} (how Step 6)
- Step 7：transaction 成功後才 ack 或回 200 {討論結論} (how Step 7)
- Step 8：Monitor 執行 B；B 跨多個服務時用 Saga（失敗先重試、用盡反向補償、補償失敗進 dead letter 交人）；B 要在未來某時間執行時排進排程表，由 Executor 睡到那一刻觸發 {討論結論} (how Step 8)
- 結果：事件被送兩次，B 只執行一次 {討論結論} (how)

### 壞掉的點與負責者
- 資料改了事件沒記下來由上游 outbox 負責（同一 transaction 同生共死）；relay 領了就當機由 lease + reaper 負責（到期放回）；送出但標記前當機由「先送再標」負責（只重複不丟） {討論結論} (壞掉的點表)
- 重複送達由下游 `event_id` 去重負責；偽造請求由下游每層驗證負責 {討論結論} (壞掉的點表)
- 下游處理失敗由傳輸的重送與 dead letter 負責（不卡主流程）；B 跨服務做到一半失敗由 Saga 補償負責；補償也失敗由 dead letter 加人負責，是最後一道防線 {討論結論} (壞掉的點表)

### 決定與規則
- 每一層都自己驗 token，不相信上一層（既有決定，2026-12-02） {使用者決定} (決定與規則)
- 上游原則是寧可重複不可丟失，所以 relay 順序是「先送，再標 `sent_at`」 {討論結論} (決定與規則)
- 上游能放心重送的前提是下游一定冪等 {討論結論} (決定與規則)
- 去重記錄與業務結果要在同一個 transaction，之後才 ack，否則會出現「做了但沒記」或「記了但沒做」 {討論結論} (決定與規則)
- 只在 CAS 影響 1 列（狀態真的變了）時才寫 outbox；`event_id` 在寫入時產生一次，重送沿用 {討論結論} (決定與規則)
- Saga 的每一步都用 outbox 發下一步，並帶 idempotency key（例：`{order}:{step}`） {討論結論} (決定與規則)
- 補償是新的業務動作，不是 rollback，補償也要能重複執行 {討論結論} (決定與規則)
- 規模小時用 Postgres outbox 加輪詢 relay；跨團隊或高吞吐才用 Pub/Sub、NATS JetStream、Kafka {討論結論} (決定與規則)
- 未查證：Pub/Sub ack deadline 預設 10 秒、重試用盡後進 dead letter topic；取自先前討論，未對照官方文件 {討論結論} (決定與規則)

### 容易搞錯 / 失敗診斷
- Outbox 保證不丟，不保證不重複；下游一定要去重，例如 `processed_events` 主鍵 `(consumer, event_id)` {討論結論} (失敗診斷)
- 先 ack（或先回 200）再處理、處理中當機會丟事件；修法是處理成功並寫完 `processed` 之後才 ack {討論結論} (失敗診斷)
- Relay「先標 `sent_at` 再送」在當機後會讓事件永遠丟失；修法是先送再標 {討論結論} (失敗診斷)
- Lease 太短會在處理完成前被放回而重複處理；lease 要大於正常處理時間，且下游冪等 {討論結論} (失敗診斷)
- Saga 只定義「做什麼、怎麼補償」，不保證下一步事件一定發出，所以有 Saga 仍要用 outbox 發下一步 {討論結論} (失敗診斷)
- Webhook 與 queue 的保證相同，都是 at-least-once，差別只在 ack 方式（HTTP 200 或 `ack`） {討論結論} (失敗診斷)

### 待決與下一步
- 未定：lease 與 ack deadline 的長度，目前只有「大於正常處理時間」的原則 {討論結論} (待決)
- 未定：事件帶完整資料，還是只帶 ID 讓下游回查 {討論結論} (待決)
- 未定：對外發 webhook 的重試間隔與退避、簽章防重放（例如檢查時間戳）、`processed_events` 保留期限 {討論結論} (待決)
- 下一步：寫可執行小範例，把 outbox、relay 當機、重送、下游去重串起來驗證「重複送、只生效一次」 {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：reliable-event-processing（topic，本篇幾乎是它的端到端版）、transactional-outbox、lease-reaper、idempotent-consumer、saga-compensation、pubsub-delivery（ack deadline、dead letter）、event-driven-timer（Step 8 的 Executor）、worker-monitor-split（Step 8 的 Monitor）、worker-pool-claim（`FOR UPDATE SKIP LOCKED` 與 lease）、every-layer-authn-authz 與 gateway-authn-service-authz（每層自己驗）、completion-marker（明確 ack 信號）、event-vs-api、postgres-hub（小規模用 Postgres outbox）、seat-hold（CAS 影響 1 列才寫）、trigger-audit-log（同 transaction 寫入的對照）
- system-design raw：transactional-outbox-lease-reaper-idempotent-consumer-pattern、webhook-idempotent-worker-outbox-pattern、webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison、saga-vs-transaction-compensation-comparison、saga-outbox-idempotent-escalation-checkout-pattern、pubsub-vs-nats-jetstream-comparison、scanner-executor-timingwheel-nooa-pattern
- ai-new-tech 概念：km-dreaming-design 的 analyzer worker pool（領工作、lease、重試）、optimistic-concurrency（重送下的寫入衝突）、agent-system-memory-layers-x-saga-compensation（自動化用盡後交人）、dreaming 處理狀態（`km.py mark`/`fail`，以 sha256 判斷是否已處理，相當於冪等消費）

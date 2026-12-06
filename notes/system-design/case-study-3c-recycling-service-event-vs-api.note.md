---
raw: raw/system-design/case-study-3c-recycling-service-event-vs-api.md
raw_sha256: 0223211ecba7c18c89553e12d4029de0d7e25636e2fc24b9bd50b9724bab6df3
source: system-design
title: Case study：3C recycling service（GG）— Event vs API
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— Event vs API（note）

## 一句話
模組之間交接一張單時，要馬上拿答案就用 API，可以晚點處理或多個模組想知道就用 event；GG 的 6 個交接點中，估價與按「接受」用 API，其餘用 event，模組間自動交接用「狀態即事件」，通知客戶用 outbox 訊息事件加 `(consumer, event_id)` 去重。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記；一般說明標 {討論結論}；§5、§6、§7 明寫「GG 選了／GG 的決定／決定」的項目標 {使用者決定}；單號 #1001、`evt-90`、`evt-77`、NT$8,000 是教學示意。

### 前言
- 本文接續「workflow to module & state」與「sequential vs worker pool」兩篇 {討論結論} (前言)
- 修正紀錄：`processed_events` 的主鍵改成 `(consumer, event_id)`，詳見「database schema design」 {討論結論} (前言)

### §1 為什麼要選
- GG 主線有 6 個交接點，每個交接點都是一個模組把單交給下一個模組 {討論結論} (§1)
- 溝通方式選錯的兩種後果：下游一掛上游跟著卡住；上游要知道所有下游，改一個就要改全部 {討論結論} (§1)

### §2 兩種溝通方式
- API call 是同步呼叫：A 呼叫 B 並等 B 回答才繼續 {討論結論} (§2)
- Event 只宣布某件事發生、不指定誰收，有興趣的模組自己接收處理 {討論結論} (§2)
- API 呼叫對方沒回應時呼叫者當場知道；event 發出後不保證有人收到，所以事件需要投遞保證 {討論結論} (§2)

### §3 兩者的差異
- API 呼叫者要等、要知道對方是誰與在哪；event 發出後就繼續、不需要知道接收者 {討論結論} (§3)
- 對方暫時掛了：API 呼叫當場失敗要處理；event 留在 queue，對方恢復後再處理 {討論結論} (§3)
- 結果：API 立刻在回覆裡拿到；event 之後另外通知或查詢狀態 {討論結論} (§3)
- 多個模組想知道同一件事：API 要逐一呼叫；event 發一次各自接收 {討論結論} (§3)
- 主要風險：API 是下游一掛上游跟著卡；event 是事件可能丟失或重複，要有投遞保證 {討論結論} (§3)

### §4 判斷用三個問題
- 呼叫者要馬上拿到答案才能繼續 → 偏向 API {討論結論} (§4)
- 對方暫時掛了可以晚點處理 → 偏向 event {討論結論} (§4)
- 同一件事有多個模組想知道 → 偏向 event {討論結論} (§4)

### §5 小例子：交接點 1（`DRAFT` → `QUOTED`）
- API 做法：Customer 呼叫 Valuation 估價 API，約 1 秒回覆，立刻顯示並轉 `QUOTED`；Valuation 當機時客戶看到錯誤要重試 {示意} (§5)
- Event 做法：Customer 發出「客戶送出了單」事件，Valuation 稍後估價寫入 `QUOTED`，客戶先看到「估價中」再被通知；Valuation 當機時事件還在，恢復後繼續，客戶只是等比較久 {示意} (§5)
- 兩種做法都可行，選擇取決於產品要求是「按下送出馬上看到估價」還是「送出後再通知」 {討論結論} (§5)
- GG 選「按下送出馬上看到估價」，所以交接點 1 用 API {使用者決定} (§5)

### §6 GG 的決定
- 交接點 1 Customer → Valuation（`DRAFT` → `QUOTED`）用 API：估價是純計算、馬上有結果、客戶要馬上看到；估價沒有副作用，逾時可安全重試 {使用者決定} (§6)
- 交接點 2 會計出價（`OFFERED`）用 event（草稿）：會計審核是人工步驟，可能要等數小時，沒有人能同步等待 {使用者決定} (§6)
- 交接點 3 客戶按「接受」（寫入 `ACCEPTED`）用 API：UI 對 Customer 一次呼叫、一次 CAS 完成，客戶要馬上看到「已接受」；通知別人屬於交接點 4 {使用者決定} (§6)
- 交接點 4 `ACCEPTED` 之後用 event：不需要馬上得到答案、對方掛了可晚點處理、多個模組想知道（Inspection、通知客戶） {使用者決定} (§6)
- 交接點 5 Inspection → Payment（`INSPECTED` → `PAYING`）用 event：付款是動作，不需要馬上得到結果，Payment 暫時掛了事件要保留晚點處理 {使用者決定} (§6)
- 交接點 6 `PAID` 之後用 event：轉售與回收很慢、多個模組想知道（Disposition、通知客戶） {使用者決定} (§6)
- 交接點 2 與 5 理由不同：前者是「人工審核要等」，後者是「付款是動作，可以晚點處理」 {討論結論} (§6)

### §7 Event 的兩種做法
- 狀態即事件：接收端自己去 DB 找特定狀態的單（例：Payment 找 `INSPECTED`），不需要 outbox {討論結論} (§7)
- 狀態即事件的前提是所有模組共用同一個 Postgres；模組若拆成獨立服務與獨立 DB，這個做法要改 {討論結論} (§7)
- 訊息事件：發訊息到 queue，需要 outbox 加 idempotent consumer，前提是有持久佇列 {討論結論} (§7)
- 模組之間的自動交接用「狀態即事件」 {使用者決定} (§7)
- 通知客戶用「訊息事件」（outbox） {使用者決定} (§7)
- 交接點 4 流程：Customer 在一個 transaction 裡做 CAS `OFFERED` → `ACCEPTED`（影響 1 列）並寫 outbox `OfferAccepted`；Inspection 查 `ACCEPTED` 的單加入待收貨清單；Relay 把事件發到 queue；Notification 收到後寄出寄送說明，用 `processed_events` 去重 {討論結論} (§7)
- Relay 當機時只有通知信晚寄，客戶的接受確認和倉庫的待收貨清單不受影響 {討論結論} (§7)
- 寄信重複代價低所以可接受；付款重複代價高，所以付款要用 idempotency key {討論結論} (§7)

### §8 「事件不會丟」的三個前提
- 用訊息事件時，「事件不會丟」不會自動成立 {討論結論} (§8)
- 前提 1：佇列要持久，重啟後事件還在；狀態待討論（主要是選型） {討論結論} (§8)
- 前提 2：寫入狀態和發出事件要是同一個動作，否則可能狀態改了事件沒發；見「transactional outbox」 {討論結論} (§8)
- 前提 3：事件可能重複送達，接收端要能處理重複 {討論結論} (§8)
- Idempotent consumer：接收端記下已處理的 `(consumer, event_id)`，同一接收者遇到同一 `event_id` 就跳過 {討論結論} (§8)
- 主鍵必須是 `(consumer, event_id)` 而不是只有 `event_id`；否則同一事件有兩個接收者時，一個處理完另一個會誤以為已處理 {討論結論} (§8)
- 處理順序：開始 transaction → `INSERT INTO processed_events(consumer, event_id)`，主鍵衝突就 ack 結束 → 同一 transaction 內做處理動作 → commit 後 ack {討論結論} (§8)
- commit 前當機兩筆都沒寫入，重送時正常處理；commit 後、ack 前當機，重送時主鍵衝突、跳過並 ack {討論結論} (§8)
- `event_id` 由生產端在寫入 outbox 時產生一次，Relay 重送時用同一個 id {討論結論} (§8)
- 這種去重只適用於副作用在同一個 DB；外部副作用（扣款、寄信）不能放進同一 transaction，付款要靠付款系統的 idempotency key {討論結論} (§8)

### §9 待討論
- 持久佇列如何選型，待討論 {討論結論} (§9)
- Notification 是否獨立成一個模組，模組設計時討論 {討論結論} (§9)
- 付款系統的 idempotency key，模組設計時討論 {討論結論} (§9)
- 交接點 2 會計出價的人工審核動作用 API 還是其他方式輸入，待討論 {討論結論} (§9)
- 由轉換表決定每個轉換要發哪個事件（`emits_event`），見 database schema design 待討論 {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- wiki：transactional-outbox（§7、§8 前提 2）、idempotent-consumer（`(consumer, event_id)` 主鍵與 commit/ack 順序）、reliable-event-processing（topic 總覽）、seat-hold／optimistic-concurrency（CAS 狀態轉換）、pubsub-delivery（持久佇列、at-least-once 重送）、completion-marker（用明確狀態而非時間判斷）、event-log-current-state（狀態即事件：接收端讀狀態）、saga-compensation（付款等外部副作用）、lease-reaper（接收端查待處理狀態的單）、single-writer、postgres-hub（所有模組共用同一個 Postgres 是狀態即事件的前提）、worker-monitor-split
- system-design raw：transactional-outbox-lease-reaper-idempotent-consumer-pattern、webhook-idempotent-worker-outbox-pattern、saga-outbox-idempotent-escalation-checkout-pattern、pubsub-vs-nats-jetstream-comparison、pessimistic-lock-vs-occ-cas-comparison；前文「workflow to module & state」「sequential vs worker pool」與後文「database schema design」（尚無對應 raw）
- ai-new-tech 概念：agent 之間的交接方式（同步 tool call vs 背景非同步任務）、km-dreaming-design 的 analyzer worker pool（D3）、single-writer 與 dreaming 的狀態檔（`dream/state.json` 類似「狀態即事件」：consumer 依狀態找待處理項目）、skill-state（結構化狀態驅動下一步）

---
raw: raw/system-design/webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison.md
raw_sha256: dd229ec1395921fe3dc8871b777aa660a7c40795bf1f164f0bfca64d4b41236e
source: system-design
title: 下游怎麼收 event 並執行任務：Webhook、cronjob polling、Scanner + Executor
generated: 2026-12-20
---
# 下游怎麼收 event 並執行任務：Webhook、cronjob polling、Scanner + Executor（note）

## 一句話
下游得知「該做 B 了」有三種方式：上游推（webhook，配 outbox + relay 與 `event_id` 去重）、下游定期拉（cronjob polling，配 `SKIP LOCKED` 與 CAS）、下游計時（Scanner + Executor，睡到 min-heap 堆頂、醒來先重讀 DB）；差別在「誰發現有事要做」，三者都是 at-least-once，收方一定要去重。

## 主張
證據標記對照：原文是 2026-12-11 系統設計討論的學習筆記。原文自己的標記 `[建議]` 與無標記內容標 {討論結論}；`[決定]` 原文未寫明是使用者決定，標 {討論結論} 並在主張中保留「原文標為決定」；`[已查證]` 附 PostgreSQL 官方文件者標 {官方文件}、附 DBOS blog 者標 {第三方}；`[未查證]` 標 {我的判斷}；`[待決]` 標 {討論結論} 並寫「未定」。訂單 7、`e1`、10:00/12:00/13:00 等例子值是教學示意。

### 一句話版本 / why
- 下游得知事件的三種方式：上游推給你（webhook）、你定期去問（cronjob polling）、你知道時間所以睡到那一刻（Scanner + Executor）；三者的差別是誰發現有事要做 {討論結論} (一句話版本)
- 選錯方式會造成晚到、空轉或漏掉事件 {討論結論} (why)

### what
- Webhook 是事件發生方用 HTTP 把事件推到對方 URL；可能重複送達，也可能被偽造，所以要驗簽與去重 {討論結論} (what)
- Cronjob polling 是下游定期查「有新工作嗎」 {討論結論} (what)
- Scanner + Executor：Scanner 讓排程表貼近現實（改期、取消、提前）；Executor 用 min-heap 睡到最早的事件才醒；Executor 不會自己改時間，所以需要 Scanner 更新 {討論結論} (what)
- Outbox 是業務資料與要發的事件寫進同一個 DB transaction，再由 Relay 送出 {討論結論} (what)
- Idempotent consumer 用事件 ID 去重，重複事件只生效一次 {討論結論} (what)

### how 做法 A：上游發 webhook（推）
- 上游流程：一個 transaction 同時改業務資料並寫一列 `outbox` → Relay 領走該列送出 webhook → 送成功後才標 `sent_at`；當機會重送，所以下游必須去重 {討論結論} (做法 A 上游 Step 1–3)
- 下游流程：Gateway 驗簽 → Worker 查 `event_id`，重複就 ack，新事件在同一 transaction 寫「已處理」與業務結果 → 先回 200、處理丟背景 → Monitor 做業務判斷並執行 B {討論結論} (做法 A 下游 Step 1–4)
- DB 不會自己發 webhook；DB 只記下事實（outbox），送出的是 relay {討論結論} (做法 A)

### how 做法 B：下游 cronjob polling（拉）
- 流程：Cron 每 N 分鐘醒來 → 查新的或到期的列（例 `status = pending`），用 `FOR UPDATE SKIP LOCKED` 領走 → 執行 B 後把狀態改 `done`，狀態改變用 CAS {討論結論} (做法 B Step 1–3)
- Polling 的延遲最長為一個 cron 間隔（例：每 10 分鐘就最長晚 10 分鐘） {示意} (做法 B 小例子)

### how 做法 C：Scanner + Executor（計時）
- 適用於事件時間已知的情況（例：`event_datetime` 12:00，現在 10:00） {討論結論} (做法 C)
- 流程：事件時間存在 DB 排程表 → Scanner 定期更新排程表 → Executor 載入未來事件到 min-heap、睡到堆頂時間 → 醒來先回 DB 重讀該事件，仍存在且時間沒變才觸發 B {討論結論} (做法 C Step 1–4)
- 若 Scanner 在 Executor 睡著期間把事件改期（例 12:00 → 13:00），醒來重讀後不執行，改睡到新時間 {討論結論} (做法 C 小例子)

### 三者並用：Dunning（扣款失敗重試）
- `payment_failed` 以 webhook 進來（做法 A 接收流程）→ Monitor 把 +1、+3、+7 天的重試排進排程表 → Executor 睡到每個時間點觸發（做法 C） {討論結論} (三者並用)
- Scanner 發現客戶改了卡時，把剩下的重試改成立刻重試一次 {討論結論} (三者並用)

### 三種做法比較
- 延遲：webhook 近即時加 relay 間隔；polling 最長一個 cron 間隔；Scanner + Executor 準時加 Executor 被喚醒的間隔 {討論結論} (比較表)
- 上游配合：webhook 需要上游能發；polling 不用；Scanner + Executor 不用但要知道事件時間 {討論結論} (比較表)
- 擋重複：webhook 用 `event_id` 去重；polling 用 `pending → done` 加 CAS；Scanner + Executor 觸發前重讀 DB 再用狀態擋 {討論結論} (比較表)
- 常駐行程：webhook 是接收端 endpoint；polling 只在 cron 醒來時跑；Executor 睡著時占一個行程 {討論結論} (比較表)
- 適用：webhook 用於事件在別人系統發生；polling 用於對方沒有 webhook、量小、可晚到；Scanner + Executor 用於在未來某時間點做事 {討論結論} (比較表)

### 決定與規則
- 原文標為決定（既有決定）：Earnings-pipeline 用兩個 cronjob，Scanner 更新事件時間，Executor 每 10 分鐘被喚醒、載入事件到 min-heap、睡到下一個事件 {討論結論} (決定與規則)
- 原文標為決定：每一層都自己驗 token、不相信上一層；「Gateway 驗過後下游不用重驗」的舊說法已於 2026-12-02 被取代 {討論結論} (決定與規則)
- 時間不是事件：Postgres 只在列被寫入時能推，到時間的事件要由 cron 或 Executor 盯時鐘 {討論結論} (決定與規則)
- 發 webhook 要用 outbox 加 relay，不要在改 DB 之後直接送，因為兩步之間當機會漏送 {討論結論} (決定與規則)
- 三種做法都是至少送一次（at-least-once），收方一定要去重 {討論結論} (決定與規則)
- Executor 的 heap 在記憶體，重啟後從 DB 重建，所以這個行程可以隨時丟掉 {討論結論} (決定與規則)
- 單純定時用託管 cron（K8s CronJob、pg_cron、Cloud Scheduler）就夠，有 deadline 的事件排程才自建 Executor；原文標為未查證 {我的判斷} (決定與規則)
- `NOTIFY` 在 transaction commit 後才送出，payload 預設要小於 8000 bytes（postgresql.org/docs/current/sql-notify.html） {官方文件} (決定與規則)
- `LISTEN/NOTIFY` 不保存通知，連線斷掉期間的通知會遺失；資料列是真相，通知只負責叫醒，並要有定時補查（DBOS blog） {第三方} (決定與規則)

### 容易搞錯 / 失敗診斷
- 症狀「DB 改了 webhook 沒送」的原因是 dual write 兩步之間當機，修法是 outbox 同一個 transaction {討論結論} (失敗診斷)
- 症狀「同一筆付款處理兩次」的原因是 webhook 為 at-least-once、上游會重送，修法是 `event_id` 去重且與業務結果同一個 transaction {討論結論} (失敗診斷)
- 症狀「Executor 準時觸發了已改期的事件」的原因是睡著期間 Scanner 改了時間，修法是觸發前再讀一次 DB {討論結論} (失敗診斷)
- 症狀「worker 斷線後漏掉工作」的原因是把 `NOTIFY` 當 queue，修法是資料列為真相、通知只叫醒、定時補查 {討論結論} (失敗診斷)
- 「webhook 收到後下游再去看 DB」只在雙方共用同一個 DB 時成立（此時狀態即事件，不需要 webhook）；不同系統時，事件要帶下游需要的事實 {討論結論} (失敗診斷)

### 待決與下一步
- 未定：Executor 睡醒執行完後，行程是結束還是繼續睡 {討論結論} (待決)
- 未定：事件要帶完整資料，還是只帶 ID 讓下游回查 {討論結論} (待決)
- 未定：對外發 webhook 的重試間隔與退避 {討論結論} (待決)
- 未定：簽章防重放（例如檢查時間戳） {討論結論} (待決)
- 託管 cron 加「到期掃表」的延遲取捨尚未實測 {我的判斷} (待決)
- 下一步：lease-reaper，處理 relay 領了 outbox 卻當機時工作怎麼放回去 {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- `transactional-outbox`：outbox + relay、dual write 漏送
- `idempotent-consumer`：`event_id` 去重，與業務結果同一 transaction
- `event-driven-timer`：Scanner + Executor、min-heap、醒來重讀 DB
- `lease-reaper`：`FOR UPDATE SKIP LOCKED` 領工作、relay 當機放回（原文的下一步）
- `worker-monitor-split`：Worker 管 ack、Monitor 做業務判斷
- `reliable-event-processing`：at-least-once 下只生效一次的 topic
- `earnings-gcp-onprem-handover`：Earnings-pipeline 的 Scanner/Executor 兩個 cronjob
- `every-layer-authn-authz`：每一層都自己驗 token
- `gateway-authn-service-authz`：Gateway 驗簽 / 驗證
- `event-vs-api`：何時用事件、何時用 API
- `optimistic-concurrency`、`seat-hold`：CAS 狀態轉換
- `scheduled-task-modes`、`postgres-hub`：託管 cron、pg_cron、LISTEN/NOTIFY
- `single-source-of-truth`：資料列是真相、通知只叫醒
- ai-new-tech 對應：`dreaming`（排程離線處理，類似 cron 掃表）、`skill-state-x-scheduled-task-modes`（排程任務模式）、`agent-system-memory-layers`（記憶體 heap 可丟、從 DB 重建 ↔ 衍生層可重建）

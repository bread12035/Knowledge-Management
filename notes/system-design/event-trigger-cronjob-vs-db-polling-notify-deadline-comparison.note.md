---
raw: raw/system-design/event-trigger-cronjob-vs-db-polling-notify-deadline-comparison.md
raw_sha256: c42dfd728d11741b1f8dcaacf4864a58c0b61b1116b665ee0eb1d3ecef725aa3
source: system-design
title: 事件怎麼被「發現」：兩個 cronjob、DB 輪詢、NOTIFY、睡到下一個 deadline
generated: 2026-12-20
---
# 事件怎麼被「發現」：兩個 cronjob、DB 輪詢、NOTIFY、睡到下一個 deadline（note）

## 一句話
Event-driven 設計只要回答「誰發現有事要做」與「重複事件怎麼擋」；時間觸發的事件沒有人會送通知，一定要有東西盯時鐘（pg_cron 掃表或睡到下一個 deadline），而 `NOTIFY` 只是叫醒、資料列才是真相。

## 主張
證據標記對照：原文是 2026-12-08 Claude Code session 的學習筆記。`[已查證]` 且附官方文件網址者標 {官方文件}；Cloud Tasks 無 UpdateTask 一條的來源是 API 參考的鏡像（android.googlesource.com），標 {第三方}；`[決定]` 未寫明是使用者決定，標 {討論結論}；`[建議]`、`[待決]` 與無標記內容標 {討論結論}；`[未查證]` 標 {我的判斷}；A／B、16:30／17:00 等例子值標 {示意}。原文沒有寫明任何使用者決定，故不標 {使用者決定}。

### 一句話版本
- Event-driven 只需回答兩件事：誰發現「有事要做」、重複事件怎麼擋 {討論結論} (一句話版本)
- 時間觸發的事件沒有人會「送」通知，一定要有東西盯時鐘 {討論結論} (一句話版本)

### Why
- 情境：資料是 GCS 上的 parquet 檔或 DB 列裡的時間欄位，下游要在「檔案到了」或「時間到了」時動作 {討論結論} (why)
- cronjob 輪詢最簡單，但有延遲、也會空掃 {討論結論} (why)

### What：名詞與三種發現新檔的做法
- `LISTEN / NOTIFY` 是 Postgres 內建通知：worker 先 `LISTEN`，別的連線 `NOTIFY` 時 worker 被叫醒 {討論結論} (what)
- Partial index 只替符合條件的列建索引，例：只替 `status = 'pending'` 的列索引 `fire_at` {討論結論} (what)
- 睡到下一個 deadline：程式查出最早的 deadline、睡到那一刻才醒，它不是輪詢 {討論結論} (what)
- A. 兩個 cronjob：cron 2 定時掃 GCS 與狀態檔，延遲最長一個 cron 間隔，用狀態 pending → done 並以 `ifGenerationMatch` 寫狀態檔擋重複，適合時間觸發、量小 {討論結論} (what 表格)
- B. DB 當事件來源：寫檔後插一列，worker 輪詢或被 NOTIFY 叫醒，延遲為輪詢間隔或接近即時，主鍵 = 檔案 generation 加 `ON CONFLICT DO NOTHING` 擋重複，適合要查狀態、重試次數、稽核 {討論結論} (what 表格)
- C. GCS 通知 + Pub/Sub：GCS 在檔案寫完時送通知，延遲秒級，consumer 記 (bucket, name, generation) 擋重複，適合檔案一到就要反應 {討論結論} (what 表格)

### How 模式 1：兩個 cronjob（event calendar 現行設計）
- Event crawler 每天 1:00 AM 執行，因為 FactSet 在 0am 更新 {討論結論} (模式 1 Step 1)
- Crawler 抓未來 3 天的財報並用 web search 驗證，時間不同以網路為準 {討論結論} (模式 1 Step 2)
- 全部驗證完才寫入 `watchlist.json` {討論結論} (模式 1 Step 3)
- Task dispatcher 讀 `watchlist.json` 與 `task_status.json` 濾掉已發過的，發 event 到 `pre-earnings` 或 `video2text` 的 Pub/Sub queue，再把 `task_status.json` 從 pending 改成 done {討論結論} (模式 1 Step 4–6)
- 兩個 cronjob 用兩個檔案溝通 {討論結論} (模式 1)

### How 模式 2：DB 當事件來源 + NOTIFY
- Worker 執行 `LISTEN new_event` 後睡著；producer 在 transaction 裡插一列，trigger 呼叫 `pg_notify('new_event', id)`，通知在 commit 後才送出 {討論結論} (模式 2 Step 1–2)
- Worker 被叫醒後用 `SELECT ... FOR UPDATE SKIP LOCKED` 領工作，處理完改成 done {討論結論} (模式 2 Step 3)
- Worker 啟動時與每隔約一分鐘再跑一次同樣的領工作 SQL 補漏 {討論結論} (模式 2 Step 4)
- 類比：`NOTIFY` 是門鈴、資料列是信箱裡的信；門鈴不帶信，人不在時門鈴就錯過了，信還在 {示意} (模式 2)

### How 模式 3：pg_cron 掃表 + partial index
- 用 `CREATE INDEX events_due_idx ON events (fire_at) WHERE status = 'pending';` 加 `cron.schedule('fire-events', '* * * * *', ...)`，在一個 statement 內 `UPDATE ... SET status = 'fired' WHERE status = 'pending' AND fire_at <= now() RETURNING id` 後對每個 id `pg_notify('due_event', ...)` {討論結論} (模式 3)
- 例：A（`fire_at` 16:30）與 B（17:00）都 pending，16:30 那次掃描只把 A 改成 `fired` 並通知，B 不動 {示意} (模式 3)
- 改狀態與發通知在同一個 statement，所以不會「狀態改了卻沒通知」 {討論結論} (模式 3)
- DB 內只能做到通知；要發到 Pub/Sub 還需要一個小 listener 轉送 {討論結論} (模式 3)

### How 模式 4：睡到下一個 deadline
- Executor 查 `min(fire_at)` 睡到那一刻，醒來後領走到期的列並發送 {討論結論} (模式 4 Step 1–2)
- Crawler 插入或修改時間時用 `NOTIFY` 叫醒 Executor 重算下一個時間；min-heap 細節在 scanner-executor-timingwheel-nooa-pattern 一篇 {討論結論} (模式 4 Step 3)

### 決定與規則
- Event calendar 現行設計是 crawler 與 dispatcher 兩個 cronjob，用 `watchlist.json` 與 `task_status.json` 傳遞（原文標 `[決定]`，未寫明是使用者決定） {討論結論} (決定與規則)
- 時間觸發的事件建議先用模式 3（pg_cron 掃表），要更準再用模式 4；理由是時間被修正只要改一個欄位 {討論結論} (決定與規則)
- 檔案到達觸發的事件建議用 C（GCS 通知 + Pub/Sub）再加一支定時對帳 cron 補漏；原文標未查證 {我的判斷} (決定與規則)
- 三種做法都是至少送一次（at-least-once），consumer 要用 event id 去重 {討論結論} (決定與規則)
- 一批多個 parquet 檔時，全部寫完再放 `_SUCCESS` marker，掃描只認 marker {討論結論} (決定與規則)
- 狀態檔變大或要查歷史時，把 json 換成 Postgres 表 {討論結論} (決定與規則)

### 查證過的事實
- `NOTIFY` 的通知在 transaction commit 後才送出 {官方文件} (查證過的事實)
- 同一個 transaction 內相同 channel 與相同 payload 的 `NOTIFY` 只送一次；不同 transaction 的通知依 commit 順序送出 {官方文件} (查證過的事實)
- `NOTIFY` payload 預設要小於 8000 bytes，大資料放表裡、只送 key {官方文件} (查證過的事實)
- pg_cron 1.5 起支援 `'N seconds'`（1 到 59 秒），秒數不能和其他時間欄位混用 {官方文件} (查證過的事實)
- Cloud Tasks 任務最多排在 30 天後；刪除任務後同名任務在去重期內會被拒絕，去重期最長 24 小時 {官方文件} (查證過的事實)
- Cloud Tasks 任務建立後不能更新（沒有 UpdateTask），時間變了要刪除再建 {第三方} (查證過的事實)

### 容易搞錯 / 失敗診斷
- Postgres 不會在 `fire_at` 到時自己 push：時間不是事件，Postgres 只在列被寫入時能 push；要用 pg_cron 或睡到下一個 deadline 的程式盯時鐘 {討論結論} (容易搞錯)
- 把 `NOTIFY` 當成 queue 會在 worker 斷線後漏掉工作；修法是資料列當真相、`NOTIFY` 只負責叫醒，並定時補查 {討論結論} (容易搞錯)
- 斷線期間的 `NOTIFY` 通知不會補送；原文標未查證 {我的判斷} (容易搞錯)
- 檔案在 GCS 時 DB 不知道檔案到了，寫檔的程式或 GCS 通知要負責插列 {討論結論} (容易搞錯)
- 連線經過 PgBouncer 的 transaction pooling 時 `LISTEN` 可能收不到通知，listener 要用專屬連線；原文標未查證 {我的判斷} (容易搞錯)
- Cloud Tasks 改時間後新 task 可能因同名 task 還在去重期而建立失敗，建議新 task 名稱帶版本號 {討論結論} (容易搞錯)
- 沒有 partial index 時掃表每次掃全表而變慢，修法是 `WHERE status = 'pending'` 的 partial index；原文標未查證 {我的判斷} (容易搞錯)

### 待決與下一步
- 未定：Task dispatcher 的 cron 頻率 {討論結論} (待決)
- 未定：`watchlist.json` 是整檔覆寫還是依公司更新 {討論結論} (待決)
- 未定：pending 狀態紀錄由 crawler 還是 dispatcher 建立 {討論結論} (待決)
- 未定：transactional 的範圍是否為 fetch、verify、commit 一起（目前是推測） {討論結論} (待決)
- 未定：FactSet 的 0am 與財報時間用哪個時區 {討論結論} (待決)
- 未定：是否把 json 狀態檔換成 Postgres 表 {討論結論} (待決)
- 下一步是 idempotency：重複執行也不會重複發送 {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：event-driven-timer（模式 4 睡到下一個 deadline、Scanner/Executor、min-heap）、earnings-gcp-onprem-handover（event calendar 觸發 GCP 處理，模式 1 的兩個 cronjob）、worker-pool-claim（`FOR UPDATE SKIP LOCKED` 領工作）、idempotent-consumer（at-least-once 下用 event id 去重）、transactional-outbox（DB 列當事件來源、commit 後才送）、completion-marker（`_SUCCESS` marker 只認明確完成信號）、versioned-write（狀態檔 `ifGenerationMatch` 條件寫入、generation 當主鍵）、pubsub-delivery（C 方案與 at-least-once 重送）、postgres-hub（pg_cron、LISTEN/NOTIFY 讓 Postgres 兼當 queue 與排程）、event-vs-api（狀態即事件）、reliable-event-processing（topic）、scheduled-task-modes（cron 排程的取捨）
- system-design raw：scanner-executor-timingwheel-nooa-pattern、transactional-outbox-lease-reaper-idempotent-consumer-pattern、versioned-write-gcs-generation-precondition-pattern、pubsub-vs-nats-jetstream-comparison、data-freshness-watchdog-scanner-marker-golden-pattern、system-design-component-cheatsheet
- ai-new-tech 概念：dreaming 與排程化 agent 的觸發方式（cron 定時 vs 事件喚醒）、km.py status 用 sha256 偵測 raw 變更（輪詢式變更偵測）、單一寫入者（guide 6.2）對照 crawler 寫 watchlist、dispatcher 寫狀態檔

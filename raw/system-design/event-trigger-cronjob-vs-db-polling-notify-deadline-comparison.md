---
source_project: system design & code style
source_file: claude/event-trigger-cronjob-vs-db-polling-notify-deadline-comparison.md
title: 事件怎麼被「發現」：兩個 cronjob、DB 輪詢、NOTIFY、睡到下一個 deadline
first_exported: 2026-12-13
updated: 2026-12-13
---
---
name: event-trigger-cronjob-vs-db-polling-notify-deadline-comparison
aliases: [兩個 cronjob 設計, DB 當事件來源, worker 輪詢, partial index, 睡到下一個 deadline, LISTEN/NOTIFY, pg_cron, event calendar 觸發方式, event-driven 比較]
date: 2026-12-08
sources: [https://claude.ai/code/session_01BNEgq8ZStzWjqWy6dtEjrE]
related: [[scanner-executor-timingwheel-nooa-pattern]], [[transactional-outbox-lease-reaper-idempotent-consumer-pattern]], [[versioned-write-gcs-generation-precondition-pattern]], [[pubsub-vs-nats-jetstream-comparison]], [[data-freshness-watchdog-scanner-marker-golden-pattern]], [[system-design-component-cheatsheet]]
---

# 事件怎麼被「發現」：兩個 cronjob、DB 輪詢、NOTIFY、睡到下一個 deadline

## 一句話版本

Event-driven 只要回答兩件事：**誰發現「有事要做」**，以及**重複事件怎麼擋**。時間觸發的事件沒有人會「送」通知，一定要有東西盯時鐘。

## 為什麼需要它（why）

情境：資料是 GCS 上的 parquet 檔，或 DB 列裡的時間欄位。下游要在「檔案到了」或「時間到了」時動作。
問題：用 cronjob 輪詢最簡單，但有延遲，也會空掃。要知道還有哪些做法，各自的代價是什麼。

## 它是什麼（what）

- **Polling**（輪詢）：定時去查「有沒有新工作」。
- **`LISTEN / NOTIFY`**：Postgres 內建的通知。worker 先 `LISTEN`，別的連線 `NOTIFY` 時，worker 被叫醒。
- **Partial index**（部分索引）：只替符合條件的列建索引。例：只替 `status = 'pending'` 的列索引 `fire_at`。
- **Sleep until next deadline**（睡到下一個 deadline）：程式查出最早的 deadline，睡到那一刻才醒。它不是輪詢。

三種「發現新檔」的做法：

| | A. 兩個 cronjob | B. DB 當事件來源 | C. GCS 通知 + Pub/Sub |
|---|---|---|---|
| 誰發現 | cron 2 定時掃 GCS 與狀態檔 | 寫檔後插一列，worker 輪詢或被 NOTIFY 叫醒 | GCS 在檔案寫完時送通知 |
| 延遲 | 最長一個 cron 間隔 | 輪詢間隔，或接近即時（NOTIFY） | 秒級 |
| 擋重複 | 狀態 pending → done，寫狀態檔帶 `ifGenerationMatch` | 主鍵 = 檔案 generation，`ON CONFLICT DO NOTHING` | consumer 記 (bucket, name, generation) |
| 適合 | 時間觸發、量小 | 要查狀態、重試次數、稽核 | 檔案一到就要反應 |

## 怎麼運作（how）

### 模式 1：兩個 cronjob（event calendar 現行設計）

- Step 1：Event crawler 每天 1:00 AM 執行。FactSet 在 0am 更新。
- Step 2：抓未來 3 天的財報，用 web search 驗證。時間不同以網路為準。
- Step 3：全部驗證完，才寫入 `watchlist.json`。
- Step 4：Task dispatcher 讀 `watchlist.json` 與 `task_status.json`，濾掉已發過的。
- Step 5：發 event 到 `pre-earnings` 或 `video2text` 的 Pub/Sub queue。
- Step 6：把 `task_status.json` 從 pending 改成 done。

兩個 cronjob 用兩個檔案溝通。Whiteboard：https://claude.ai/artifact/6TmUbQDYRDWNnC1PCsneF5

### 模式 2：DB 當事件來源 + NOTIFY（取代輪詢）

- Step 1：worker 執行 `LISTEN new_event`，然後睡著。
- Step 2：producer 在 transaction 裡插一列。trigger 呼叫 `pg_notify('new_event', id)`。通知在 commit 後才送出。
- Step 3：worker 被叫醒，用 `SELECT ... FOR UPDATE SKIP LOCKED` 領工作，處理完改成 done。
- Step 4：worker 啟動時與每隔一分鐘左右，再查一次同樣的領工作 SQL，補漏。

類比：`NOTIFY` 是門鈴，資料列是信箱裡的信。不一樣的地方：門鈴不帶信，你不在家時門鈴就錯過了，信還在。

### 模式 3：時間欄位 → pg_cron 掃表 + partial index（Index 方案）

```sql
CREATE INDEX events_due_idx ON events (fire_at) WHERE status = 'pending';

SELECT cron.schedule('fire-events', '* * * * *', $$
  WITH due AS (
    UPDATE events SET status = 'fired'
    WHERE status = 'pending' AND fire_at <= now()
    RETURNING id)
  SELECT pg_notify('due_event', id::text) FROM due $$);
```

輸入：A（`fire_at` 16:30）與 B（17:00），都是 pending。
16:30 的那次掃描：A 變 `fired` 並發出通知。B 不動。
改狀態與發通知在同一個 statement，所以不會「狀態改了卻沒通知」。DB 內只能做到通知。要發到 Pub/Sub，還要一個小 listener 轉送。

### 模式 4：睡到下一個 deadline

- Step 1：Executor 查 `min(fire_at)`，睡到那一刻。
- Step 2：醒來後，領走到期的列並發送。
- Step 3：crawler 插入或修改時間時，用 `NOTIFY` 叫醒 Executor 重算下一個時間。

細節與 min-heap 見 [[scanner-executor-timingwheel-nooa-pattern]]。

## 決定與規則

- `[決定]` event calendar 現行設計：crawler 與 dispatcher 兩個 cronjob，用 `watchlist.json` 與 `task_status.json` 傳遞。
- `[建議]` 時間觸發的事件：先用模式 3（pg_cron 掃表）。要更準再用模式 4。理由：時間被修正只要改一個欄位。
- `[建議]` 檔案到達觸發的事件：用 C（GCS 通知 + Pub/Sub），再加一支定時對帳 cron 補漏。`[未查證]`
- `[建議]` 三種做法都是至少送一次（at-least-once）。consumer 要用 event id 去重。見 [[transactional-outbox-lease-reaper-idempotent-consumer-pattern]]。
- `[建議]` 一批多個 parquet 檔：全部寫完再放 `_SUCCESS` marker，掃描只認 marker。
- `[建議]` 狀態檔變大或要查歷史：把 json 換成 Postgres 表。

查證過的事實：

- `[已查證]` `NOTIFY` 通知在 transaction commit 後才送出。同一個 transaction 內相同 channel 與相同 payload 只送一次。不同 transaction 的通知依 commit 順序送出。payload 預設要小於 8000 bytes，大資料要放表裡、只送 key。來源：https://www.postgresql.org/docs/current/interactive/sql-notify.html 、https://man.archlinux.org/man/NOTIFY.7.en.txt
- `[已查證]` pg_cron 1.5 起支援 `'N seconds'`（1 到 59 秒）。秒數不能和其他時間欄位混用。來源：https://github.com/citusdata/pg_cron/releases 、https://access.crunchydata.com/documentation/pg_cron/latest/
- `[已查證]` Cloud Tasks：任務最多排在 30 天後。刪除任務後，同名任務在去重期內會被拒絕，去重期最長 24 小時。來源：https://docs.cloud.google.com/tasks/docs/quotas
- `[已查證]` Cloud Tasks 任務建立後不能更新，沒有 UpdateTask。時間變了要刪除再建。來源：Cloud Tasks API 參考 https://android.googlesource.com/platform/external/python/google-api-python-client/+/8289ae99b/docs/dyn/cloudtasks_v2.projects.locations.queues.tasks.html

## 容易搞錯 / 失敗診斷

- 症狀：以為 Postgres 會在 `fire_at` 到時自己 push。原因：時間不是事件。Postgres 只在「列被寫入」時能 push。修法：用 pg_cron 或睡到下一個 deadline 的程式盯時鐘。
- 症狀：worker 斷線後漏掉工作。原因：把 `NOTIFY` 當成 queue。修法：資料列是真相，`NOTIFY` 只負責叫醒，並定時補查。`[未查證]` 斷線期間的通知不會補送。
- 症狀：檔案到了，DB 沒反應。原因：檔案在 GCS，DB 不知道。修法：寫檔的程式或 GCS 通知要負責插列。
- 症狀：`LISTEN` 收不到通知。可能原因：連線經過 PgBouncer 的 transaction pooling。修法：listener 用專屬連線。`[未查證]`
- 症狀：Cloud Tasks 改時間後，新 task 建立失敗。原因：同名 task 還在去重期。修法：新 task 名稱帶版本號。`[建議]`
- 症狀：掃表變慢。原因：沒有 partial index，每次掃全表。修法：`WHERE status = 'pending'` 的 partial index。`[未查證]`

## 待決與下一步

- `[待決]` Task dispatcher 的 cron 頻率。
- `[待決]` `watchlist.json` 是整檔覆寫，還是依公司更新。
- `[待決]` pending 的狀態紀錄由 crawler 還是 dispatcher 建立。
- `[待決]` Transactional 的範圍：fetch、verify、commit 一起，這是推測。
- `[待決]` FactSet 的 0am 與財報時間用哪個時區。
- `[待決]` 要不要把 json 狀態檔換成 Postgres 表。
- 下一步：idempotency（重複執行也不會重複發送）。

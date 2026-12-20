---
id: downstream-trigger-modes
title: 下游怎麼知道該做事：推、拉、計時（Downstream trigger modes）
type: pattern
summary: 下游得知「該做 B 了」有三種方式：上游推（webhook + outbox）、下游定期拉（cron polling + SKIP LOCKED）、下游計時（排程表 + 睡到 deadline）；時間不是事件，一定要有東西盯時鐘；NOTIFY 只是叫醒，資料列才是真相
domains: [system-design]
sources: [raw/system-design/webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison.md#怎麼運作（how）, raw/system-design/webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison.md#三種做法比較, raw/system-design/webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison.md#決定與規則, raw/system-design/event-trigger-cronjob-vs-db-polling-notify-deadline-comparison.md#怎麼運作（how）, raw/system-design/event-trigger-cronjob-vs-db-polling-notify-deadline-comparison.md#決定與規則, raw/system-design/event-trigger-cronjob-vs-db-polling-notify-deadline-comparison.md#容易搞錯 / 失敗診斷]
evidence: [討論結論, 官方文件, 第三方, 我的判斷, 示意]
related: [event-driven-timer, transactional-outbox, idempotent-consumer, completion-marker, earnings-gcp-onprem-handover, pubsub-delivery]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# 下游怎麼知道該做事：推、拉、計時（Downstream trigger modes）

> 下游得知「該做 B 了」有三種方式：上游推（webhook + outbox）、下游定期拉（cron polling + SKIP LOCKED）、下游計時（排程表 + 睡到 deadline）；時間不是事件，一定要有東西盯時鐘；NOTIFY 只是叫醒，資料列才是真相

## 重點
- Event-driven 設計只要回答兩件事：誰發現「有事要做」、重複事件怎麼擋；三種做法都是 at-least-once，收方一定要去重 {討論結論}
- 推（webhook）：DB 不會自己發 webhook，只記下事實（outbox），送出的是 relay；不要在改 DB 之後直接送，兩步之間當機會漏送 {討論結論}
- 拉（polling）：cron 每 N 分鐘醒來，用 `FOR UPDATE SKIP LOCKED` 領 `pending` 的列並用 CAS 改成 done；延遲最長一個間隔 {討論結論}
- 計時：Postgres 只在列被寫入時能 push，到時間的事件要由 pg_cron 掃表或 Executor 睡到最早的 `fire_at`；醒來先重讀 DB，改期了就改睡到新時間 {討論結論}
- `LISTEN / NOTIFY` 是門鈴不是信：斷線期間的通知不會補送，所以資料列當真相、NOTIFY 只負責叫醒，並定時補查 {討論結論}{我的判斷}

## 細節
| | 推（webhook） | 拉（polling） | 計時（Scanner + Executor） |
| --- | --- | --- | --- |
| 延遲 | 近即時 + relay 間隔 | 最長一個 cron 間隔 | 準時 |
| 上游配合 | 要能發 | 不用 | 不用，但要知道事件時間 |
| 擋重複 | `event_id` 去重 | `pending → done` + CAS | 觸發前重讀 DB |
| 適用 | 事件在別人系統發生 | 對方沒 webhook、量小、可晚到 | 有 deadline 的事件 |

- 時間觸發先用 pg_cron 掃表：`CREATE INDEX ... ON events (fire_at) WHERE status = 'pending'` 加每分鐘一次的 `cron.schedule`；改狀態與發通知在同一個 statement；要更準才用 Executor 睡到 `min(fire_at)`（[[event-driven-timer]]）{討論結論}
- 檔案到達觸發：GCS 通知 + Pub/Sub，consumer 記 `(bucket, name, generation)` 擋重複，再加一支定時對帳 cron 補漏（未查證）；一批多檔時全部寫完才放 `_SUCCESS` marker（[[completion-marker]]）{我的判斷}{討論結論}
- 查證過的事實：`NOTIFY` 在 commit 後才送出、同 transaction 相同 channel 與 payload 只送一次、payload 預設要小於 8000 bytes；pg_cron 1.5 起支援 `'N seconds'`；Cloud Tasks 最多排 30 天後、刪除後同名任務在去重期（最長 24 小時）內會被拒，且建立後不能更新 {官方文件}{第三方}
- 經過 PgBouncer transaction pooling 時 `LISTEN` 可能收不到通知，listener 要用專屬連線（未查證）{我的判斷}
- 三者可並用：`payment_failed` 以 webhook 進來 → 把 +1、+3、+7 天的重試排進排程表 → Executor 到點執行；Scanner 發現客戶改了卡就把重試改成立刻 {討論結論}

## 在設計中怎麼用
- 單純定時用託管 cron（K8s CronJob、pg_cron、Cloud Scheduler）就夠，有 deadline 的事件才自建 Executor {討論結論}
- Earnings event calendar 現行是 crawler 與 dispatcher 兩個 cronjob，用 `watchlist.json` 與 `task_status.json` 溝通；狀態檔變大或要查歷史時換成 Postgres 表（[[earnings-gcp-onprem-handover]]）{討論結論}

## 未解與衝突
- Earnings 側待決：dispatcher 的 cron 頻率、`watchlist.json` 整檔覆寫還是依公司更新、pending 紀錄由誰建、FactSet 0am 與財報時間的時區、是否改用 Postgres 表 {討論結論}

## 相關
- [[event-driven-timer]]：計時那一種的細節
- [[transactional-outbox]]：推那一種的上游
- [[idempotent-consumer]]：三種都要去重
- [[completion-marker]]：檔案到達的信號
- [[earnings-gcp-onprem-handover]]：event calendar 的實例
- [[pubsub-delivery]]：GCS 通知經 Pub/Sub 的送達語意

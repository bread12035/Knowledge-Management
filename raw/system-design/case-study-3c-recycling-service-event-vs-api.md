---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-event-vs-api.md
title: Case study：3C recycling service（GG）— Event vs API
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— Event vs API

> 學習筆記。主題：模組之間交接一張單時，用 API 呼叫，還是發出 event。
> 來源：2026-12-03 系統設計討論。接續「workflow to module & state」與「sequential vs worker pool」兩篇。
> 修正紀錄：`processed_events` 的主鍵改成 `(consumer, event_id)`。見「database schema design」。

## 1. Why：為什麼要選

主線有 6 個交接點。每個交接點，都是一個模組把單交給下一個模組。

溝通方式選錯，會有兩種後果：

- 下游一掛，上游跟著卡住。
- 上游要知道所有下游的存在。改一個，就要改全部。

## 2. What：兩種溝通方式

| 名詞 | 白話 |
|---|---|
| API call（同步呼叫） | A 呼叫 B，等 B 回答，再繼續。像打電話 |
| Event（事件） | A 只宣布「某件事發生了」，不指定誰收。有興趣的模組自己接收，自己處理。像在公布欄貼公告 |

類比的不同之處：

- 打電話：對方沒接，你當場就知道。
- 公告：貼出去，不保證有人看到。所以事件需要投遞保證。

## 3. 兩者的差異

| 項目 | API call | Event |
|---|---|---|
| 呼叫的人要不要等 | 要等 | 不等，發出後就繼續 |
| 呼叫的人要不要知道對方 | 要知道對方是誰、在哪裡 | 不需要，只管發出事件 |
| 對方暫時掛了 | 呼叫失敗，呼叫的人當場知道，要處理 | 事件留在 queue，對方恢復後再處理 |
| 結果怎麼拿 | 立刻在回覆裡拿到 | 之後另外通知，或查詢狀態 |
| 多個模組想知道同一件事 | 呼叫的人要逐一呼叫 | 發一次，多個模組各自接收 |
| 主要風險 | 下游一掛，上游跟著卡 | 事件可能丟失或重複，要有投遞保證 |

## 4. 判斷用三個問題

| 問題 | 答「是」 |
|---|---|
| 呼叫的人要「馬上拿到答案」才能繼續嗎？ | 偏向 API |
| 對方暫時掛了，可以晚點再處理嗎？ | 偏向 event |
| 同一件事，有多個模組想知道嗎？ | 偏向 event |

## 5. 小例子：第 1 個交接點（`DRAFT` → `QUOTED`）

輸入：客戶填寫 iPhone 13、256GB、狀況良好（單 #1001）。

**做法一：API**

- Step 1：Customer 呼叫 Valuation 的估價 API。
- Step 2：Valuation 計算，約 1 秒後回覆 NT$8,000。
- Step 3：Customer 立刻顯示給客戶。狀態變 `QUOTED`。

如果 Valuation 當機，客戶會看到錯誤，要重試。

**做法二：Event**

- Step 1：Customer 發出事件「客戶送出了單 #1001」。
- Step 2：Valuation 收到，稍後算出估價，寫入 `QUOTED`。
- Step 3：客戶看到「估價中」，完成後再通知他。

如果 Valuation 當機，事件還在，恢復後會繼續處理。客戶只是等比較久。

兩種做法都可行。差別在產品要求：客戶要「按下送出，馬上看到估價」，還是「送出後，之後通知他」。GG 選了前者，所以用 API。

## 6. GG 的決定

| 交接點 | 方式 | 理由 |
|---|---|---|
| 1. Customer → Valuation（`DRAFT` → `QUOTED`） | API | 估價是純計算，馬上有結果，一來一回。客戶要馬上看到估價。估價沒有副作用，逾時可以安全重試 |
| 2. 會計出價（`OFFERED`） | Event（草稿） | 會計審核是人工步驟，可能要等數小時，沒有人能同步等待 |
| 3. 客戶按「接受」（寫入 `ACCEPTED`） | API | UI 對 Customer 的一次呼叫，一次 CAS 完成。客戶要馬上看到「已接受」。「通知別人」屬於交接點 4 |
| 4. `ACCEPTED` 之後 | Event | 不需要馬上得到答案，對方掛了可以晚點處理，多個模組想知道（Inspection、通知客戶） |
| 5. Inspection → Payment（`INSPECTED` → `PAYING`） | Event | 付款是動作，不需要馬上得到結果。Payment 暫時掛了，事件要保留下來，晚點再處理 |
| 6. `PAID` 之後 | Event | 轉售與回收很慢，不需要馬上得到答案，多個模組想知道（Disposition、通知客戶） |

注意：會計出價（交接點 2）和付款（交接點 5）是兩個不同的交接點。前者的理由是「人工審核要等」，後者的理由是「付款是動作，可以晚點處理」。

## 7. Event 的兩種做法

| 做法 | 意思 | 要不要 outbox | 前提 |
|---|---|---|---|
| 狀態即事件 | 接收端自己去 DB 找特定狀態的單。例如 Payment 找 `INSPECTED` | 不需要 | 所有模組共用同一個 Postgres。若之後模組拆成獨立服務與獨立 DB，這個做法要改 |
| 訊息事件 | 發訊息到 queue | 需要 outbox 加 idempotent consumer | 要有持久佇列 |

**決定：**

- 模組之間的自動交接，用「狀態即事件」。
- 通知客戶，用「訊息事件」（outbox）。

**小例子：交接點 4，單 #1001**

- Step 1：客戶按「接受」。Customer 在一個 transaction 裡做兩件事：
  - CAS：`OFFERED` → `ACCEPTED`，影響 1 列。
  - 寫入 outbox：`OfferAccepted`，`evt-90`。
  - 客戶立刻看到「已接受」。
- Step 2：Inspection 查詢 `ACCEPTED` 的單，看到 #1001，加入待收貨清單。
- Step 3：Relay 把 `evt-90` 發到 queue。
- Step 4：Notification（通知，負責寄信給客戶）收到事件，寄出寄送說明。它用 `processed_events` 去重。

如果 Relay 當機，只有那封信晚一點寄出。客戶的接受確認和倉庫的待收貨清單都不受影響。

寄信重複的代價很低，所以可以接受。付款重複的代價很高，所以付款要用 idempotency key。

## 8. 「事件不會丟」的三個前提

用訊息事件時，「事件不會丟」不是自動成立。

| 前提 | 白話 | 狀態 |
|---|---|---|
| 佇列要持久 | 重啟後，事件還在 | 待討論（主要是選型） |
| 寫入狀態和發出事件，要是同一個動作 | 否則可能狀態改了，事件沒發出去 | 已討論，見「transactional outbox」那篇 |
| 事件可能重複送達，接收端要能處理重複 | 見下一節 | 已討論 |

### Idempotent consumer（摘要）

Idempotent consumer（冪等接收者）：接收端記下已處理過的 `(consumer, event_id)`。同一個接收者，同一個 `event_id` 再來，就跳過。

主鍵是 `(consumer, event_id)`，不是只有 `event_id`。同一個事件如果有兩個接收者，只用 `event_id` 的話，其中一個處理完，另一個就會誤以為已處理。

- Step 1：事件到達，例如 `evt-77`，單 #1001。
- Step 2：開始 transaction。
- Step 3：`INSERT INTO processed_events(consumer, event_id)`。主鍵衝突，代表這個接收者已處理過，直接 ack 並結束。
- Step 4：在同一個 transaction 裡，做處理動作（例如建立處置任務）。
- Step 5：commit，然後 ack。

| 次數 | 動作 | 結果 |
|---|---|---|
| 第 1 次 | `processed_events` 寫入成功，建立任務 | 1 筆任務 |
| 第 2 次 | `processed_events` 主鍵衝突 | 跳過，ack。仍然是 1 筆任務 |

- commit 之前當機：兩筆都沒寫入。事件重送時，會正常處理。
- commit 之後、ack 之前當機：事件重送，主鍵衝突，跳過並 ack。
- `event_id` 來自生產端，在寫入 outbox 時產生一次。Relay 重送時，用的是同一個 id。
- 這個做法只適用於「副作用在同一個 DB」的情況。外部副作用（扣款、寄信）不能放進同一個 transaction。付款要靠付款系統的 idempotency key，這在模組設計時討論。

## 9. 待討論

- 持久佇列怎麼選。
- Notification 要不要獨立成一個模組：模組設計時討論。
- 付款系統的 idempotency key：模組設計時討論。
- 交接點 2（會計出價）的細節：人工審核的動作，用 API 還是別的方式輸入。
- 讓轉換表決定「這個轉換要發哪個事件」（`emits_event`）：見 database schema design 待討論。

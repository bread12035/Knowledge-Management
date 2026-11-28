---
source_project: system design & code style
source_file: claude/pubsub-vs-nats-jetstream-comparison.md
title: Pub/Sub vs NATS JetStream：topic、subscription、filter、listener、ack/nack
first_exported: 2026-11-29
updated: 2026-11-29
---
# Pub/Sub vs NATS JetStream：topic、subscription、filter、listener、ack/nack

> 學習筆記。主題：Google Cloud Pub/Sub 的五個角色怎麼配合，ack / nack 怎麼運作，以及和 NATS（Core NATS、JetStream）的差別。
> 來源：與 Claude 的問答整理。包含兩個常見誤解的更正（SA 與 topic、queue 在哪裡）。

## 1. 一句話版本

- Pub/Sub 是「發訊息的人不用認識收訊息的人」的訊息系統。
- Publisher 只管把訊息丟進 topic。誰要讀、讀幾次，由 subscription 決定。
- 同一個 subscription 底下的多個 listener 是「分工」。不同 subscription 是「各收一份」。

## 2. 五個角色

| 名詞 | 白話 |
|---|---|
| Publisher | 發訊息的程式。只認識 topic。 |
| Topic | 訊息的入口（像信箱投遞口）。只負責把訊息分給各 subscription。它不記誰讀了什麼。 |
| Subscription | 掛在 topic 底下的「訂閱帳戶」。每個 subscription 各拿一份完整訊息，並自己保存 backlog 和 ack 狀態。 |
| Filter | 設在 subscription 上的規則。只比對 attributes，不看訊息內容。建立後不能修改。 |
| Listener | 讀訊息的程式（官方叫 subscriber client）。同一個 subscription 的多個 listener 分工：一則訊息只給其中一個。 |

類比：topic 像電台頻道，subscription 像每個聽眾自己的錄音機。
不同點：錄音機記的是「哪些訊息還沒 ack」。ack 之後，這則訊息才從他的錄音機消失。

```mermaid
flowchart LR
    P["Publisher<br/>type=order"] --> T["Topic"]
    T --> SA["Subscription A<br/>filter: type=order"]
    T --> SB["Subscription B<br/>no filter"]
    SA --> L1["Listener 1"]
    SA --> L2["Listener 2"]
    SB --> L3["Listener 3"]
```

小例子：

- Step 1：Publisher 發一則訊息，attributes 是 `type=order`。
- Step 2：Topic 把訊息複製給每個 subscription。
- Step 3：A 的 filter 符合，收下。B 沒有 filter，也收下。
- Step 4：Listener 1 和 Listener 2 共用 A，只有一個會拿到。Listener 3 拿到 B 的那一份。
- 如果改發 `type=refund`：A 不收，B 照收。

## 3. 兩個常見誤解

### 3.1 SA（Service Account）不擁有 topic

- SA 只是「身分」。Topic 屬於 project（專案）。
- 用 IAM（權限設定）決定 SA 能做什麼，例如「可以發訊息到 topic X」或「可以讀 subscription Y」。

### 3.2 Queue 在 subscription 裡，不在 topic 裡

- Pub/Sub 沒有獨立的 queue 物件。你說的 queue，其實是 subscription 的 backlog。
- 每個 subscription 有自己的 queue 和進度，互不影響。

例子：topic `orders` 有 subscription `billing` 和 `email`。發出 m1、m2、m3。

- `billing` 的 listener 正常，ack 了 m1、m2。queue 剩 `[m3]`。
- `email` 的 listener 當機。queue 是 `[m1, m2, m3]`。
- `email` 當機，不會拖慢 `billing`。

Subscription 負責五件事：保存自己那份訊息、記 ack 狀態、套用 filter、管 ack deadline / retry / dead letter、把訊息分給 listener。

## 4. ack / nack 流程

```mermaid
flowchart TD
    S["Subscription<br/>訊息在 backlog"] --> D["Listener 收到訊息<br/>ack deadline 計時開始"]
    D --> H["Listener 處理"]
    H -->|ack| A["訊息刪除"]
    H -->|nack| R["Redeliver<br/>attempt +1"]
    H -->|沒回應| W["等到 ack deadline"]
    W --> R
    R -->|"超過 max delivery attempts"| DLT["Dead letter topic"]
    R -->|"未超過"| D
```

- `ack`（acknowledge）：Listener 說「處理完了」。Pub/Sub 刪掉這則訊息。
- `nack`（negative acknowledge）：Listener 說「處理失敗」。Pub/Sub 馬上重送。
- 沒回應：等到 ack deadline 才重送。預設 10 秒，最長 600 秒。
- Retry policy：可以讓重送改成「等一下再送」（exponential backoff）。
- Dead letter topic：失敗超過 max delivery attempts（5 到 100），訊息轉到另一個 topic，不再卡住主流程。
- 因為會重送，Pub/Sub 是 at-least-once（至少送達一次）。Listener 的處理要能重複執行而不出錯（idempotent）。

## 5. 一則訊息會只給一個 listener 嗎？

同一個 subscription 底下：會。

- Step 1：m1 進到 Subscription A。
- Step 2：Pub/Sub 從 Listener 1、Listener 2 中選一個，例如 Listener 2。你不能指定。
- Step 3：Listener 2 ack，m1 結束。Listener 1 看不到 m1。
- 例外：Listener 2 nack 或逾時，m1 重送時可能換成 Listener 1。
- 要兩個 listener 都收到：建兩個 subscription。

JetStream 的對應：subscription 對應 `consumer`。

| 想要的效果 | Pub/Sub | JetStream |
|---|---|---|
| 多個 listener 分工 | 同一個 subscription 放多個 listener | 同一個 consumer 放多個 client |
| 每個 listener 都收到完整一份 | 建多個 subscription | 建多個 consumer |

- push consumer 沒設 queue group 時，同一個 consumer 只能綁定一個 client。要分工就要加 queue group。

## 6. push 與 pull subscription

- `pull subscription`：listener 主動跟 Pub/Sub 要訊息。
- `push subscription`：Pub/Sub 主動把訊息送到 listener。

| 項目 | pull | push |
|---|---|---|
| 誰先動手 | listener 去拿 | Pub/Sub 去送 |
| 處理速度誰控制 | listener 自己控制，忙就少拿 | Pub/Sub 看你的回應成功率和速度，自動調整 |
| 怎麼 ack | 呼叫 ack API | 回 HTTP 成功狀態碼（如 200） |
| 怎麼 nack | 呼叫 nack API | 回其他狀態碼，或不回 |
| listener 要什麼 | 能連到 Pub/Sub 即可 | 要有 Pub/Sub 連得到的 HTTPS 網址 |

- 有常駐 worker，用 pull。服務本身是 HTTP endpoint（如 Cloud Run），用 push。
- 類比：pull 像自己去郵局領信。push 像郵差送信到家。
- 不同點：Pub/Sub 這個郵差會看你家回應慢或常失敗，自動少送一點。
- NATS 對應：JetStream pull consumer 是 client 自己 `Fetch`。push consumer 是 server 把訊息送到指定的 subject。

## 7. 和 NATS 比較

NATS 分兩層：Core NATS 只管即時轉送。JetStream 才有保存和 ack。

| 項目 | Google Pub/Sub | NATS JetStream | Core NATS |
|---|---|---|---|
| 形態 | GCP 託管服務，免維運 | 自己架 server（NATS 內建功能） | 同一個 server，不開 JetStream |
| 路由名稱 | `topic`，名稱固定 | `subject`，階層式（`orders.us.new`），可用 `*` `>` 萬用字元 | 同 JetStream |
| 訂閱單位 | `subscription`：獨立資源，自己存 backlog | `consumer`：掛在 `stream` 上，記錄讀到哪裡 | subscriber：連線時才有 |
| 訊息保存 | subscription 保存到 ack 為止，預設最多 7 天（可調到 31 天） | `stream` 依設定保存（大小、時間、筆數等） | 不保存，沒在線就收不到 |
| Filter | 在 subscription 設，比對 attributes，建立後不能改 | subject 本身就是 filter；consumer 可再設 filter subject | 只靠 subject 萬用字元 |
| 多 Listener | 同 subscription 自動分工 | 同一個 pull consumer 的多個 client 分工 | 用 queue group 分工 |
| ack 種類 | `ack`、`nack`、超過 deadline | `Ack`、`Nak`（可延遲）、`InProgress`（延長時間）、`Term`（不再重送）、`AckWait` 逾時 | 沒有 ack |
| 重送上限 | `max delivery attempts` + 內建 dead letter topic | `MaxDeliver`；超過後只發通知事件，要自己接去存 | 沒有 |
| 送達保證 | at-least-once（可選 exactly-once） | at-least-once；發送端可用訊息 ID 去重 | at-most-once（可能掉訊息） |
| 延遲與維運 | 託管、自動擴充，延遲較高 | 延遲很低，容量與叢集自己管 | 延遲最低 |

一句話整理：Pub/Sub 是「功能完整的託管服務」。NATS 是「輕量快速，要用 JetStream 才補上保存和 ack」。

## 8. 下一步

學 retry policy 和 dead letter topic 怎麼設定：nack 之後要等多久再重送，以及失敗幾次後放棄。

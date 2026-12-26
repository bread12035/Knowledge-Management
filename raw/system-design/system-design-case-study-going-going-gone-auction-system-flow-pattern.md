---
source_project: system design & code style
source_file: claude/system design case study - going-going-gone-auction-system-flow-pattern.md
title: System design case study - Going, Going, Gone 直播拍賣系統：流程圖與設計
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: system design case study - going-going-gone-auction-system-flow-pattern
aliases: [Going Going Gone, 直播拍賣系統, 拍賣系統流程圖, auction system flow, system design case study going going gone]
date: 2026-12-21
sources: [Going, Going, Gone 拍賣系統設計練習, 2026-12-21]
related: [[[outbox-separate-table-vs-business-table-flag-comparison]], [[order-payment-deadline-hold-ttl-reaper-pattern]], [[saga-vs-transaction-compensation-comparison]], [[lost-update-lock-vs-version-check-single-pod-pattern]]]
---

# System design case study - Going, Going, Gone 直播拍賣系統：流程圖與設計

## 1. 背景

題目：出價者看直播並即時出價。拍賣官開啟、關閉、流標。成交後付款、出貨。

圖在 Whiteboard「Going, Going, Gone 拍賣系統流程圖」。最上方是一張系統總圖，下面是四張格狀圖：① 出價與通知，② 成交到出貨，③ 出貨失敗退款，④ 逾期未付款。

注意：這是練習題。圖中的命名與細節是依討論整理的推斷，不是任何團隊的實際規格。

已知的公司元件：`[決定]` 佇列用 NATS（需 JetStream），資料庫用 Postgres。

## 2. 流程圖（文字版，虛線 = 查詢）

### 系統總圖（Component overview）

從兩個入口（出價者、拍賣官）出發，走到每一個資料表。不畫失敗、退款、逾期的情境。

```
出價者 --出價--> 後端服務 --發佈--> NATS JetStream --領取--> Bid worker
拍賣官 --開關拍賣--> 後端服務
Bid worker --寫出價--> auctions, bids, products
Bid worker --成交單--> orders
Bid worker --寫事件--> outbox
Relay - - 掃待發 - -> outbox
Relay --發事件--> 付款服務 --已付款--> 出貨系統
付款服務 --請款--> 第三方支付
Report worker - - 讀最新 - -> auctions, bids, products
Report worker --推送--> 直播間
```

總圖上的附註：

- 後端服務：登入與靜態規則。無效出價在這裡丟棄，不進 DB。
- `[建議]` 拍賣官的命令走同一條路（推斷，使用者未明說）。
- 同一個 transaction：寫出價與最高價。成交時再加成交單與待發事件。成功後才 ack。
- 每個服務各有 outbox 與 relay。退款與逾期取消見圖 ③ ④。
- 付款成功的回呼，才會通知出貨系統。

### 各情境

```
① 出價與通知
出價者 --送出出價--> Bidder 後端服務 --發佈--> NATS JetStream --領取--> Bid worker --寫入--> 拍賣庫
Report worker - - 讀最新 - -> 拍賣庫
Report worker --推送--> 直播間

② 成交到出貨
拍賣官 --成交關閉--> 拍賣庫(SOLD + order + outbox) --發事件--> 付款服務 --請款--> 第三方支付
第三方支付 --回呼--> 付款庫(PAID + outbox) --發事件--> 出貨系統

③ 出貨失敗退款
出貨系統 --發事件--> Order 服務(REFUNDING) --發事件--> 付款服務 --退款--> 第三方支付
第三方支付 --結果--> 付款庫(REFUNDED) --發事件--> Order 服務(REFUNDED，商品 AVAILABLE)

④ 逾期未付款
Reaper --更新--> 拍賣庫(EXPIRED，商品 AVAILABLE) --發事件--> 付款服務 --更新--> 付款庫(p1 CANCELLED)
```

## 3. 格狀表

| 圖 | Step | Lane（環境，負責人） | 盒子 | 出箭頭的動作 |
|---|---|---|---|---|
| ① | 1 | 使用者端，出價者 | 出價者 | 送出出價 |
| ① | 2 | 拍賣系統，拍賣服務 | Bidder 後端服務 | 發佈 |
| ① | 3 | 公司內部，平台 | NATS JetStream | 領取 |
| ① | 4 | 拍賣系統 / 公司內部 | Bid worker / 拍賣庫 | 寫入 |
| ① | 5 | 拍賣系統 / 使用者端 | Report worker / 直播間 | 推送 |
| ② | 1 | 外部，拍賣官 | 拍賣官 | 成交關閉 |
| ② | 2 | 拍賣系統 | 拍賣庫 | 發事件 |
| ② | 3 | 付款 | 付款服務 | 請款 |
| ② | 4 | 外部 | 第三方支付 | 回呼 |
| ② | 5 | 付款 / 出貨 | 付款庫 / 出貨系統 | 發事件 |
| ③ | 1–5 | 出貨、拍賣、付款、外部 | 出貨系統 → Order 服務 → 付款服務 → 第三方支付 → 付款庫、Order 服務 | 發事件、退款、結果 |
| ④ | 1–4 | 拍賣、付款 | Reaper → 拍賣庫 → 付款服務 → 付款庫 | 更新、發事件 |

## 4. 步驟與小例子

例子：小華在 session s1 對商品 p9 出價 120。

- Step 1：小華的 client 產生 `bid_id=b7`，送出出價。
- Step 2：後端服務檢查登入、金額格式、高於起拍價、屬於 s1。無效就丟掉，不進 DB。
- Step 3：有效出價發佈到 NATS JetStream。
- Step 4：Bid worker 領到 event，一個 transaction 做兩件事：`INSERT bids ... ON CONFLICT (bid_id) DO NOTHING`，再用條件 UPDATE 更新最高價。commit 後才 ack。
- Step 5：Report worker 讀拍賣庫最新狀態。`version` 比 `last_sent_version` 大才推送。
- 輸出：直播間顯示最高價 120，version 加 1。

成交：拍賣官關閉 → 條件 UPDATE `status='SOLD' WHERE highest_bid_id=b7 AND status='OPEN'`，同一個 transaction 寫入 order（PENDING_PAYMENT, pay_by）與 outbox。

## 5. 元件說明

**Bidder 後端服務**（Bidder backend service）：擋掉明顯無效的出價。
- 類比：機場安檢。證件不對的人不能進登機區。
- 不同處：它的視角可能過期。「是否高於最高價」仍要由 DB 判斷。

**NATS JetStream**：有持久化與 ack 的佇列。
- 類比：郵局的掛號信。收到才簽收。
- 不同處：核心 NATS 不持久化，不能用。

**Bid worker**：多個，不綁定 session。去重加條件更新。
- 類比：同一排櫃台的行員。誰有空誰辦。
- 不同處：同一個拍賣的最高價在同一列。DB 的列讓寫入排隊，所以不會搶輸。

**Report worker**：讀最新狀態並推送。
- 類比：記分板人員。只看最新比分，不看每個過程。
- 不同處：LISTEN/NOTIFY 只是提示。漏了靠定期掃描補。

**Outbox + relay**：同一個 transaction 寫狀態與待發事件，relay 之後送出。
- 類比：先把信放進寄件匣，再由郵差收走。
- 不同處：郵差可能收兩次。收的人要用 `event_id` 去重。

**Reaper**：掃逾期的 order，條件更新為 EXPIRED。
- 類比：停車場的計時員。時間到就收回車位。
- 不同處：付款和收回用同一種條件更新，誰先到 DB 就聽誰的。

## 6. 設計理由

| 元件或手法 | 為什麼在這裡 |
|---|---|
| 條件 UPDATE（CAS） | 出價與關閉都改同一列。不用鎖，也不會 lost update |
| `bid_id` 去重 | NATS 會重送。同一個 `bid_id` 只算一次 |
| commit 後才 ack | 當機只會重送，不會丟失 |
| `version` + Report worker | commit 之後的通知可能亂序。client 只收較大的 version |
| 靜態 / 動態規則分層 | 後端早擋掉垃圾。DB 保證最終正確 |
| 商品狀態 AVAILABLE → IN_AUCTION → SOLD | 同一商品不會同時在兩個 session |
| Outbox | 改狀態與發事件之間不會漏 |
| 出貨在 PAID 之後才知道 order | 沒收款就不會出貨 |
| 重試用盡才退款（Saga） | 退款是新的業務動作，不是撤銷 |
| Reaper | 不付款的得標者不能一直占住商品 |

細節見 [[outbox-separate-table-vs-business-table-flag-comparison]]、[[order-payment-deadline-hold-ttl-reaper-pattern]]、[[saga-vs-transaction-compensation-comparison]]。

## 7. 待確認

- `[待決]` Outbox 用 A（獨立表）還是 B（order 表加欄位）。圖上統稱 outbox。
- `[待決]` `pay_by` 要多久。期限過後、Reaper 還沒跑前到的付款要接受還是拒絕。
- `[待決]` 逾期後流標，還是給第二高價；不付款者的處罰。
- `[未查證]` 第三方支付是否支援退款與 idempotency key，付款連結能否失效。
- `[建議]` 拍賣官的開啟、成交、流標命令走與出價相同的 NATS 路徑（推斷，使用者未明說）。
- 公司內部尚未回答：直播間用哪個服務（WebSocket 或 SSE）；Postgres 有沒有 read replica、延遲多少。
- 尚未設計：身分與權限細節、出價者活動追蹤（audit）、影像延遲公平性、監控與告警、read replica（流量大再加）。

## 8. 下一步

下一個概念：Auction lifecycle（拍賣生命週期）與狀態機，包含加價幅度、底價、同價、soft close 的規則。

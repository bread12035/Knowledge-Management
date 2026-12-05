---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-authn-authz.md
title: Case study：3C recycling service（GG）— AuthN 與 AuthZ：權限要跟狀態一起看
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— AuthN 與 AuthZ：權限要跟狀態一起看

> 學習筆記。主題：誰能對哪張單做哪個狀態轉換。
> 來源：2026-12-03 系統設計討論。沿用既有決定：每一層都做 AuthN 與 AuthZ，見 `authn-authz-every-layer-verifies-decision`。這份只定義 GG 要檢查什麼。

## 1. 核心觀念：權限要跟狀態一起看

權限不是「角色 → 功能」的清單。權限是「角色 + 範圍 + 目前狀態 → 狀態轉換」。

同一個人，同一個動作，在不同狀態下，結果不同：

| 呼叫 | 單目前的狀態 | 結果 |
|---|---|---|
| 客戶 Wang 呼叫 `accept(#1001)` | `OFFERED` | 通過 |
| 客戶 Wang 呼叫 `accept(#1001)` | `DRAFT` | 拒絕。狀態不對，還沒出價 |
| 客戶 Wang 呼叫 `accept(#1001)` | `PAID` | 拒絕。已經過了這一步 |

所以一次授權檢查有三件事：

1. **角色：** 這個角色能不能寫這個狀態？
2. **範圍：** 這張單是不是你的單？
3. **目前狀態：** 單現在的狀態，是不是這個轉換允許的來源狀態？

第 3 件事就是 CAS 的 `WHERE status = <舊狀態>`。**狀態機的轉換表和權限表，是同一張表的兩個面向。** 看權限時，要看轉換表，不要看功能選單。

## 2. Why

狀態所有權只管「哪個模組能寫哪個狀態」。但真實的請求來自人，不只來自模組：

- 客戶 Lee 不應該能接受客戶 Wang 的出價。
- 倉庫人員不應該能把單改成 `PAID`。
- 會計不應該能把單標成 `INSPECTED`。

只擋模組是不夠的。每個人也要有明確的權限。

## 3. What：權限綁在狀態轉換上

我們已經有一張轉換表：哪個狀態可以到哪個狀態。現在每個轉換再加兩欄：誰能做（角色），和能做哪些單（範圍）。

類比：公司門禁卡。卡上寫了你能進哪些門，加上你只能進自己的樓層。
不同之處：門禁卡只在門口刷一次。我們每次轉換都檢查，而且每一層都檢查。

**權限表（草稿）**

| 轉換（寫入的狀態） | 誰能做 | 範圍條件 |
|---|---|---|
| 建立 `DRAFT`、`ACCEPTED` | 客戶 | 只能是自己的單 |
| `QUOTED` | Valuation 模組（系統） | 任何單 |
| `OFFERED` | 會計 | 任何待出價的單 |
| `RECEIVED`、`INSPECTED` | 倉庫人員 | 任何單 |
| `PAYING`、`PAID`、`PAY_FAILED` | Payment worker（系統） | 任何單 |
| `RESOLD`、`RECYCLED` | Disposition worker（系統） | 任何單 |
| 讀取訂單 | 客戶：自己的單。會計、倉庫人員：全部 | 見左欄 |
| 讀取 `order_audit` | 稽查人員（唯讀） | 全部 |

## 4. How：一次轉換的檢查流程

以客戶呼叫 `accept(#1001)` 為例：

- Step 1（AuthN）：驗 token：簽章、`iss`、`aud`、`exp`。
- Step 2（角色檢查，粗）：`ACCEPTED` 只有「客戶」角色能寫。
- Step 3（範圍檢查，細）：#1001 的 `customer_id` 要等於 token 裡的使用者。
- Step 4（狀態檢查 + 寫入）：CAS：`OFFERED` → `ACCEPTED`，加 audit log，同一個 transaction。audit 的 `actor` 寫 token 驗過的身份，不寫請求裡自己填的名字。
- 最後一層：DB 的 RLS 再擋一次。即使前面漏寫檢查，也看不到別人的單。

**小例子：單 #1001 屬於客戶 Wang（C1），狀態 `OFFERED`**

| 呼叫者 | 動作 | 結果 |
|---|---|---|
| Wang（C1） | `accept(#1001)` | 通過。狀態變 `ACCEPTED`，audit 記 `actor=customer:C1` |
| Lee（C2） | `accept(#1001)` | Step 2 通過（客戶角色），Step 3 失敗（單屬於 C1）。回 403 |
| 倉庫人員 | 把 #1001 改成 `PAID` | Step 2 失敗。只有 Payment worker 能寫 `PAID`。回 403 |
| 會計 | 把 #1001 改成 `INSPECTED` | Step 2 失敗。回 403 |

## 5. 與既有決定的關係

| 層 | 檢查什麼 |
|---|---|
| Gateway 或 API 入口 | 驗 token（AuthN）。角色是否有這個轉換的 scope（粗） |
| 模組（業務邏輯） | 範圍條件（這張單是不是你的）。目前狀態是否允許這個轉換（CAS） |
| DB | RLS 逐列過濾。用獨立的服務帳號連線 |

沒有任何一層直接相信上一層。

## 6. 服務身份：自動化 worker 用誰的身份

Payment worker 領單時，沒有使用者在線。付款可能發生在客戶按下「接受」的幾小時之後。

- **借用使用者的 token：** 不行。token 早就過期。客戶的權限只有「接受出價」，沒有「付款」。也違反「不原封不動轉發使用者的 token」的原則。
- **用 worker 自己的身份：** 這是正確的做法。

**Service account**（服務帳號）是給程式用的身份。它有自己的憑證和角色，不代表任何人。

類比：自動販賣機補貨員的工作證。補貨員用自己的證，不用顧客的卡。
不同之處：補貨員是人，會自己判斷。Service account 只能做權限表裡寫的事，所以權限要給最小（least privilege）。

服務用自己的 `client_id` 和 `client_secret` 向 Keycloak 登入，這叫 client credentials flow。不需要使用者參與。

**服務身份表（草稿）**

| 服務身份 | 能寫什麼 | 不能做什麼 |
|---|---|---|
| `valuation-service` | `QUOTED` | 其他狀態 |
| `payment-worker` | `INSPECTED` → `PAYING`，`PAYING` → `PAID`、`PAY_FAILED` | 其他狀態 |
| `payment-reaper` | `PAYING` → `INSPECTED`，`PAYING` → `PAY_FAILED` | 不能寫 `PAID` |
| `disposition-worker` | `RESOLD`、`RECYCLED` | 其他狀態 |
| `relay` | outbox 的 `sent` 欄位 | 不能寫 `orders` |
| `notification-service` | `processed_events`，讀訂單 | 不能寫 `orders` |

Reaper 和 worker 是兩個不同的身份。這樣 reaper 就算出錯，也不可能把單標成 `PAID`。

**小例子：Payment worker 處理 #1001**

- Step 1：worker 啟動，用自己的憑證登入，拿到 service token（`sub=payment-worker`，有效 1 小時，過期前換新）。
- Step 2：領單，CAS：`INSPECTED` → `PAYING`。權限檢查：`payment-worker` 有沒有寫 `PAYING` 的權限？有，通過。
- Step 3：用自己的憑證和 `payment_key` 呼叫付款系統。
- Step 4：CAS：`PAYING` → `PAID`。audit 的 `actor` 寫 `service:payment-worker`。

誰批准了這筆付款？看 #1001 的 audit：`OFFERED` 的 actor 是那位會計，`ACCEPTED` 的 actor 是客戶 C1。整條責任鏈，都在同一張單的紀錄裡。

## 7. 事件不帶權限

身份怎麼隨訊息傳過去？答案是：**不傳權限。事件只帶事實，每個接收者用自己的身份行動。**

| 情況 | 結果 |
|---|---|
| `payment-worker` 嘗試寫 `ACCEPTED` | 403。它沒有這個權限 |
| 有人偽造事件，聲稱「客戶 C9 已接受 #1001」 | Notification 不信事件內容。它自己去 DB 讀 #1001 的真實狀態和客戶，再決定要不要寄信 |

規則：**事件是提示，不是真相。真相以 DB 為準。** 這和「狀態即事件」的想法一致。

## 8. 待討論

- DB 層怎麼守住轉換表與服務帳號的權限（role、RLS、只允許合法轉換）：資料表設計時討論。
- 稽查人員這個角色是否需要，以及它的範圍。
- 例外流程新增的狀態，要同步加進權限表。
- 權限的名稱與 scope 怎麼對應到每個 API：模組設計時討論。

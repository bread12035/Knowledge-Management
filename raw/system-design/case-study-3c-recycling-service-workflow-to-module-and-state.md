---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-workflow-to-module-and-state.md
title: Case study：3C recycling service（GG）— 從需求流程到模組與狀態
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— 從需求流程到模組與狀態

> 學習筆記。主題：把一個「回收電子設備」的業務流程，拆成模組，再用 state machine 把模組串起來。
> 來源：2026-12-03 系統設計討論。範圍只有軟體層面架構。
> 這是主文件。其他文件展開各個決定，總表見「system design catalog」。

## 1. 題目背景

Going Green（GG）回收手機等電子設備。

- GG 先給客戶估價。
- 會計審核後出價。
- 客戶寄出設備，GG 收貨並檢查。
- 檢查後付款。
- 設備轉售，或回收。

## 2. 初始想法：四個模組

| 模組 | 需求重點 |
|---|---|
| 使用者介面（Customer） | 記錄客戶資料、好操作、可擴展 |
| 估價（Valuation） | 獨特演算法。考慮市場熱度（熱門的比較有價值）。考慮會計的成本與利潤（公司能付多少） |
| 會計支付（Payment） | 可靠、可稽查、Transactional |
| 回收/變賣（Disposition） | 可稽查、可靠、Transactional |

## 3. Why：為什麼需要 state machine

四個模組處理同一台手機。如果沒有共同規則，沒有人知道這台手機現在到哪一步。

會出現三種錯誤：

- 會計還沒審核，付款模組就付錢。
- 同一張單被付了兩次。
- 設備還沒收到，就被拿去轉售。

## 4. What：State machine（狀態機）

State machine 是一份清單。它寫明「一張單有哪些狀態」和「哪些狀態可以跳到哪些狀態」。

類比：登機流程。報到、安檢、登機，不能跳過。
不同之處：飛機有人把關。系統要自己擋住不合法的跳轉。現在的做法：轉換規則放在 DB 的 `order_transitions` 表，由 trigger 在每次更新前檢查（見 database schema design 那篇）。

## 5. 決定：付款在收貨檢查之後

這個決定有兩個影響：

- 設備收到之前，不會付任何錢。
- 原本四個模組沒有人負責「收貨與檢查」。所以新增第五個模組：**Inspection**。

## 6. 狀態順序

主線加上價格不符的支線（支線的細節見「exception handling」那篇）：

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> QUOTED
    QUOTED --> OFFERED
    OFFERED --> ACCEPTED
    ACCEPTED --> RECEIVED
    RECEIVED --> INSPECTED
    RECEIVED --> MISMATCH
    MISMATCH --> REOFFERED
    REOFFERED --> REACCEPTED
    REOFFERED --> REJECTED
    REJECTED --> RETURNING
    RETURNING --> RETURNED
    INSPECTED --> PAYING
    REACCEPTED --> PAYING
    PAYING --> PAID
    PAYING --> PAY_FAILED
    PAID --> RESOLD
    PAID --> RECYCLED
```

| 狀態 | 意思 | 唯一寫入者 |
|---|---|---|
| `DRAFT` | 客戶填寫資料 | Customer |
| `QUOTED` | 系統估價完成 | Valuation |
| `OFFERED` | 會計審核，給出暫定價 | Valuation（含會計審核） |
| `ACCEPTED` | 客戶接受，寄出設備 | Customer |
| `RECEIVED` | 倉庫簽收 | Inspection |
| `INSPECTED` | 檢查完成，符合描述 | Inspection |
| `MISMATCH` | 檢查結果與描述不符 | Inspection |
| `REOFFERED` | 依實測狀況重新出價 | Valuation（含會計審核） |
| `REACCEPTED` | 客戶接受新價 | Customer |
| `REJECTED` | 客戶拒絕新價 | Customer |
| `RETURNING` | 設備寄回中 | Inspection |
| `RETURNED` | 設備已寄回（終態） | Inspection |
| `PAYING` | 付款進行中（中間狀態，見 sequential vs worker pool 筆記） | Payment |
| `PAID` | 付款完成 | Payment |
| `PAY_FAILED` | 重試多次仍失敗，交給人處理 | Payment |
| `RESOLD` / `RECYCLED` | 轉售或回收（終態） | Disposition |

## 7. State ownership（狀態所有權）

**Why：** 如果兩個模組都能改同一個狀態，就會互相覆蓋。出問題時，也查不出是誰改的。

**What：** 每個狀態，只有一個模組有權寫入。其他模組只能讀取，或提出請求。

類比：公司簽核章。每種章只有一個部門能蓋。
不同之處：公司靠人遵守規則。系統要靠程式與 DB 在入口擋住。

**小例子：單號 #1001，目前狀態 `OFFERED`**

| 步驟 | 輸入 | 結果 |
|---|---|---|
| Step 1 | Payment 請求把 #1001 改成 `PAID` | 拒絕。`PAID` 前一個狀態必須是 `PAYING` |
| Step 2 | 客戶接受，Customer 寫入 `ACCEPTED` | 通過 |
| Step 3 | 倉庫簽收、檢查完成，Inspection 依序寫入 `RECEIVED`、`INSPECTED` | 通過 |
| Step 4 | Payment 再請求付款 | 通過。它是擁有者，前一個狀態也正確 |

## 8. 設計決定紀錄

| 決定 | 理由 |
|---|---|
| 付款在檢查之後 | 設備收到前不付錢，降低寄丟或與描述不符的風險。代價：客戶要等，且檢查後可能改價 |
| 新增 Inspection 模組 | 原本四個模組沒有人負責收貨與檢查 |
| 會計出價（`OFFERED`）屬於 Valuation | 出價是定價決定 |
| Payment 只管「錢有沒有真的轉出去」 | 邊界清楚，付款模組要可靠、可稽查 |
| 付款系統需要支援 idempotency key | worker 當機、lease 過期後重做，不會付兩次。細節（如何支援、不支援時怎麼辦）在模組設計時討論 |
| 每個模組透過 seam 對外，介面同時是測試面 | 模組可以單獨測試，不需要真的付款，也不需要真的等時間 |
| 自動步驟（付款、處置）用 worker pool，估價用 sync，人工步驟不用 worker | 見 sequential vs worker pool 那篇 |
| 領單與完成的 CAS 都帶 `attempts`（fencing token） | 慢的 worker 在被接手後，不能把狀態寫壞。見 schema 那篇 |
| 領單時記下 `claimed_from`，Reaper 放回它 | Payment 的來源狀態有兩個（`INSPECTED`、`REACCEPTED`）。備案是新增 `PAYABLE` 狀態 |
| 模組之間的自動交接用「狀態即事件」，通知客戶用 outbox 加訊息 | 見 event vs api 那篇。前提：所有模組共用同一個 Postgres |
| `processed_events` 的主鍵是 `(consumer, event_id)` | 同一個事件有多個接收者時，不會互相誤判為已處理 |
| 每次狀態轉換寫入 audit log，由 DB trigger 寫入，與狀態更新同一個 transaction | 可稽查，而且不靠程式記得寫。記 `writer`（DB 身份）與 `actor`（真人或服務）。見 audit log 那篇 |
| 轉換規則放在 DB 的 `order_transitions` 表，由 trigger 檢查，只有 migration 能改 | 這是單一真實來源（SSOT）。DB 直接擋住不合法的轉換，個人帳號也改不了。見 schema 那篇 |
| 主資料用 Postgres，彈性欄位用 `jsonb` | 設計依賴 CAS、多筆資料同一個 transaction、唯一鍵、`SKIP LOCKED`、跨表查詢。見 DB selection 那篇 |
| 權限要跟狀態一起看：授權檢查 = 角色 + 範圍 + 目前狀態 | 同一個人、同一個動作，在不同狀態下結果不同。見 authn-authz 那篇 |
| 例外流程和狀態一起設計 | 例外是狀態機的支線，要有自己的狀態、唯一寫入者、權限與出口。見 exception handling 那篇 |
| 價格不符走支線，客戶拒絕新價後寄回設備 | 避免照原價付款，也避免手動改資料。付款金額用最新出價 |

## 9. Seam：每個模組的測試介面

**Why：** 測 Payment 時，我們不想真的扣款。測 lease 過期時，我們不想真的等 60 秒。如果模組直接綁住付款系統和系統時鐘，就沒有辦法把它們換掉。

**What：** Seam（接縫）是「不改這裡的程式，就能改變行為」的地方。它就是模組介面所在的位置。Adapter 是站在 seam 上的具體實作：正式的 adapter 連真的付款系統，測試的 adapter 是假的。

類比：電源插座。插頭不改，可以接真的電器，也可以接測試用的假負載。
不同之處：插座的規格是固定的。軟體的介面要自己定義，並寫清楚錯誤模式與順序限制。

三條規則：

- **介面就是測試面。** 只透過介面測試，不去測模組內部。想測介面「後面」的東西，通常是模組切錯了。
- **依賴從外面傳進來。** 模組不自己建立付款系統或時鐘。
- **一個 adapter 是假想的 seam，兩個才是真的。** 正式版和測試版各一個，就有兩個。沒有東西會變動，就不開 seam。

**各模組的 seam（草稿，細節在模組設計時討論）**

| 模組 | 對外介面或依賴（seam） | 正式 adapter | 測試 adapter |
|---|---|---|---|
| Customer | 呼叫估價的 `ValuationPort` | 呼叫 Valuation 的 API client | 固定回傳估價的假物件 |
| Valuation | `MarketHeatSource`（市場熱度）、`CostPolicy`（會計成本與利潤） | 真實的資料來源與規則 | 固定的熱度表與利潤規則，估價結果可預測 |
| Inspection | 寫入 `RECEIVED`、`INSPECTED` 的介面 | 倉庫簽收來源 | 測試直接呼叫介面，不需要真的倉庫 |
| Payment | `PaymentGateway`（付款系統）、`Clock`（時鐘） | 真實付款系統、系統時鐘 | `FakePaymentGateway`（可模擬成功、逾時、相同 key 重複）、`FakeClock`（可快轉時間） |
| 狀態機 | 允許的轉換表（DB 的 `order_transitions`） | 純資料 | 同一份資料可以載入記憶體，不用 DB 就能測 |
| Disposition | 待設計 | | |

**小例子：兩個測試，輸入與輸出**

測試 1：同一個 key 重複付款。

- Step 1：`FakePaymentGateway` 記錄每個 key 的扣款次數。
- Step 2：呼叫 `pay(#1001, "pay-1001-x")`。Gateway 扣款 1 次，回覆成功。
- Step 3：再呼叫一次同一個 key。Gateway 回覆「已處理」。
- 結果：扣款次數是 1。兩次的 `PaymentResult` 都是成功。

測試 2：lease 過期。

- Step 1：用 `FakeClock`。t=0 領單，lease 到 t=60，狀態 `PAYING`。
- Step 2：`clock.advance(61)`。
- Step 3：執行 reaper。
- 結果：狀態回到 `claimed_from`（例如 `INSPECTED`）。測試只花幾毫秒，不用真的等 61 秒。

**機器檢查：** 可以用 Semgrep 寫規則，禁止 domain 程式碼 import infra 模組。這樣 seam 不會被悄悄繞過。

## 10. 模組間溝通：API 還是 event

詳細內容見「event vs api」那篇。判斷用三個問題：

| 問題 | 答「是」 |
|---|---|
| 呼叫的人要「馬上拿到答案」才能繼續嗎？ | 偏向 API |
| 對方暫時掛了，可以晚點再處理嗎？ | 偏向 event |
| 同一件事，有多個模組想知道嗎？ | 偏向 event |

| 交接點 | 方式 |
|---|---|
| 1. Customer → Valuation（`DRAFT` → `QUOTED`） | API |
| 2. 會計出價（`OFFERED`） | Event（草稿） |
| 3. 客戶按「接受」（`ACCEPTED`） | API |
| 4. `ACCEPTED` 之後 | Event |
| 5. Inspection → Payment（`INSPECTED` → `PAYING`） | Event |
| 6. `PAID` 之後 | Event |

Event 有兩種做法：

- 模組之間的自動交接：狀態即事件（接收端自己去 DB 找特定狀態的單，不需要 outbox）。
- 通知客戶：訊息事件（outbox 加 idempotent consumer）。

用訊息事件時，「事件不會丟」有三個前提：

| 前提 | 狀態 |
|---|---|
| 佇列要持久（重啟後事件還在） | 待討論 |
| 寫入狀態和發出事件，要是同一個動作 | 已討論，見「transactional outbox」那篇 |
| 事件可能重複送達，接收端要能處理重複 | 已討論，見「event vs api」那篇 |

## 11. 相關文件

- system design catalog：所有設計項目的總表，記錄每個項目在哪份文件。
- sequential vs worker pool：誰來推進狀態、怎麼防撞、lease 與 reaper、fencing token。
- event vs api：模組之間怎麼溝通。
- transactional outbox：兩個系統不能同時成功或同時失敗。
- audit log：每次狀態轉換都可稽查（trigger 寫入）。
- DB selection：為什麼用 Postgres。
- authn-authz：權限要跟狀態一起看、服務身份。
- exception handling：例外流程要和狀態一起設計。
- database schema design：五張表的欄位、約束、權限，以及轉換表（SSOT）。

## 12. 待討論

- 程式碼設計：模組要不要放在同一個 pod，程式碼邊界與部署邊界怎麼切（進行中）。
- 讓轉換表決定「這個轉換要發哪個事件」（`emits_event`）。
- 例外流程的其餘部分：時間造成的例外（客戶太久沒回應、逾期沒寄出）、客戶中途取消。
- 持久佇列怎麼選。
- Notification 要不要獨立成一個模組。
- 付款系統的 idempotency key：模組設計時討論。
- 各模組的介面、adapter 與測試案例：模組設計時討論。
- 其餘見 system design catalog 的第 3、4 節。

## 13. 下一步

程式碼設計：模組與 pod 的切分。

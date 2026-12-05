---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-exception-handling.md
title: Case study：3C recycling service（GG）— Exception handling：例外流程要和狀態一起設計
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— Exception handling：例外流程要和狀態一起設計

> 學習筆記。主題：檢查後價格不符時，系統怎麼處理。
> 來源：2026-12-03 系統設計討論。接續「workflow to module & state」「authn-authz」兩篇。

## 1. 核心觀念：例外要和狀態一起設計

例外不是「出錯時再補的程式碼」。例外是狀態機的支線。

每個例外都要同時設計這幾件事：

- 新的狀態。
- 狀態之間的轉換。
- 每個新狀態的唯一寫入者。
- 權限表要加哪些列。
- 出口：回到主線，或到終態。

如果例外不放進狀態機，就只能靠人手動改資料。那樣沒有紀錄，也繞過所有保護。

## 2. Why

目前的主線只處理「一切順利」。

假設客戶說「iPhone 13，狀況良好」，會計出價 NT$7,500。倉庫檢查後發現螢幕有裂。這時沒有任何狀態能表示「價格要重談」。

結果只有兩種：照原價付款，GG 虧損。或有人手動改資料，沒有紀錄，也繞過狀態機。

## 3. What

**Exception flow**（例外流程）是狀態機裡的支線。它從主線某一點分出去，有自己的狀態。最後要嘛回到主線，要嘛到終態（terminal state，不再變化的最後狀態，例如 `PAID`、`RETURNED`）。

類比：高速公路的交流道。離開主線，之後回來，或到另一個目的地。
不同之處：支線上的每個狀態，一樣有唯一寫入者、CAS 和 audit log。不能因為是例外，就放寬規則。

規則：**每個狀態都要有出口。** 沒有狀態可以永遠等下去。

## 4. How：價格不符的支線

```mermaid
stateDiagram-v2
    RECEIVED --> INSPECTED: 符合描述
    RECEIVED --> MISMATCH: 與描述不符
    MISMATCH --> REOFFERED: 重新估價，會計審核
    REOFFERED --> REACCEPTED: 客戶接受新價
    REOFFERED --> REJECTED: 客戶拒絕新價
    REJECTED --> RETURNING
    RETURNING --> RETURNED
    INSPECTED --> PAYING
    REACCEPTED --> PAYING
    RETURNED --> [*]
```

**新增的狀態（草稿）：**

| 狀態 | 意思 | 唯一寫入者 | 下一步 |
|---|---|---|---|
| `MISMATCH` | 檢查結果與描述不符，附實測狀況 | Inspection | → `REOFFERED` |
| `REOFFERED` | 依實測狀況重新出價 | Valuation（含會計審核） | → `REACCEPTED` 或 `REJECTED` |
| `REACCEPTED` | 客戶接受新價 | Customer | → `PAYING` |
| `REJECTED` | 客戶拒絕新價 | Customer | → `RETURNING` |
| `RETURNING` | 設備寄回中 | Inspection | → `RETURNED` |
| `RETURNED` | 設備已寄回（終態） | Inspection | 無 |

**流程：**

- Step 1：Inspection 檢查，記下實測狀況。符合描述，寫 `INSPECTED`（主線）。不符，寫 `MISMATCH`。
- Step 2：Valuation 用實測狀況重新估價，會計審核，寫 `REOFFERED`。
- Step 3：客戶看到新價，選接受或拒絕。
- Step 4a：接受，進入 `REACCEPTED`，Payment 付款。
- Step 4b：拒絕，進入 `REJECTED`，設備寄回，最後是 `RETURNED`。

Payment 的付款轉換，來源狀態有兩個：`INSPECTED` 或 `REACCEPTED`。付款金額用最新的出價。舊出價留在 audit log。

## 5. 小例子：單 #1001，原出價 NT$7,500

| 步驟 | 動作 | 狀態 | audit 記錄 |
|---|---|---|---|
| 1 | 倉庫檢查，螢幕有裂 | `MISMATCH` | actor=倉庫人員，detail=螢幕裂痕 |
| 2 | Valuation 重新估價 NT$5,000，會計審核 | `REOFFERED` | actor=會計，detail=7500→5000 |
| 3a | 客戶 Wang 按「接受」 | `REACCEPTED` | actor=customer:C1 |
| 4a | Payment 付款 NT$5,000 | `PAYING` → `PAID` | actor=payment-worker |

如果 Wang 在第 3 步按「拒絕」，單會走 `REJECTED` → `RETURNING` → `RETURNED`。

原本的風險「照原價付款」，現在被狀態機擋住。`MISMATCH` 和 `REOFFERED` 這兩個狀態，Payment 的 CAS 不接受。

## 6. 權限要同步（草稿）

新的狀態要同步加進權限表。這就是「權限跟狀態一起看」。

| 轉換（寫入的狀態） | 誰能做 | 範圍條件 |
|---|---|---|
| `MISMATCH` | 倉庫人員 | 任何已簽收的單 |
| `REOFFERED` | 會計（透過 Valuation） | 任何 `MISMATCH` 的單 |
| `REACCEPTED`、`REJECTED` | 客戶 | 只能是自己的單 |
| `RETURNING`、`RETURNED` | 倉庫人員 | 任何 `REJECTED` 的單 |

這些轉換現在都寫進 DB 的 `order_transitions` 表（見 database schema design 那篇）。

## 7. 設計一個例外時的檢查問題

- 每個新狀態，有唯一寫入者嗎？
- 每個新狀態，有出口嗎？回到主線，或到終態。
- 權限表同步更新了嗎？
- 既有的轉換，來源狀態要不要改？（例如 Payment 的來源狀態變成兩個。）
- audit 的 `detail` 有記下變化嗎？（例如 7500→5000。）
- 原本的風險，被擋住了嗎？

## 8. 已確認的決定

- 檢查後價格不符，走支線：`MISMATCH` → `REOFFERED` → 客戶選擇。
- 客戶拒絕新價後，GG 把設備寄回。
- 付款金額用最新的出價。

## 9. 待討論

- **Reaper 要把單放回哪個狀態：已解決。** 領單時記下 `claimed_from`，Reaper 放回它。備案是新增共同狀態 `PAYABLE`（價格已確定，可付款）。見 database schema design 與 sequential vs worker pool 兩篇。
- 時間造成的例外：客戶太久沒回應新價，或逾期沒寄出設備。
- 客戶中途取消：哪些狀態可以取消，已付款之後不行。
- 寄回的費用與流程：這是業務決定。
- 價格不符的容忍範圍：小差異是否自動接受。
- `RETURNING`、`RETURNED` 的寫入者：Inspection，還是獨立的物流角色。
- 新狀態對資料表的影響：已在 database schema design 那篇處理。

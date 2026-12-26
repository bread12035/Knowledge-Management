---
source_project: system design & code style
source_file: claude/data-contract-layers-semantics-quality-evolution-concepts.md
title: 資料合約：Schema、Semantics、Quality、Evolution 四層
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: data-contract-layers-semantics-quality-evolution-concepts
aliases: [data contract, 資料合約, 資料交換合約, 合約四層, semantics quality evolution]
date: 2026-12-21
sources: [資料合約（data contract）學習對話, 2026-12-21]
related: [[interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a]], [[system-design-component-cheatsheet]], [[designed-to-scale-part2]], [[data-contract-enforcement-checkpoints-schema-registry-pattern]]
---

# 資料合約：Schema、Semantics、Quality、Evolution 四層

## 一句話版本

Data contract（資料合約）是 producer 與 consumer 之間寫下來、而且程式可以檢查的承諾。Pydantic 只管第一層：形狀。

## 為什麼需要它（why）

Producer（送資料的一方）改了資料。Consumer（收資料的一方）不知道。下游就壞了。

Pydantic 只擋形狀錯誤。形狀沒變、意思變了，它抓不到。

**小例子：單位悄悄改變**

- Step 1：Producer 送 `{"order_id": 1, "amount": 5000}`。單位是「元」。Pydantic 檢查 `int`，通過。
- Step 2：Producer 把單位改成「分」，送 `{"order_id": 1, "amount": 500000}`。
- Step 3：Pydantic 檢查 `int`，還是通過。
- Step 4：Consumer 把 500000 當成「元」。營收多了 100 倍。

## 它是什麼（what）

| 層 | 管什麼 | Pydantic 管嗎 |
|---|---|---|
| Schema（形狀） | 欄位名稱、型別、是否必填 | 管 |
| Semantics（語意） | 單位、時區、Enum 的意思、`null` 的意思 | 不管。`description` 只是說明文字 |
| Quality（品質承諾） | 值的規則、整批資料的規則、是否準時 | 只管單筆規則 |
| Evolution（變更規則） | 版本、安全與破壞性改動、新舊並存多久 | 不管 |

類比：租屋合約。合約不只寫房子大小，還寫租金、租期、誰修水管。不同處：資料合約可以讓程式自動檢查。

## 怎麼運作（how）

### Semantics：三道防線加一道人工

`description` 沒有強制性。語意是最難自動把關的一層。要用多道防線：

1. **把意思變成形狀**：意思寫進欄位名稱、型別或 Enum。意思一變，形狀也變，Pydantic 就會報錯。
2. **用資料範圍檢查**：單位一變，值的範圍也變。例如檢查金額在 1 到 1,000,000 之間。
3. **用 golden case 檢查**：合約附一筆已知答案的範例。Consumer 的測試用它算結果，和預期比對。
4. **人工把關**：改到 `description` 的 PR，要 consumer 負責人批准。

```python
class Order(BaseModel):
    order_id: int
    amount_twd: int = Field(ge=0, description="訂單金額，單位：新台幣元")
    status: Literal["PAID", "REFUNDED"]
```

producer 想改成「分」時，不能改值，因為欄位叫 `amount_twd`。他要新增 `amount_twd_cent`。

### Quality：單筆與整批分開檢查

| 種類 | 檢查什麼 | 工具 |
|---|---|---|
| Row-level（單筆） | 一筆內的規則，例如 `amount >= 0` | Pydantic 的 `Field(ge=0)`、validator |
| Batch-level（整批） | `order_id` 不重複、至少 1 筆、08:00 前到 | Pandera、Great Expectations |

檢查放在 producer 送出之前。壞資料還沒離開時，修的代價最低。

### Evolution：先分安全與破壞，再訂改法

| 改動 | 是否安全 |
|---|---|
| 新增有預設值的欄位 | 安全 |
| 刪除欄位 | 破壞 |
| 改名、改型別、改單位 | 破壞 |
| 選填改必填 | 破壞 |

版本號用 `major.minor`。安全的改動加 minor（1.2 → 1.3）。破壞的改動加 major（1.3 → 2.0）。

破壞的改動走 expand, then contract（先擴後縮）：

- Step 1：新增新欄位，舊欄位照送。版本 1.3。
- Step 2：通知 consumer 改讀新欄位，等所有人改完。
- Step 3：刪除舊欄位。版本 2.0。

做法見 [[designed-to-scale-part2]]。

## 決定與規則

- `[建議]` 把意思放進欄位名稱或型別，讓意思的改動變成看得見的改動。
- `[建議]` 單筆規則用 Pydantic。整批規則用 Pandera 或 Great Expectations。
- `[建議]` 版本號用 `major.minor`。只有破壞性改動才需要上下游開會。
- `[建議]` 改 `description` 的 PR 要 consumer 負責人批准。可以用 CODEOWNERS（GitHub 的「誰負責哪個檔案」設定）。
- `[未查證]` Pandera 與 Great Expectations 的用法，憑既有知識，沒有查官方文件。
- `[已查證]` 先擴後縮的步驟，來自專案文件 [[designed-to-scale-part2]]。

## 容易搞錯 / 失敗診斷

| 症狀 | 原因 | 修法 |
|---|---|---|
| 以為 `description` 會擋錯誤 | 它只是 metadata，Pydantic 不檢查 | 用上面四道防線 |
| 營收多了 100 倍，Pydantic 沒報錯 | 單位改了，型別沒變 | 單位放進欄位名稱；加範圍檢查與 golden case |
| 開會列了表，下個月又出問題 | 那張表只是 migration plan（遷移計畫），不是合約 | 結果寫進 repo 的合約檔，並讓 CI 檢查 |
| 每個改動都要開會，很慢 | 沒分安全與破壞 | 新增有預設值的欄位走一般流程，不開會 |

Migration plan 範例：

| 欄位 | 舊 | 新 | 誰要改 | 期限 |
|---|---|---|---|---|
| 金額 | `amount_twd`（元） | `amount_twd_cent`（分） | Consumer A、B | 1/15 前改讀新欄位 |
| 舊金額欄位 | 照送 | 刪除 | Producer | 1/31 |

## 待決與下一步

- 這次只是學習，使用者沒有做出設計決定。
- 下一步：這些檢查放在哪裡執行，見 [[data-contract-enforcement-checkpoints-schema-registry-pattern]]。

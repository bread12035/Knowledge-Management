---
source_project: system design & code style
source_file: claude/data-contract-enforcement-checkpoints-schema-registry-pattern.md
title: 合約的 Enforcement：三個檢查點與 Schema Registry
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: data-contract-enforcement-checkpoints-schema-registry-pattern
aliases: [contract enforcement, 合約執行與驗證, 三個檢查點, Schema Registry, 格式註冊中心, consumer-driven contract]
date: 2026-12-21
sources: [資料合約（data contract）學習對話, 2026-12-21]
related: [[data-contract-layers-semantics-quality-evolution-concepts]], [[system-design-component-cheatsheet]], [[designed-to-scale-part2]], [[pubsub-vs-nats-jetstream-comparison]]
---

# 合約的 Enforcement：三個檢查點與 Schema Registry

## 一句話版本

合約檔本身不會擋任何東西。要把檢查放進流程的三個檢查點。訊息放很久、團隊很多時，用 Schema Registry 當中央的檢查點。

## 為什麼需要它（why）

合約只是檔案。要有人在某個時間點執行檢查。檢查放得越早，修得越便宜。PR 裡被擋下的改動，沒有人受影響。壞資料進了 consumer 的資料庫，就要清資料、重跑。

## 它是什麼（what）

Enforcement（執行與驗證）是把合約的規則放進流程，讓它自動執行。

| 檢查點 | 什麼時候 | 誰檢查 | 擋什麼 |
|---|---|---|---|
| 1. Build time（建置時） | 開 PR 時 | Producer 的 CI | 破壞性改動 |
| 2. Send time（送出時） | 資料送出前 | Producer 的程式 | 品質不合格的資料 |
| 3. Receive time（收到時） | 資料到達後 | Consumer 的程式 | 前兩關漏掉的資料 |

類比：食品工廠出貨前檢驗，買家進貨時再驗一次。不同處：軟體的檢查可以自動，每次都跑。

兩邊都要驗。Producer 不知道 consumer 實際讀了哪些欄位。Consumer 也不能假設 producer 永遠沒出錯。

## 怎麼運作（how）

情境：producer 想刪除 `amount_twd`，只把版本從 1.3 改成 1.4。

- Step 1（檢查點 1，相容性檢查）：CI 用 `Order.model_json_schema()` 產生新舊兩份 schema 並比對。欄位不見了，是破壞性改動，但版本只加 minor。CI 失敗，PR 被擋下。
- Step 2（檢查點 1，consumer 的 contract test）：Contract test（合約測試）只檢查合約，不檢查業務邏輯。Consumer 寫下「我需要什麼」，放進 producer 的 CI 去跑。這叫 consumer-driven contract（消費者驅動的合約）。Producer 因此知道誰在用這個欄位。
- Step 3（檢查點 2）：某天的資料有重複的 `order_id`。`validate(df)` 失敗。這批資料不送出，並通知負責人。
- Step 4（檢查點 3）：producer 的檢查有漏洞，壞資料送到了。Consumer 收到時再驗一次。不合格的資料放進隔離區，不進主資料庫。

```python
# Consumer A 寫的，在 producer 的 CI 執行
def test_consumer_a_needs():
    sample = load_latest_sample()
    assert sample["amount_twd"] >= 0
```

### Schema Registry

**為什麼**：團隊多、語言多、訊息會在 queue 裡放很久。要回答兩件事：現在的合約正本在哪裡？眼前這則訊息是哪一版寫的？

**是什麼**：Schema Registry（格式註冊中心）是獨立服務。它存放每一版 schema，並在接受新版本前檢查相容性。類比：圖書館的書目索引，書上只貼編號。不同處：它還會拒絕不合規則的新書目。

| 部分 | 意思 | 例子 |
|---|---|---|
| Subject | 一條資料流的名稱 | `orders` |
| Version | 第幾版 | 1、2、3 |
| Schema ID | 全域唯一編號 | 101、102 |
| Compatibility rule | 新版必須遵守的規則 | FULL：新舊版互相讀得懂 |

**怎麼運作**（subject 是 `orders`，規則是 FULL）：

- Step 1：v1（ID 101）是 `{order_id, amount_twd}`。Producer 註冊 v2，新增有預設值的 `coupon`。Registry 比對後相容，接受，ID 是 102。
- Step 2：Producer 送出 `[102][資料]`。前面是 schema ID，資料不重複寫欄位名稱。
- Step 3：Consumer 讀到 ID 102，問 registry 取得 v2，解開資料，並快取。
- Step 4：有人註冊 v3，刪除沒有預設值的 `amount_twd`。Registry 判定不相容，拒絕註冊。Producer 拿不到新 ID，送不出 v3 的訊息。

這是「檢查點 1」，只是改由中央服務執行，所有團隊都繞不過它。

## 決定與規則

- `[建議]` 三個檢查點都要做，不要只做一個。
- `[建議]` Consumer 把需求寫成 contract test，放進 producer 的 CI。
- `[建議]` 團隊多、語言多、訊息放很久：用 Schema Registry（例如 Confluent Schema Registry、Apicurio）。單一團隊、單一語言：Pydantic 模型加 `version` 欄位，再加 CI 比對。
- `[已查證]` 「小規模用 Pydantic 加 version 欄位，大規模用 Registry」的取捨，來自專案文件 [[system-design-component-cheatsheet]]。
- `[已查證]` Consumer-driven contract test 的概念，見專案文件 [[designed-to-scale-part2]]。
- `[未查證]` Registry 的註冊流程、訊息前綴 schema ID 的格式，憑既有知識，沒有查官方文件。

## 容易搞錯 / 失敗診斷

| 症狀 | 原因 | 修法 |
|---|---|---|
| Producer 刪了欄位，不知道誰會壞 | 沒有 consumer 的 contract test | 讓 consumer 把需求放進 producer 的 CI |
| Producer 檢查過了，consumer 仍收到壞資料 | 只在一個檢查點驗 | 收到時也驗，壞資料放隔離區 |
| Registry 沒擋下刪除欄位的改動 | 相容規則選的模式不保護舊 consumer | 看 Compatibility mode 的差別。`[未查證]` 預設模式是否擋得住這個改動 |

## 待決與下一步

- `[待決]` Compatibility mode：BACKWARD、FORWARD、FULL 各自保護誰。使用者還沒學到。
- `[待決]` 檢查失敗之後怎麼辦：隔離區、Dead Letter Queue（放處理失敗訊息的佇列）、通知、回退。
- 下一步：Compatibility mode。

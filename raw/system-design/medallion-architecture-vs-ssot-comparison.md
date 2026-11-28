---
source_project: system design & code style
source_file: claude/medallion-architecture-vs-ssot-comparison.md
title: Medallion Architecture(bronze / silver / gold)與 Single Source of Truth 比較
first_exported: 2026-11-29
updated: 2026-11-29
---
# Medallion Architecture(bronze / silver / gold)與 Single Source of Truth 比較

> 背景:學習 DB 設計慣例時,討論 bronze / silver / gold 分層是否符合 ETL,以及它與 SSOT 的關係。
> SSOT 的完整設計(Postgres 編輯 + GCS 發布、Release / Pointer 流程)見 `claude/single-source-of-truth-postgres-gcs-release-pattern.md`。本文只摘要 SSOT,並專注在兩者的比較。

---

## Part 1:Medallion Architecture(獎牌架構)

### 核心概念

Medallion Architecture 是一種資料分層方法。資料放在三個地方:bronze、silver、gold。資料每走一層,就更乾淨、更接近業務使用。

命名注意:是 **gold**,不是 golden。專案其他文件中的 golden(例如 golden eval)通常是另一個概念,指評測用的標準答案集,不要混用。

### 為什麼需要

如果直接清理資料並覆蓋原始檔,原始資料就消失了。之後發現清理邏輯有 bug,無法重跑。

分層之後,原始資料一直留著,隨時可以重算。

### 三層說明

| 層 | 名稱 | 內容 | 規則 |
|---|---|---|---|
| Bronze | 原始層 | 外部系統送來的原樣資料 | 不修改,不刪除 |
| Silver | 清理層 | 去重、修正型別、統一格式 | 可從 bronze 重建 |
| Gold | 業務層 | 依業務問題聚合,給報表、PowerBI、API 直接用 | 可從 silver 重建 |

### 流程範例

情境:一筆訂單 A1 進來。

- Step 1,Bronze:原樣存入。
  - `{"order_id":"A1","amt":"100.5 ","date":"2026/11/25"}`,另有一筆重複的 A1。
- Step 2,Silver:去重、修正型別與日期格式。
  - `order_id=A1, amt=100.50 (decimal), date=2026-11-25`,只剩一筆。
- Step 3,Gold:依業務問題聚合。
  - `daily_sales: 2026-11-25 → 100.50`

### 這符合 ETL 嗎?

不完全是,因為兩者在不同層次。

- Medallion 說的是**資料放在哪裡**(儲存的分層)。
- ETL 說的是**資料怎麼移動**(Extract、Transform、Load 三個動作)。

Medallion 的每一個箭頭(來源 → bronze → silver → gold)都是一次搬移加轉換,所以裡面有 ETL 的動作。

順序通常是 **ELT**,不是傳統 ETL:

- 傳統 ETL:先 Transform,再 Load。原始資料通常不保留。
- Medallion(ELT):先把原始資料 Load 進 bronze,再 Transform 成 silver 和 gold。

類比:bronze 像剛送到的食材,silver 像洗好切好的食材,gold 像做好的菜。
不同點:廚房裡食材用完就沒了。Bronze 會一直保留,所以可以重做。

---

## Part 2:Single Source of Truth(摘要)

同一份資料,只有一個地方可以改。其他地方都是從這裡產生的複本。兩邊不一致時,以 SSOT 為準。

在 prompt 發布設計中:

- Postgres = SSOT。人只能在這裡編輯。
- GCS = 由 `config_gen` 單向產生的 Release。人不能直接改。
- Service 只讀 GCS,不連 Postgres。

細節(Release、Immutable、Pointer、`manifest`、Publish Flow)見上述 SSOT 文件。

---

## Part 3:兩者比較

### 核心差異

- SSOT 回答:**資料不一致時,聽誰的?**
- Medallion 回答:**資料怎麼分階段變乾淨?**

兩者不是對手,可以同時使用。

### 共同點:方向只有一個

兩者都規定資料只往一個方向流,下游的資料都可以重建。

- SSOT:Postgres → `config_gen` → GCS。GCS 錯了,就重新產生。
- Medallion:bronze → silver → gold。Gold 錯了,就從 bronze 重算。

兩者都不允許人直接改下游。

### 差異

| | SSOT | Medallion |
|---|---|---|
| 要解決的問題 | 兩份資料不一致 | 原始資料不能直接用 |
| 誰寫入資料 | 人(經 FastAPI 編輯) | 外部系統(機器寫入) |
| 下游的樣子 | 同一份內容換成消費格式 | 每層形狀不同(原始 → 乾淨 → 聚合) |
| 保留歷史的方式 | Release 資料夾(每版完整一份) | Bronze 保留全部原始資料 |

### 小例子:同一筆訂單 A1

- Step 1:訂單系統是**業務事實**的來源。
- Step 2:Bronze 存「我們收到了什麼」。它是**收到內容**的 SSOT,但不是業務事實的 SSOT。
- Step 3:Silver 與 gold 都是從 bronze 算出來的。算錯了,就改邏輯再重跑,不手動改 gold。

### 一句話

SSOT 是一條規則:誰說了算。
Medallion 是一種結構:資料分幾層。
Medallion 裡的 bronze,通常扮演「這條資料管線的 SSOT」。

---

## 下一步學習

從 bronze 重跑(reprocessing):因為有 SSOT,所以下游可以重建。重跑時如何避免重複寫入(idempotent,重複執行結果相同),以及 silver 層的 data quality 檢查規則。

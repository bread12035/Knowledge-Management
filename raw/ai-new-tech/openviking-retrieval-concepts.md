---
source_project: AI new tech & studies
source_file: claude/openviking-retrieval-concepts.md
title: OpenViking 的搜尋方法
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: openviking-retrieval-concepts
aliases: [OpenViking 檢索, OpenViking 搜尋方法, find vs search, hybrid index, sparse_vector, rerank, intent analysis, relations link 探索, L0 L1 L2 往下讀]
date: 2026-12-16
updated: [2026-12-16 連到 session 推薦提案 [[session-next-page-recommendation-pattern]]]
sources: [OpenViking 檢索與 L0/L1 改善提案討論, 2026-12-16; https://docs.openviking.ai/en/concepts/07-retrieval; https://docs.openviking.ai/en/concepts/03-context-layers; https://docs.openviking.ai/en/concepts/05-storage; https://www.mintlify.com/volcengine/OpenViking/api/filesystem/link; https://github.com/volcengine/OpenViking]
related: [[openviking-concepts]], [[openviking-l0-l1-improvement-pattern]], [[session-next-page-recommendation-pattern]], [[Rerank 三種比較方式：Pointwise、Pairwise、Listwise]], [[Ontology 與 Knowledge Graph 指南]], [[dream-knowledge-pipeline-pattern]]
---

# OpenViking 的搜尋方法

## 一句話版本

一個 query 進來，OpenViking 做一次全域向量搜尋（索引裡可能還有 sparse 向量）。有條件時再 rerank。結果帶著 abstract 回傳。

之後往下讀 L1、L2，以及沿 link 探索，是呼叫 OpenViking 的 agent 的工作。文件沒寫這兩件事的細節。

## 為什麼需要它（why）

- 官方頁面只說：先用短摘要找內容，需要細節才載入全文。`[已查證]`
- 為什麼這樣設計，文件沒直接寫。我的推論：搜尋和瀏覽全文太貴。`[未查證]`

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| `find()` | 單一查詢。不看 session，不做 intent 分析，不 rerank |
| `search()` | 可帶 session。可做 intent 分析。有 reranker 時會 rerank |
| intent analysis | LLM 把問題改寫成 0 到多個帶類型的查詢。要有 session 內容，並開啟 `retrieval.enable_intent` |
| `vector` | 語意向量欄位（dense） |
| `sparse_vector` | 索引裡的另一個向量欄位。來源沒寫，不等於 BM25 |
| `flat_hybrid` | 儲存頁範例的索引類型，頁面稱它為 hybrid index |
| `level` | 查詢參數，限定比對 L0、L1 或 L2 |
| rerank | 只重排已有的候選，不會再搜尋 |
| `link()` / `relations()` | 建立或查詢兩個 URI 之間有方向的關係，可附 reason |
| `ov compile` | 啟用 VikingBot 後，把資料整理成 wiki、knowledge graph 或報告 |
| L0 / L1 / L2 | 目錄的 `.abstract.md`（預設 256 字元）、`.overview.md`（預設 4000 字元）、原始檔。L0 與 L1 是目錄層級，一般檔案沒有 |

## 怎麼運作（how）

### A. 一個 query 怎麼被搜（`search()`）

Step 1：如果 session 有內容且開啟 intent 分析，改寫成 0 到多個查詢。`find()` 跳過這步。
Step 2：每個查詢做一次全域向量搜尋。範圍可用目錄、資料類型、權限、metadata、`level` 限定。不遞迴走目錄。
Step 3：`search()` 且有 reranker：取 `2 × limit` 筆，rerank，最多留 `limit` 筆。其他情況：取 `limit` 筆，不 rerank。rerank 失敗時，退回向量分數。
Step 4：回傳 URI、資料類型、level、abstract、分數。`[已查證]`

小例子（示意）：
- 輸入：`search("token 過期怎麼處理")`，範圍 `viking://resources/docs/auth/`，`limit=10`，有 reranker。
- 過程：先取 20 筆向量候選，reranker 只看每筆的 abstract 重排。
- 輸出：10 筆 `uri + level + abstract + score`。

### B. agent 往下讀 L0、L1、L2

Step 1：看結果裡的 abstract，也就是 L0。
Step 2：需要時用 `overview()` 讀 L1，判斷目錄範圍，決定要不要深入。
Step 3：只對需要的檔案用 `read()` 讀 L2。

這三步在搜尋之後，不在 OpenViking 的檢索流程裡。文件沒寫停止規則、多輪規則，也沒寫 agent 會不會自動載入 L2。`[已查證]`（文件沒寫）規則要寫在 agent 的 prompt 或 skill 裡。

### C. 沿 llm-wiki 的 link 探索

Step 1：用 `search()` 找到起點 URI。
Step 2：agent 呼叫 `relations(uri)`，看有哪些連結。`[建議]`（`relations()` 存在，回傳格式沒寫）
Step 3：依 reason 挑要追的連結，再讀那一頁的 L0 或 L1。

`link(from_uri, uris, reason)` 建立的關係有方向，A 指向 B 不代表 B 指向 A。關係永久存在 context database。第三方文件頁說它會提升檢索，但沒說搜尋怎麼用它。`[已查證]`

## 決定與規則

- `[建議]` L0 是最確定有被索引的一層，也是 rerank 看的一層。改善檢索先從 L0 下手。
- `[建議]` 做小實驗確認 L1、L2 有沒有索引：同一個錯題，用 `find` 分別指定 `level` 為 L0 和 L1 各查一次。
- `[建議]` agent 的 skill 要寫明：何時讀 L1，何時讀 L2，最多幾輪。

## 容易搞錯

- 搜尋不是「先搜 L0，再搜 L1，再搜 L2」。檢索頁說一次搜尋可比對 L0、L1、L2 的紀錄。儲存頁的 schema 卻只列 L0 的 `abstract` 欄位。兩頁不一致。`[已查證]`
- 「往下鑽」不是搜尋流程的一部分。
- `find()` 永遠不 rerank。
- 有 `sparse_vector` 欄位，不等於用了 BM25。融合方式也沒寫。
- rerank 看什麼，兩頁說法不同：Context Layers 頁說 L1 支援 rerank，檢索頁說 reranker 看 abstract。
- 舊版 README 寫「目錄遞迴檢索」。現行檢索文件說明不做遞迴。

## 待決與下一步

- `[待決]` L1、L2 有沒有索引紀錄。
- `[待決]` sparse 向量是不是 BM25。dense 與 sparse 怎麼融合。
- `[待決]` agent 會不會自動讀 L2。多輪的停止規則。README 引用的 VikingRAG 論文提到「需要時才」多輪，產品有沒有出貨不明。
- `[待決]` relations 會不會影響排名，還是只多帶出結果。
- `[未查證]` `ov compile` 的輸出（wiki、graph、link）有沒有被建索引，或在查詢時使用。
- `[未查證]` L0 與 L1 用哪個模型產生。
- 來源說明：官方頁面是經網頁擷取摘要，不是逐字核對。README 與 mintlify 頁是存檔副本（README 擷取日 2026-10-30）。
- 下一步：做 `find` 指定 `level` 的小實驗。

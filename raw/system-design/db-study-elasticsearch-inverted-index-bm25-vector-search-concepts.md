---
source_project: system design & code style
source_file: claude/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md
title: Elasticsearch：Inverted Index、BM25 與向量搜尋
first_exported: 2026-12-20
updated: 2026-12-20
---
---
name: db-study-elasticsearch-inverted-index-bm25-vector-search-concepts
aliases: [Elasticsearch, ES, inverted index, 反向索引, 倒排索引, BM25, dense_vector, kNN search, HNSW, 向量搜尋, 反向搜尋, elasticsearch-inverted-index-bm25-vector-search-concepts]
date: 2026-12-16
updated: [2026-12-16 檔名加上 db-study- 前綴]
sources: [Elasticsearch 與反向索引、BM25、向量搜尋 學習對話, 2026-12-16]
related: [[rrf-score-fusion-reranker-hybrid-search-concepts]] [[rag-methods-comparison]] [[btree-vs-lsm-tree-db-selection]]
---

# Elasticsearch：Inverted Index、BM25 與向量搜尋

## 一句話版本

Elasticsearch（ES）用 **inverted index** 快速找出「哪些文件有這個詞」，用 **BM25** 排順序，用 **kNN search** 找「意思像」的文件。

## 為什麼需要它（why）

- 有 100 萬篇文件，要找出含有「TSMC」的文件。
- 一篇一篇掃，文件越多越慢。SQL 的 `LIKE '%TSMC%'` 也是這樣。
- 找到之後還有兩個問題：
  - 有 1000 篇都有這個詞，誰排前面？
  - 文件寫「foundry」，你查「晶圓代工」，字不同，找不到。

## 它是什麼（what）

- **Elasticsearch（ES）**：專門做搜尋的資料庫。存文件，用關鍵字或語意查。
- **Inverted index（反向索引）**：一張「詞 → 有這個詞的文件」的對照表。它像書後面的索引頁。不同點：ES 的索引是機器自動建的，詞表排好序，找詞很快。
- **BM25**：一條打分數的公式，給「文件和關鍵字有多相關」打分。`[未查證]` 三個直覺：詞出現越多次分數越高（但加分有上限）；詞越稀有越重要；文件越短，同一個詞的分量越重。
- **Embedding**：把文字變成一串數字（向量）。意思相近的文字，向量也相近。
- **kNN search**：找離查詢向量最近的 k 個向量。
- **HNSW**：一種近似最近鄰的圖索引。ES 的向量搜尋用它。`[未查證]`
- **dense_vector**：ES 存向量的欄位類型。`[未查證]`

## 怎麼運作（how）

**A. 關鍵字搜尋（反向索引 + BM25）**

例子：存 3 篇文件。
- Doc 1：`TSMC builds chips`
- Doc 2：`Google builds AI`
- Doc 3：`TSMC makes AI chips`

- Step 1（寫入）：把文件切成詞，轉成小寫。Doc 1 變成 `tsmc`、`builds`、`chips`。
- Step 2（建表）：每個詞記下它在哪些文件。

| 詞 | 文件 |
|---|---|
| tsmc | 1, 3 |
| builds | 1, 2 |
| chips | 1, 3 |
| google | 2 |
| ai | 2, 3 |
| makes | 3 |

- Step 3（查詢）：輸入 `tsmc ai`。`tsmc` → [1, 3]。`ai` → [2, 3]。兩個都要有，取交集 → [3]。
- Step 4（排序）：候選有多篇時，用 BM25 打分。Doc 3 同時有兩個詞，分數最高。

輸出：Doc 3。

**B. 向量搜尋**

- Step 1：用 embedding model 把文件變成向量。
- Step 2：向量存進 `dense_vector` 欄位。
- Step 3：查詢時，問題也變成向量。ES 做 kNN search，回傳最近的幾篇。

例子：文件 `TSMC is the largest foundry`，查詢 `晶圓代工龍頭`。BM25 找不到，因為字不同。向量搜尋找得到，因為意思接近。

## 兩種搜尋的分工

| | 反向索引 + BM25 | 向量搜尋 |
|---|---|---|
| 比較什麼 | 字一不一樣 | 意思像不像 |
| 用的索引 | Inverted index | HNSW |
| 擅長 | 專有名詞、代號 | 同義詞、換句話說 |
| 弱點 | 找不到同義說法 | 找不到精確名詞 |

兩者可以一起用，叫 hybrid search。分數怎麼合併，見 [[rrf-score-fusion-reranker-hybrid-search-concepts]]。

## 決定與規則

這次討論沒有使用者做出的設計決定。

## 容易搞錯

- **反向索引不等於 BM25。** 反向索引負責「找候選」。BM25 負責「排順序」。
- **向量搜尋不用反向索引。** 它用 HNSW，是另一種索引。
- **ES 不會自己懂語意。** 向量要由 embedding model 產生。你可以自己算好再存。`[未查證]` 新版 ES 也有內建串接 model 的功能（例如 `semantic_text`），細節沒有查。
- **「反向搜尋」一詞有兩種可能。** 這次我理解成 inverted index。另一種可能是 percolator（先存查詢，再拿新文件去比對）。

## 待決與下一步

- `[待決]` 使用者說的「反向搜尋」，我理解成 inverted index。使用者沒有確認。如果指的是 percolator，要另外寫一份。
- `[待決]` Analyzer（寫入時怎麼切詞，中文沒有空格，切法會決定搜不搜得到）還沒教。
- `[未查證]` 本文全部內容來自既有知識，沒有上網查。版本細節（BM25 為預設、`dense_vector`、`semantic_text`）請再核對 ES 官方文件。
- 下一步：hybrid search，也就是兩種分數怎麼合併。可接 [[rrf-score-fusion-reranker-hybrid-search-concepts]]。

---
source_project: system design & code style
source_file: claude/db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts.md
title: ANN index：Embedding search 的索引（HNSW 與暴力比對）
first_exported: 2026-12-20
updated: 2026-12-20
---
---
name: db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts
aliases: [ANN index, HNSW, approximate nearest neighbor, 近似最近鄰, brute force, exact kNN, 暴力比對, IVF, 向量索引, num_candidates, ef_search, ann-index-hnsw-vs-brute-force-vector-search-concepts]
date: 2026-12-16
updated: [2026-12-16 檔名加上 db-study- 前綴]
sources: [Embedding search 可不可以建 index 學習對話, 2026-12-16]
related: [[db-study-elasticsearch-inverted-index-bm25-vector-search-concepts]] [[db-study-hybrid-search-recall-improvement-methods-comparison]] [[rag-methods-comparison]]
---

# ANN index：Embedding search 的索引（HNSW 與暴力比對）

## 一句話版本

Embedding search 可以建 index，叫 **ANN index**。它不比對全部向量，只走一小部分，所以快。代價是它是近似的，可能漏掉真正最近的向量。

## 為什麼需要它（why）

- 沒有 index 時，只能**暴力比對**（brute force，也叫 exact kNN）。
- 查詢向量要和每一個文件向量算一次距離。
- 有 100 萬筆文件、每個向量 1024 維，每次查詢就算 100 萬次。資料越多越慢。

## 它是什麼（what）

- **ANN**（Approximate Nearest Neighbor，近似最近鄰）：找「很接近」的向量，不保證是「最近」的。
- **HNSW**（Hierarchical Navigable Small World）：把向量連成一張多層的圖。上層點少、跳得遠。下層點多、精細。
- 類比：導航地圖。先走高速公路，再走小路。不同點：導航保證最短路徑。HNSW 不保證。
- **IVF**：另一類 ANN index。先把向量分群，查詢時只看最近的幾群。這份 note 不展開。
- ANN index 和反向索引不同。反向索引找「字」。ANN index 找「近的向量」。B-tree 也不行，它只管相等和大小比較（見 [[rag-methods-comparison]]）。

## 怎麼運作（how）

**例子：** 8 筆文件，查詢向量 q。距離是示意用的假數字。

- Step 1（建 index）：寫入文件時，每個向量連到幾個最近的鄰居，形成一張圖。
- Step 2（查詢）：從入口點 D1 出發。D1 離 q 的距離是 0.9。
- Step 3：看 D1 的鄰居。D4 是 0.6，D7 是 0.8。往更近的 D4 走。
- Step 4：看 D4 的鄰居。D2 是 0.2，D5 是 0.5。往 D2 走。
- Step 5：D2 的鄰居都比 D2 遠。停下。

輸出：D2。只算了圖上走過的那幾個點的距離，不用算全部 8 個。資料有 100 萬筆時，省得更多。

## 決定與規則

這次討論沒有使用者做出的設計決定。

- `[建議]` 資料很少時，可以不建 index。暴力比對可能就夠快。尚未實測。
- `[建議]` 用 Recall@k 比較「ANN 的結果」和「暴力比對的結果」，量出 ANN 漏了多少。

## 容易搞錯

- **近似會漏。** 圖可能停在「附近最近」的點，不是「全部最近」的點。對策：把 ES 的 `num_candidates`（pgvector 是 `ef_search`）調大，讓它多看候選。代價是變慢。`[未查證]` 參數名稱與預設值請核對官方文件。
- **距離的算法要在建 index 時決定。** 常見的有 cosine、內積、歐氏距離。查詢要用同一種。
- **換 embedding model，要重建 index。** 新舊向量的空間不同。
- **HNSW 不是唯一的選擇。** 還有 IVF 等。

## 待決與下一步

- `[待決]` ES `dense_vector` 預設有沒有建 index、各系統的預設參數，沒有查。
- `[待決]` IVF 還沒教。
- `[未查證]` 本文全部內容來自既有知識，沒有上網查。
- 下一步：Recall@k 與 golden dataset。它也能量 ANN 比暴力比對漏了多少。可接 [[db-study-hybrid-search-recall-improvement-methods-comparison]]。

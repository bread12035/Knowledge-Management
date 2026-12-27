---
id: vector-index-ann
title: 向量索引：brute-force、ANN 與 HNSW（Vector index / ANN）
type: concept
summary: 向量相似搜尋是任務；brute-force 每筆都算、100% 準但慢，ANN 用「幾乎最近」換速度，HNSW 是最常用的 ANN（多層圖，上層大步跳、下層小步找）；要用 Recall@k 對照 brute-force 量漏了多少
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/hnsw-ann-vector-search-concepts.md#它是什麼（what）, raw/ai-new-tech/hnsw-ann-vector-search-concepts.md#怎麼運作（how）, raw/ai-new-tech/hnsw-ann-vector-search-concepts.md#決定與規則, raw/ai-new-tech/hnsw-ann-vector-search-concepts.md#容易搞錯, raw/system-design/db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts.md#為什麼需要它（why）, raw/system-design/db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts.md#它是什麼（what）, raw/system-design/db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts.md#決定與規則, raw/system-design/db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts.md#容易搞錯]
evidence: [討論結論, 我的判斷, 示意, OPTIONAL]
related: [inverted-index-bm25, hybrid-search-rrf, recall-improvement, dimension-reduction, btree-vs-lsm]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 向量索引：brute-force、ANN 與 HNSW（Vector index / ANN）

> 向量相似搜尋是任務；brute-force 每筆都算、100% 準但慢，ANN 用「幾乎最近」換速度，HNSW 是最常用的 ANN（多層圖，上層大步跳、下層小步找）；要用 Recall@k 對照 brute-force 量漏了多少

## 重點
- 三個層級不是互相競爭：任務（embedding similarity search）→ 精確（brute-force kNN）或近似（ANN）→ 哪一種近似（HNSW、IVF）{討論結論}
- Brute-force 每次查詢都和全部向量算距離：100 萬筆、1024 維就是每次 100 萬次距離計算 {我的判斷}
- HNSW 把向量連成多層圖：從頂層入口往更近的鄰居跳，沒有更近的就下降一層，到底層 L0 收集候選取最近 k 個；只算走過的點，所以快 {討論結論}
- 「近似」的代價是可能停在「附近最近」而漏掉真正最近的點；調大候選數（ES `num_candidates`、pgvector `ef_search`）多看候選，代價是變慢（參數名稱原文未查證）{我的判斷}
- B-tree 不能做向量近鄰查詢，它只處理相等與大小比較；反向索引找「字」，ANN index 找「近的向量」（[[inverted-index-bm25]]）{我的判斷}

## 細節
- 選用建議（使用者未選定）：少於幾萬筆用 brute-force 就夠；資料多、要低延遲、記憶體夠選 HNSW；記憶體吃緊考慮 IVF（先分群、只搜最近幾群，較省記憶體但常常較不準）；pgvector、Qdrant 都支援 HNSW {我的判斷}
- 距離算法（cosine、內積、歐氏）建 index 時就決定，查詢要用同一種；換 embedding model 要重建 index，新舊向量不在同一空間 {我的判斷}
- 類比：找最近的咖啡店，brute-force 是每間都走一遍，HNSW 是高鐵到城市、捷運到區、最後步行；落差是 HNSW 可能漏掉真正最近的那間，而且圖要放在記憶體 {討論結論}
- 系統設計側原文全文標未查證（憑既有知識），所以那一份的技術陳述都標 {我的判斷} {我的判斷}
- 尚未學 {OPTIONAL}：M、efConstruction、efSearch 對速度、準確度、記憶體的影響；建圖（插入）流程；與 IVF、PQ、DiskANN 的實測比較。

## 在設計中怎麼用
- 上線前用 Recall@k 比較 ANN 與 brute-force 的結果（同一份 golden queries），量出近似漏了多少，再決定候選數 {我的判斷}
- 漏掉的文件不一定是 ANN 的錯，先依 [[recall-improvement]] 判斷是哪一種洞。

## 相關
- [[inverted-index-bm25]]：找字的索引，與向量索引分工
- [[hybrid-search-rrf]]：兩種排名的合併
- [[recall-improvement]]：漏掉文件時的診斷與修法
- [[dimension-reduction]]：降維後查詢也要轉換
- [[btree-vs-lsm]]：B-tree 能做與不能做的查詢

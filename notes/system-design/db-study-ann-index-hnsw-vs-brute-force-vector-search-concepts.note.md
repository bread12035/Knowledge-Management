---
raw: raw/system-design/db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts.md
raw_sha256: 25ba6ef2f45e4ed040e0c53cbcc949f0bd70332af7c305b1a20fd98d18e93ac2
source: system-design
title: ANN index：Embedding search 的索引（HNSW 與暴力比對）
generated: 2026-12-27
---
# ANN index：Embedding search 的索引（HNSW 與暴力比對）（note）

## 一句話
Embedding search 可以建 ANN index（例如 HNSW）：查詢只走圖上一小部分向量所以快，代價是近似、可能漏掉真正最近的向量；沒有 index 時只能暴力比對（exact kNN），每次查詢都要和全部向量算距離。

## 主張
證據標記對照：原文是 2026-12-16「Embedding search 可不可以建 index」學習對話的筆記。原文在「待決與下一步」寫明 `[未查證]` 本文全部內容來自既有知識、沒有上網查，因此全文的技術陳述一律標 {我的判斷}，不升級為 {討論結論}；`[建議]` 標 {我的判斷}；`[待決]` 寫成「未定」並標 {我的判斷}；8 筆文件、D1–D8 與 0.9／0.6 等距離是原文明說的示意假數字，標 {示意}。原文寫明「這次討論沒有使用者做出的設計決定」，故不標 {使用者決定}。

### 一句話版本
- Embedding search 可以建 index，叫 ANN index；它不比對全部向量、只走一小部分，所以快，代價是近似、可能漏掉真正最近的向量 {我的判斷} (一句話版本)

### 為什麼需要它（why）
- 沒有 index 時只能暴力比對（brute force，又稱 exact kNN）：查詢向量要和每一個文件向量各算一次距離 {我的判斷} (why)
- 100 萬筆文件、每個向量 1024 維時，每次查詢要算 100 萬次距離；資料越多越慢 {我的判斷} (why)

### 它是什麼（what）
- ANN（Approximate Nearest Neighbor，近似最近鄰）找「很接近」的向量，不保證找到「最近」的 {我的判斷} (what)
- HNSW（Hierarchical Navigable Small World）把向量連成多層的圖：上層點少、跳得遠，下層點多、精細 {我的判斷} (what)
- HNSW 類比導航地圖「先走高速公路再走小路」；差別是導航保證最短路徑，HNSW 不保證最近 {我的判斷} (what)
- IVF 是另一類 ANN index：先把向量分群，查詢時只看最近的幾群；原文未展開 {我的判斷} (what)
- ANN index 與反向索引不同：反向索引找「字」，ANN index 找「近的向量」 {我的判斷} (what)
- B-tree 不能做向量近鄰查詢，因為它只處理相等與大小比較 {我的判斷} (what)

### 怎麼運作（how）
- 建 index：寫入文件時，每個向量連到幾個最近的鄰居，形成一張圖 {我的判斷} (how Step 1)
- 查詢：從入口點出發，每步看目前點的鄰居、往離查詢向量更近的鄰居走，直到所有鄰居都比目前點遠就停下並輸出目前點 {我的判斷} (how Step 2–5)
- 例子：入口 D1（0.9）→ 鄰居 D4（0.6）、D7（0.8）走 D4 → 鄰居 D2（0.2）、D5（0.5）走 D2 → D2 鄰居都更遠，輸出 D2；只算了走過的點，不用算全部 8 個 {示意} (how)
- 只算圖上走過的點的距離，資料量越大（如 100 萬筆）相對暴力比對省得越多 {我的判斷} (how)

### 決定與規則
- 資料很少時可以不建 index，暴力比對可能就夠快；尚未實測 {我的判斷} (決定與規則 `[建議]`)
- 用 Recall@k 比較 ANN 結果與暴力比對結果，量出 ANN 漏了多少 {我的判斷} (決定與規則 `[建議]`)

### 容易搞錯
- 近似會漏：圖搜尋可能停在「附近最近」而不是「全部最近」的點 {我的判斷} (容易搞錯)
- 對策是調大候選數（ES `num_candidates`、pgvector `ef_search`）讓它多看候選，代價是變慢；參數名稱與預設值原文標未查證，需核對官方文件 {我的判斷} (容易搞錯)
- 距離算法（cosine、內積、歐氏距離）要在建 index 時決定，查詢必須用同一種 {我的判斷} (容易搞錯)
- 換 embedding model 要重建 index，因為新舊向量處在不同空間 {我的判斷} (容易搞錯)
- HNSW 不是唯一的 ANN index，還有 IVF 等 {我的判斷} (容易搞錯)

### 待決與下一步
- 未定：ES `dense_vector` 預設是否建 index、各系統的預設參數，尚未查 {我的判斷} (待決)
- 未定：IVF 尚未教 {我的判斷} (待決)
- 下一步：用 Recall@k 與 golden dataset 量 ANN 比暴力比對漏了多少，可接 hybrid search recall 改善方法的比較 {我的判斷} (下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：knowledge-retrieval-design（topic；精確欄位用結構化查詢不用向量猜）、hybrid-search-rrf（向量排名的候選來源就是 ANN 搜尋）、postgres-hub（pgvector 的 `ef_search`、Postgres 兼當向量庫）、btree-vs-lsm（B-tree 只管相等與大小比較，不能做近鄰查詢）、rerank-strategies-x-hybrid-search-rrf（第一階段要寬：調大 `num_candidates` 是同一件事）、golden-dataset（Recall@k 需要的固定題庫）、cache-invalidation 與 injected-context-x-cache-invalidation（換 embedding model 就整批重建衍生索引）
- system-design raw：db-study-elasticsearch-inverted-index-bm25-vector-search-concepts（反向索引與 ES 向量搜尋）、db-study-hybrid-search-recall-improvement-methods-comparison（下一步 Recall@k）、rag-methods-comparison（B-tree 不適用的說明）
- ai-new-tech 概念：golden-dataset 與 paired-test（用 Recall@k 比較 ANN 與 exact kNN 兩版結果）、dimension-reduction（高維向量、1024 維）、contextual-chunk-index 與 reflection-qa（向量索引的內容端）、rerank-strategies（ANN 召回後再精排）

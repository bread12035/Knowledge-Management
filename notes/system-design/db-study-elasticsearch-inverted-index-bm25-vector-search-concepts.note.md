---
raw: raw/system-design/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md
raw_sha256: ba2f0a29240fbb7b9fff98a052c9570198b0adcd6ef947b09cb8f6d6511590b7
source: system-design
title: Elasticsearch：Inverted Index、BM25 與向量搜尋
generated: 2026-12-27
---
# Elasticsearch：Inverted Index、BM25 與向量搜尋（note）

## 一句話
Elasticsearch 用 inverted index 找出含某個詞的候選文件，用 BM25 排序，用 HNSW 上的 kNN search 找意思相近的文件；前者擅長專有名詞、後者擅長同義說法，兩者合用稱為 hybrid search。

## 主張
原文證據標記對應：`[未查證]` → {我的判斷}（原文註明全部內容來自既有知識、沒有上網查）；`[待決]` → {討論結論}，並在主張中寫明待決；TSMC 三篇文件、`晶圓代工龍頭` 查詢等例子 → {示意}；無標記 → {討論結論}。原文寫明「這次討論沒有使用者做出的設計決定」，故不標 {使用者決定}。原文章節沒有編號，以章節名稱標示。

### 為什麼需要它（why）
- 逐篇掃描文件（SQL 的 `LIKE '%TSMC%'` 也是如此）會隨文件數變多而變慢 {討論結論} (why)
- 找到含關鍵字的文件後還有兩個問題：上千篇命中時誰排前面，以及文件用字與查詢用字不同（「foundry」對「晶圓代工」）時找不到 {討論結論} (why)

### 它是什麼（what）
- Elasticsearch（ES）是專門做搜尋的資料庫，存文件，可用關鍵字或語意查詢 {討論結論} (what)
- Inverted index（反向索引、倒排索引）是「詞 → 含這個詞的文件」的對照表，由機器自動建立，詞表排序過，查詞很快 {討論結論} (what)
- BM25 是給「文件與關鍵字有多相關」打分的公式，三個直覺：詞出現越多次分數越高但加分有上限、詞越稀有越重要、文件越短同一個詞分量越重 {我的判斷} (what)
- Embedding 把文字轉成向量，意思相近的文字向量也相近；kNN search 找離查詢向量最近的 k 個向量 {討論結論} (what)
- ES 的向量搜尋使用 HNSW（近似最近鄰的圖索引），向量存在 `dense_vector` 欄位類型 {我的判斷} (what)

### 怎麼運作（how）
- 關鍵字搜尋流程：寫入時切詞並轉小寫 → 每個詞記下出現的文件 → 查詢時取各詞文件清單的交集 → 候選多篇時用 BM25 打分排序 {討論結論} (how A)
- 例：Doc 1 `TSMC builds chips`、Doc 2 `Google builds AI`、Doc 3 `TSMC makes AI chips`；查 `tsmc ai` 得 `tsmc` → [1, 3]、`ai` → [2, 3]，交集為 [3]，Doc 3 同時有兩個詞、分數最高 {示意} (how A)
- 向量搜尋流程：embedding model 把文件轉成向量 → 存進 `dense_vector` 欄位 → 查詢也轉成向量，ES 做 kNN search 回傳最近的幾篇 {討論結論} (how B)
- 例：文件 `TSMC is the largest foundry`、查詢 `晶圓代工龍頭`，BM25 因字不同找不到，向量搜尋因意思接近找得到 {示意} (how B)

### 兩種搜尋的分工
- 反向索引 + BM25 比較字是否相同、用 inverted index、擅長專有名詞與代號、弱點是找不到同義說法 {討論結論} (分工表)
- 向量搜尋比較意思是否相近、用 HNSW、擅長同義詞與換句話說、弱點是找不到精確名詞 {討論結論} (分工表)
- 兩者一起用稱為 hybrid search；分數合併方式在另一篇 rrf-score-fusion-reranker-hybrid-search-concepts {討論結論} (分工)

### 容易搞錯
- 反向索引不等於 BM25：反向索引負責找候選，BM25 負責排順序 {討論結論} (容易搞錯)
- 向量搜尋不用反向索引，而是用 HNSW 這另一種索引 {討論結論} (容易搞錯)
- ES 不會自己懂語意，向量要由 embedding model 產生，可以自己算好再存 {討論結論} (容易搞錯)
- 新版 ES 可能有內建串接 model 的功能（例如 `semantic_text`），細節未查 {我的判斷} (容易搞錯)
- 「反向搜尋」一詞有兩種可能：inverted index，或 percolator（先存查詢，再拿新文件去比對） {討論結論} (容易搞錯)

### 待決與下一步
- 待決：使用者說的「反向搜尋」被理解成 inverted index，使用者未確認；若指 percolator 需另寫一份 {討論結論} (待決)
- 待決：Analyzer（寫入時怎麼切詞）尚未討論；中文沒有空格，切法決定搜不搜得到 {討論結論} (待決)
- 版本細節（BM25 為預設、`dense_vector`、`semantic_text`）需再對照 ES 官方文件核對 {我的判斷} (待決)
- 下一步：hybrid search 的分數合併，接 rrf-score-fusion-reranker-hybrid-search-concepts {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：hybrid-search-rrf（兩種分數怎麼合併，原文的下一步）、rerank-strategies 與 rerank-strategies-x-hybrid-search-rrf（候選找出後的重排序）、knowledge-retrieval-design（topic，檢索設計總覽）、contextual-chunk-index（索引建立方式）、retrieval-sufficiency-evaluator、btree-vs-lsm（原文 related 的 btree-vs-lsm-tree-db-selection；DB 索引結構對照）、postgres-hub（Postgres 全文/向量搜尋 vs 專用搜尋 DB 的選型）、build-vs-buy
- system-design raw：rrf-score-fusion-reranker-hybrid-search-concepts、rag-methods-comparison、btree-vs-lsm-tree-db-selection（原文 related）
- ai-new-tech 概念：RAG 的 retrieval 階段（BM25 + embedding 的 hybrid retrieval）、contextual retrieval / contextual BM25、llm-wiki-x-knowledge-retrieval-design、ontology-knowledge-graph-x-knowledge-retrieval-design（另一種檢索路線）、agent memory 的檢索層（memory 怎麼被找回）

---
id: inverted-index-bm25
title: 反向索引與 BM25（Inverted index / BM25）
type: concept
summary: Inverted index 是「詞 → 含這個詞的文件」對照表，負責找候選；BM25 給候選打分排序；向量搜尋用另一種索引（HNSW），擅長同義說法；兩者合用就是 hybrid search
domains: [system-design]
sources: [raw/system-design/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md#為什麼需要它（why）, raw/system-design/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md#它是什麼（what）, raw/system-design/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md#怎麼運作（how）, raw/system-design/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md#兩種搜尋的分工, raw/system-design/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md#容易搞錯, raw/system-design/db-study-elasticsearch-inverted-index-bm25-vector-search-concepts.md#待決與下一步]
evidence: [討論結論, 我的判斷, 示意]
related: [vector-index-ann, hybrid-search-rrf, recall-improvement]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 反向索引與 BM25（Inverted index / BM25）

> Inverted index 是「詞 → 含這個詞的文件」對照表，負責找候選；BM25 給候選打分排序；向量搜尋用另一種索引（HNSW），擅長同義說法；兩者合用就是 hybrid search

## 重點
- 逐篇掃描（SQL 的 `LIKE '%TSMC%'` 也是）隨文件數變慢；inverted index 在寫入時切詞、轉小寫、記下每個詞出現在哪些文件，查詢時取各詞文件清單的交集 {討論結論}
- 反向索引不等於 BM25：反向索引找候選，BM25 排順序 {討論結論}
- BM25 三個直覺：詞出現越多次分數越高但有上限、詞越稀有越重要、文件越短同一個詞分量越重 {我的判斷}
- 字面比對的弱點是同義說法：文件寫「foundry」、查「晶圓代工龍頭」找不到；向量搜尋（ES 的 `dense_vector` + HNSW kNN）找得到，但找不到精確名詞與代號 {討論結論}{我的判斷}
- ES 不會自己懂語意，向量要由 embedding model 產生，可以自己算好再存 {討論結論}

## 細節
| | 反向索引 + BM25 | 向量搜尋 |
| --- | --- | --- |
| 比的是 | 字是否相同 | 意思是否相近 |
| 索引 | inverted index | HNSW（[[vector-index-ann]]） |
| 擅長 | 專有名詞、代號 | 同義詞、換句話說 |
| 弱點 | 同義說法 | 精確名詞 |

- 例：Doc 1 `TSMC builds chips`、Doc 2 `Google builds AI`、Doc 3 `TSMC makes AI chips`；查 `tsmc ai` → `tsmc` → [1, 3]、`ai` → [2, 3]，交集 [3] {示意}
- 「反向搜尋」可能指 inverted index，也可能指 percolator（先存查詢、再拿新文件比對）；這次理解為前者，使用者未確認 {討論結論}
- 待查：中文沒有空格，analyzer（寫入時怎麼切詞）決定搜不搜得到；BM25 為預設、`semantic_text` 等版本細節要對照官方文件 {討論結論}{我的判斷}

## 在設計中怎麼用
- 查詢含代號、型號、人名時一定要有關鍵字這一路；兩路結果用 [[hybrid-search-rrf]] 合併。
- 漏掉文件時先判斷是「字不同」還是「意思接不到」，修法見 [[recall-improvement]]。

## 相關
- [[vector-index-ann]]：向量那一路的索引
- [[hybrid-search-rrf]]：兩路排名合併
- [[recall-improvement]]：字不同時的補法（alias、同義詞、ELSER）

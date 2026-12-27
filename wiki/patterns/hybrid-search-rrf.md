---
id: hybrid-search-rrf
title: Hybrid search 與 RRF（關鍵字 + 向量）
type: pattern
summary: 關鍵字排名與向量排名各算一次，用 RRF 只看名次合併，同時抓到精確名詞與同義說法
domains: [system-design]
sources: [raw/system-design/postgres-hub-hybrid-search-peer-spaced-repetition-pattern.md#業界經典範例, raw/system-design/postgres-hub-hybrid-search-peer-spaced-repetition-pattern.md#為什麼採用這些技術, raw/system-design/postgres-sag-alias-golden-eval-pattern.md#延伸一步, raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md#3, raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md#6, raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md#7, raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md#8]
evidence: [討論結論, 我的判斷, 示意]
related: [knowledge-retrieval-design, postgres-hub, contextual-chunk-index, rerank-strategies-x-hybrid-search-rrf, inverted-index-bm25, vector-index-ann, recall-improvement]
status: active
created: 2026-11-18
last_dreamed: 2026-12-27
review_count: 1
next_review: 2027-01-03
---
# Hybrid search 與 RRF（關鍵字 + 向量）

> 關鍵字排名與向量排名各算一次，用 RRF 只看名次合併，同時抓到精確名詞與同義說法

## 重點
- 向量找不到精確名詞（如 `SKIP LOCKED`），關鍵字找不到同義說法，所以兩條都跑 {討論結論}
- RRF 把每份排名換成 1/(k + 名次) 再加總，常用 k = 60 {討論結論}
- RRF 只用名次，不必把兩種分數調成同一尺度 {討論結論}
- Supabase Hybrid Search 在同一個 Postgres 用 `tsvector` 排名加 `pgvector` 排名再 RRF {討論結論}
- 完整 SAG 也是先用向量與 BM25 找 seed、再 join 展開，兩條排名用 RRF 合併 {我的判斷}

## 細節
- 範例（SQLite 模擬）：RRF 結果 `['outbox','rrf','minheap','jwt']` {討論結論}
- Weighted sum（`0.5 × keyword + 0.5 × vector`）未正規化時被數字大的一方主導（BM25 12.7 對 cosine 0.83）；正規化又對極端高分敏感。RRF 不用正規化、幾乎只調 k，代價是丟掉分數差距 {討論結論}{示意}
- 其他融合：min-max / z-score 正規化加權（Weaviate relative score fusion、Qdrant DBSF）、Borda count、CombSUM / CombMNZ、learning to rank {討論結論}
- RRF 的限制：獎勵兩條路都同意的文件；一條路排第 1、另一條路沒進前 N 的文件可能被擠掉（例：BM25 第 1 名含精確名詞的 X 排到最後）。這是設計不是 bug {討論結論}{示意}
- 保住單路強訊號：每條路取大候選池（前 50 到 100）、Weighted RRF、或不做 fusion 改用聯集去重再交 reranker {討論結論}
- Reranker（cross-encoder）把問題與一篇文件一起讀，能分辨「字像但沒回答問題」的文件；它只能重排候選，找不回沒進候選的文件 {討論結論}
- Embedding 要呼叫 API、寫入慢，先入 SKIP LOCKED queue 由 worker 非同步處理，失敗可重試，不卡住對話 {討論結論}

## 在設計中怎麼用
- 什麼情況用：知識庫同時有專有名詞、指令、程式名稱與自然語言描述。
- 怎麼用：做法 A：兩條路各取前 50 → RRF → reranker 排前 5 → LLM。做法 B：兩條路各取前 N → 聯集去重 → reranker 排前 5；聯集太大時中間加 RRF 縮到 30 到 50 篇。選哪個用 golden dataset 量，不用猜 {討論結論}
- 做法 A 的風險是偏好共識、漏掉單路強訊號；做法 B 全靠 reranker、判斷錯就沒有備援，延遲與成本較高 {討論結論}
- 代價：兩條索引都要維護；k 值影響前後名次的權重。

## 相關
- [[knowledge-retrieval-design]]：檢索總覽
- [[postgres-hub]]：兩條索引都放在 Postgres
- [[contextual-chunk-index]]：chunk 索引與問題索引用 RRF 融合
- [[rerank-strategies-x-hybrid-search-rrf]]：跨領域：兩階段檢索與 LLM rerank
- [[inverted-index-bm25]]：關鍵字那一路的索引
- [[vector-index-ann]]：向量那一路的索引
- [[recall-improvement]]：漏文件時的補法

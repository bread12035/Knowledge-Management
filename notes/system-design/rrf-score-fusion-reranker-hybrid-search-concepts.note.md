---
raw: raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md
raw_sha256: 82f06c0adfb20ede6e18ef11570040c580a9cb7684b5014763a18097b70965c0
source: system-design
title: RRF、Score Fusion 與 Reranker：Hybrid Search 的「合併」與「重排」
generated: 2026-12-06
---
# RRF、Score Fusion 與 Reranker：Hybrid Search 的「合併」與「重排」（note）

## 一句話
Hybrid search 的 keyword 與 vector 兩份排名要嘛用 score fusion（RRF 是其中一種，只看名次）合成一份，要嘛取聯集直接交給 cross-encoder reranker；reranker 是第二階段，只在小候選池內排準，選哪種組合用 golden dataset 量測決定。

## 主張
證據標記對照：原文是學習對話整理（2026-12-01），沒有證據標記，一律標 {討論結論}；文件代號 A、B、X 等排名與 reranker 分數是原文自稱「示意用的假數字」，標 {示意}。原文沒有使用者決定。

### §1 要解決的問題
- Keyword search（BM25）比對字面，找得到精確名詞（例如 `SKIP LOCKED`），找不到同義說法 {討論結論} (§1)
- Vector search 比對語意，找得到意思像的文字，找不到精確名詞 {討論結論} (§1)
- 兩條路的分數尺度不同（BM25 可能 12.7、cosine 可能 0.83），不能直接相加 {討論結論} (§1)

### §2 RRF（Reciprocal Rank Fusion）
- RRF 不看分數只看名次：每份排名中文件得 `1 / (k + 名次)`，各排名得分加總後排序；k 常用 60 {討論結論} (§2)
- RRF 例子：Keyword `A, B, C`、Vector `B, D, A`，k = 60 時輸出 `B, A, D, C`；兩條路都靠前者第一，只出現在一條路的文件保留但分數較低 {示意} (§2)
- 參考實作 `rrf(*rankings, k=60)` 約 5 行：對每份排名 `enumerate(r, 1)` 累加 `1/(k+pos)` 再依分數排序 {討論結論} (§2)

### §3 Weighted sum 與 RRF 的差別
- Weighted sum（如 `0.5 × keyword + 0.5 × vector`）未正規化時被數字大的一方主導：BM25 A=12.7、B=3.1 與 cosine B=0.83、A=0.78 相加得 A=6.74、B=1.97，A 勝只因 BM25 數字大 {示意} (§3)
- Weighted sum 必須先 normalization（如壓到 0 到 1），但正規化對極端高分敏感，一個離群值會把其他分數壓扁 {討論結論} (§3)
- Weighted sum 保留「差多少」、可細調，但對分數分布敏感、要調權重與正規化方式 {討論結論} (§3)
- RRF 不用正規化、幾乎只調 k、簡單穩定不怕尺度不同，代價是丟掉分數差距（大勝與小勝看起來一樣） {討論結論} (§3)

### §4 其他融合方法
- Normalized weighted sum（min-max 或 z-score）先正規化再加權；Weaviate 的 relative score fusion、Qdrant 的 DBSF 屬於這類 {討論結論} (§4)
- Borda count 和 RRF 一樣只看名次，但名次與得分是線性關係 {討論結論} (§4)
- CombSUM 把正規化分數相加；CombMNZ 再乘上「有幾條路找到它」 {討論結論} (§4)
- Learning to rank 用標註資料訓練模型學出融合方式，效果最好、成本最高 {討論結論} (§4)
- Reranker 不是合併方法，是第二階段重排 {討論結論} (§4)

### §5 Reranker（cross-encoder）
- Vector search 是 bi-encoder：問題與文件分開轉向量再比較，模型沒有一起讀過兩者，會漏細節 {討論結論} (§5)
- 陷阱：問「怎麼避免重複送達」，文件寫「重送時會產生重複訊息」，字像、向量近，但沒回答「怎麼避免」；RRF 只合併名次，不會改正這種錯 {討論結論} (§5)
- Cross-encoder reranker 把「問題 + 一篇文件」一起讀進模型輸出相關分數；每組都要跑一次所以慢 {討論結論} (§5)
- Reranker 只能重排候選，不能找回沒進候選的文件 {討論結論} (§5)
- 流程：hybrid search + RRF 快速取前 50 → reranker 逐一打分 → 取前 5 → 交給 LLM {討論結論} (§5)
- 不全部用 reranker：100 萬筆就要跑 100 萬次模型，太慢太貴；分工是先縮小範圍、再在小範圍內排準 {討論結論} (§5)

### §6 RRF 的限制：單一路強訊號可能被擠掉
- RRF 獎勵兩條路都同意的文件；某條路排第 1、另一條路沒進前 N 名的文件可能被擠掉，因為沒進前 N 的那條路給 0 分 {討論結論} (§6)
- 例子：BM25 `X, Q, P, S, R`、Vector `P, R, Q, S`，k = 60 取前 3 得 `P, Q, R`，BM25 第 1 名 X（可能含精確名詞）排最後 {示意} (§6)
- 這不是 bug 是設計：RRF 假設「兩條路都同意」比「一條路很肯定」可靠 {討論結論} (§6)
- 保住單路強訊號的三個做法：每條路取大候選池（前 50 或 100）、Weighted RRF 給較信任的路較高權重、不做 fusion 改用聯集再 rerank {討論結論} (§6)
- 被 RRF 擠出名單的文件 reranker 看不到，所以候選池要夠大 {討論結論} (§6)

### §7 聯集後 Rerank（不做 fusion）
- 聯集做法：BM25 與 Vector 各取前 N → 合併去重（dedupe）→ reranker 逐一打分 → 取前 5 交 LLM {討論結論} (§7)
- 可行原因：reranker 對每篇打的分數在同一把尺上，不需要 fusion，也不用調 k 或權重 {討論結論} (§7)
- 沿用 §6 例子，聯集 5 篇經 reranker 後前 3 為 `X, P, Q`，X 被救回，因為 reranker 看內容不看共識 {示意} (§7)
- 先 RRF 再 rerank：reranker 處理少、延遲與成本較低、要調 k 與權重，風險是偏好共識而漏掉單路強訊號 {討論結論} (§7)
- 聯集再 rerank：保留單路強訊號、reranker 最多處理 2N 篇、延遲與成本較高、只需調 N，風險是全靠 reranker、判斷錯就沒有備援 {討論結論} (§7)
- 聯集做法丟掉「兩條路都同意」這個有時有用的訊號 {討論結論} (§7)
- 折衷：聯集太大時先用 RRF 把 2N 篇縮到前 30 到 50 篇，再交給 reranker {討論結論} (§7)

### §8 實務組合
- 做法 A：Keyword + Vector → RRF 合併取前 50 → reranker 排前 5 → LLM {討論結論} (§8)
- 做法 B：Keyword + Vector → 聯集去重 → reranker 排前 5 → LLM；聯集太大時中間加一步 RRF {討論結論} (§8)
- 選哪個組合用 golden dataset 量測，不用猜 {討論結論} (§8)

### §9 下一步
- 下一步是學檢索品質指標（Recall@k、MRR）來證明做法 A、B 哪個較好，接到 structured-rag-golden-eval-hexagonal-pattern 的 golden dataset 做法 {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- wiki：hybrid-search-rrf（本文是它的延伸：weighted sum 對照、RRF 限制、reranker 與聯集做法）、knowledge-retrieval-design（檢索設計總覽）、golden-dataset、golden-regression-gate（用題庫量測做法 A/B）、contextual-chunk-index、reflection-qa（rerank 訓練與評測資料）、deterministic-over-llm、postgres-hub
- system-design raw：postgres-hub-hybrid-search-peer-spaced-repetition-pattern（可執行的 `rrf()`）、rag-methods-comparison、postgres-sag-alias-golden-eval-pattern、structured-rag-golden-eval-hexagonal-pattern（golden dataset 與 Recall@k、MRR）
- ai-new-tech 概念：rerank 的 pointwise / pairwise / listwise（rerank-pointwise-pairwise-listwise）、reflection QA 的 Q-Q 檢索與 rerank（reflection-qa-qq-retrieval-rerank-evaluator-plan）、contextual retrieval 的 BM25 + embedding 混合、ensemble 方法（ensemble-methods-bias-variance：融合多個排名器）、paired test 比較兩種檢索做法

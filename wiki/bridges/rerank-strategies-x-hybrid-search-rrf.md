---
id: rerank-strategies-x-hybrid-search-rrf
title: LLM rerank ↔ Hybrid search 的 fusion 與 cross-encoder
type: bridge
summary: 兩邊都是兩階段：便宜的方法先廣撈候選，貴的方法只在小池子裡排準；第二階段看不到第一階段丟掉的文件，所以第一階段要寬，丟棄要保守
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#2, raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#4, raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md#5, raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md#6, raw/system-design/rrf-score-fusion-reranker-hybrid-search-concepts.md#7]
evidence: [討論結論, 第三方, 我的判斷]
related: [rerank-strategies, hybrid-search-rrf, knowledge-retrieval-design, reflection-qa, golden-regression-gate]
status: active
created: 2026-12-06
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# LLM rerank ↔ Hybrid search 的 fusion 與 cross-encoder

> 兩邊都是兩階段：便宜的方法先廣撈候選，貴的方法只在小池子裡排準；第二階段看不到第一階段丟掉的文件，所以第一階段要寬，丟棄要保守

## 對照
| | AI new tech：[[rerank-strategies]] | System design：[[hybrid-search-rrf]] |
| --- | --- | --- |
| 解決的問題 | retriever 的 top N 不夠準，要用 LLM 重排 {討論結論} | 關鍵字與向量兩份排名要合併，bi-encoder 會漏細節 {討論結論} |
| 機制 | pointwise / pairwise / listwise；候選太多時分組淘汰或先修剪 {討論結論}{第三方} | RRF 或加權融合，或聯集去重後交 cross-encoder reranker {討論結論} |
| 代價 / 限制 | pairwise O(N²)；listwise 受 context 長度與順序影響；修剪丟錯救不回 {討論結論}{我的判斷} | reranker 每組都要跑一次；RRF 會擠掉只有一條路很強的文件 {討論結論} |

## 共同原理
- 分工：先縮小範圍，再在小範圍內排準。100 萬筆全部跑 reranker 太慢太貴；200 份全做 pairwise 要 19,900 次 {討論結論}
- 第二階段只能重排，不能找回沒進候選的文件：RRF 擠掉的、修剪丟掉的，reranker 都看不到 {討論結論}{我的判斷}
- 所以第一階段要寬（每條路取前 50 到 100），丟棄要保守（問「哪組明顯無關」、保留「都有用」選項）{討論結論}{我的判斷}
- 每一階段都要量自己的指標：第一階段看 recall@N（含修剪每輪的 recall），第二階段看 MRR / nDCG {討論結論}{我的判斷}

## 差異
- System design 的 cross-encoder 是 pointwise 的專用小模型，分數在同一把尺上，所以聯集後可以不做 fusion；LLM listwise 一次看整串，能互相比較，但受 context 長度限制 {討論結論}{第三方}
- RRF 偏好「兩條路都同意」的共識；reranker 看內容不看共識，能救回單路強訊號（例如含精確名詞的文件）{討論結論}
- AI 端的「先修剪」是用 LLM 判斷丟棄，錯誤會逐輪累積（每輪 95% 正確，10 輪後約 60%）；fusion 是確定性計算，不會隨機丟錯 {我的判斷}

## 在設計中怎麼用
- 預設：Keyword + Vector 各取前 50 到 100 → RRF 或聯集去重 → reranker 排前 5 → LLM。
- 候選很大、reranker 是 LLM listwise 時，才考慮加修剪或分組淘汰，並逐輪量 recall。
- 選哪種組合用 golden dataset 量，不用猜（[[golden-regression-gate]]、[[reflection-qa]]）。

## 相關
- [[rerank-strategies]]、[[hybrid-search-rrf]]：兩端的細節
- [[knowledge-retrieval-design]]：檢索設計總覽
- [[reflection-qa]]：分段量測的資料
- [[golden-regression-gate]]：用固定案例決定組合

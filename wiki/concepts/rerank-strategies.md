---
id: rerank-strategies
title: Rerank 的 pointwise、pairwise、listwise（Rerank strategies）
type: concept
summary: 三種 rerank 的差別是 LLM 一次看幾份文件（1、2、整串）：看越多越能互相比較，但 context 越長；同樣三種方式也用在 LLM-as-judge
domains: [ai-new-tech]
sources: [raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#1, raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#2, raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#3, raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#4, raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#5, raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md#7]
evidence: [第三方, 討論結論, 我的判斷, 示意]
related: [rerank-strategies-x-hybrid-search-rrf, two-layer-judge-check, grader-alignment, reflection-qa, knowledge-retrieval-design, recall-improvement]
status: active
created: 2026-12-06
last_dreamed: 2026-12-27
review_count: 1
next_review: 2027-01-03
---
# Rerank 的 pointwise、pairwise、listwise（Rerank strategies）

> 三種 rerank 的差別是 LLM 一次看幾份文件（1、2、整串）：看越多越能互相比較，但 context 越長；同樣三種方式也用在 LLM-as-judge

## 重點
- Rerank 是 retriever 取回 top N 之後，用更準的方法重排、取 top k {討論結論}
- Pointwise 一次看一份給分（常見實作是 cross-encoder），可平行、N 次呼叫；風險是不同文件的分數沒有共同尺度 {討論結論}
- Pairwise 一次比兩份；完整比較要 n(n−1)/2 次，200 份就是 19,900 次（已驗算）；效果最好、效率最低 {討論結論}{第三方}
- Listwise 一次把整串給 LLM 直接排序，約 1 次呼叫，被視為效果與效率的最佳折衷；挑戰是 context 長度與輸入順序會影響結果 {第三方}
- 同樣三種方式用在 judge：pairwise judge 通常和人更一致，但有 position bias，要交換順序各判一次（[[two-layer-judge-check]]）{討論結論}

## 細節
- 延伸方法 {第三方}：RankGPT（listwise + sliding window）、Setwise（一次給一小組問「哪份最相關」配合排序演算法）、TourRank（分組淘汰 + 點數制）、BracketRank（依 context 上限自動分組的淘汰賽）、Pre-filtering（rerank 前用 0 到 1 分濾掉會誤導 reranker 的段落）
- 論文多數只讀到搜尋摘要；Bradley-Terry / Elo 把 pairwise 轉排名、各方法實測成本延遲還沒涵蓋 {討論結論}

**未驗證的設計想法：rerank 前先修剪候選** {我的判斷}
- 做法：取較大的 top N（例 200），embedding 分成兩群、Agent 丟掉明顯無關的一群，重複 2 到 3 輪剩 25 到 50 份，再用 listwise 取 top 5 {示意}
- 問「哪一組明顯無關」比問「哪一組是答案」安全，並保留「兩組都有用」選項
- 丟錯組救不回來：每輪 95% 正確，10 輪後約剩 60%（已驗算）；要用每輪的 recall@N 量安全度
- 分組要用分群或 metadata，不能隨機切；需要多份文件才能回答的題目不適合
- 只有 reranker 是 LLM listwise、N 超出 context 時才有用；cross-encoder 直接 rerank 200 份可能就夠
- 截至 2026-11-28 沒找到相同組合的論文；最接近的是 TourRank 與 Pre-filtering {討論結論}

## 在設計中怎麼用
- 候選少、要穩定排序 → listwise；候選多、要平行與低延遲 → pointwise cross-encoder；只在少數關鍵比較上用 pairwise。
- 選哪種用分段指標量（rerank 的 MRR、nDCG，見 [[reflection-qa]]）。

## 相關
- [[rerank-strategies-x-hybrid-search-rrf]]：跨領域：兩階段檢索與 fusion
- [[two-layer-judge-check]]：pointwise 與 pairwise 合用在 judge
- [[grader-alignment]]：judge 的偏差
- [[reflection-qa]]：rerank 的訓練與評測資料
- [[knowledge-retrieval-design]]：檢索設計總覽
- [[recall-improvement]]：rerank 之前先確保候選有進來

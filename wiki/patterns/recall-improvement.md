---
id: recall-improvement
title: 檢索漏文件時怎麼補（Recall improvement）
type: pattern
summary: 漏掉文件只有兩種洞：index 沒記下來，或記了但說法接不到；先量 Recall@k 診斷，再由便宜到貴選「更完整」（alias、同義詞、上下文前綴）或「多入口」（多 analyzer、多向量），最後才換 model 或 fine-tune
domains: [system-design]
sources: [raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#為什麼需要它（why）, raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#方法總表（what）, raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#怎麼運作（how）, raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#決定與規則, raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#容易搞錯, raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#來源]
evidence: [討論結論, 官方文件, 我的判斷, 示意]
related: [hybrid-search-rrf, inverted-index-bm25, vector-index-ann, contextual-chunk-index, knowledge-retrieval-design, ontology-knowledge-graph, component-level-evals-x-recall-improvement]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 檢索漏文件時怎麼補（Recall improvement）

> 漏掉文件只有兩種洞：index 沒記下來，或記了但說法接不到；先量 Recall@k 診斷，再由便宜到貴選「更完整」（alias、同義詞、上下文前綴）或「多入口」（多 analyzer、多向量），最後才換 model 或 fine-tune

## 重點
- Sparse 用字比對，字不同就漏；dense 用意思比對，細節被向量抹平或 model 不認識領域詞就漏；兩者漏的地方不同，所以 hybrid 能互補 {討論結論}
- 兩個槓桿：「更完整」把文件裡有的資訊補進 index；「多入口」把同一份內容用多種方式再建 index {討論結論}
- 建議順序（未實測）：先量命中率 → 便宜的「更完整」→「多入口」→ 最後才換 model 或 fine-tune；embedding 的改進順序是改餵進去的內容 → 換 model → fine-tune {討論結論}
- 換 BM25 以外的評分公式（DFR、LM Dirichlet 等）只改排序、仍只比對字，補不了同義詞 {官方文件}{討論結論}
- 換 model 前先確認問題在 model：chunk 太大把細節抹平時，換 model 沒用；換了之後文件與查詢都要用新 model 全部重算 {討論結論}

## 細節
| | 更完整 | 多入口 |
| --- | --- | --- |
| Sparse | alias、同義詞、中文 analyzer、補關鍵字（代價低；同義詞太寬會有雜訊）| 同欄位多種 analyzer、多欄位 |
| Dense | 調 chunk 大小並加上下文前綴（標題、章節、日期；[[contextual-chunk-index]]）| 原文、摘要、「能回答的問題」各建向量（儲存與 embedding 成本高）|

- 例：文件寫「台積電 3 奈米量產」、查「TSMC 3nm」會漏；寫入時加 alias `台積電 = TSMC = 2330` 與同義詞 `3 奈米 = 3nm` 後命中 {示意}
- Learned sparse（ELSER）：用模型把內容展開成帶權重的詞（學出來的關聯、不是同義詞），存進 `sparse_vector`、底層仍是反向索引；寫入與查詢都要跑 model、需要授權；中文支援未查 {官方文件}{我的判斷}
- 跨文件拼起來的 multi-hop 問題要靠連結（Graph、LLM wiki、SAG）：寫入時抽 entity、查詢沿 entity 走；同一個東西多種寫法時連結會斷（[[ontology-knowledge-graph]]）{討論結論}{我的判斷}
- 固定 chunk 結構有效的不是形狀一致，而是統一用詞、補上下文、一塊一個主題；要用 Recall@k 比較「原文 / 原文 + 前綴 / 固定結構」，固定結構沒贏前綴就不做；原文都要留著當最後證據 {我的判斷}{討論結論}

## 在設計中怎麼用
- 先用 golden queries 量 Recall@k，把漏掉的文件分成「字不同」「意思接不到」「要跨文件」三類再選方法 {討論結論}
- 預設先做 alias 與上下文前綴：便宜、不用換 model。
- 本頁只到 search 階段；排序與 rerank 見 [[hybrid-search-rrf]]、[[knowledge-retrieval-design]]。

## 未解與衝突
- 實際資料的 Recall@k 還沒量，不知道漏的是哪一種洞；entity resolution 還沒討論 {討論結論}

## 相關
- [[hybrid-search-rrf]]：兩路合併
- [[inverted-index-bm25]]：sparse 那一路
- [[vector-index-ann]]：dense 那一路與近似的漏抓
- [[contextual-chunk-index]]：上下文前綴的做法
- [[knowledge-retrieval-design]]：整體檢索設計
- [[ontology-knowledge-graph]]：entity 與連結
- [[component-level-evals-x-recall-improvement]]：跨領域：先診斷再修

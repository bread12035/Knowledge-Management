---
id: contextual-chunk-index
title: Chunk 補 context 與常問問題（Contextual chunk index）
type: pattern
summary: 每個 chunk 附上 context（解決文件側失去上下文）與常問問題（解決問句對陳述句的落差），兩者可疊加；先補 context 再產生問題，用多向量或分開索引起步以便消融
domains: [ai-new-tech]
sources: [raw/ai-new-tech/contextualize-faq-index-plan.md#1, raw/ai-new-tech/contextualize-faq-index-plan.md#2, raw/ai-new-tech/contextualize-faq-index-plan.md#3, raw/ai-new-tech/contextualize-faq-index-plan.md#4, raw/ai-new-tech/contextualize-faq-index-plan.md#5, raw/ai-new-tech/contextualize-faq-index-plan.md#6, raw/ai-new-tech/contextualize-faq-index-plan.md#7]
evidence: [討論結論, 我的判斷]
related: [reflection-qa, hybrid-search-rrf, knowledge-retrieval-design, golden-dataset, injected-context-x-cache-invalidation, dimension-reduction, recall-improvement]
status: active
created: 2026-11-29
last_dreamed: 2026-12-20
review_count: 1
next_review: 2026-12-27
---
# Chunk 補 context 與常問問題（Contextual chunk index）

> 每個 chunk 附上 context（解決文件側失去上下文）與常問問題（解決問句對陳述句的落差），兩者可疊加；先補 context 再產生問題，用多向量或分開索引起步以便消融

## 重點
- 狀態：設計方案，尚未實作（2026-11-27）{討論結論}
- Context 解決文件側：chunk 切出後不知道「它」指誰、屬於哪份文件哪一節 {討論結論}
- 常問問題解決查詢側：使用者問的是問句、chunk 是陳述句，形式對不上 {討論結論}
- 順序：先用整份文件補 context，再根據「context + chunk」產生問題；context 幫 generator 解開代名詞，問題才能獨立理解 {我的判斷}
- 附在索引上的問題不能再當測試題，測試題要另外生成，否則洩漏 {討論結論}

## 細節
**證據（都要自己再量）** {討論結論}：
- Anthropic 的 contextual retrieval 號稱錯誤 chunk 檢索率最多降 67%：Anthropic 自己的說法，經 QuOTE 轉述，未獨立驗證
- arXiv 2508.09755（GPT-4o、2Wiki，F1）：只用文件 38.95、只用生成問題 67.29、兩者並用 69.19；並用每列最高，但比只用問題通常只高不到 2 分

**流程** {討論結論}：切 chunk → 補 context → 產生問題 → 驗證問題（丟掉代名詞不清或沒有根據的）→ 建索引。欄位：`chunk_id`（例 `doc1#c3`）、`doc_id`、`context`、`chunk_text`、`questions`。

**三種索引方式** {討論結論}：
| 方式 | 做法 | 優點 | 代價 |
| --- | --- | --- | --- |
| 1 單一文字 | context + chunk + 問題一個向量 | 最簡單 | 問題的訊號被稀釋 |
| 2 多向量 | 每個問題與「context + chunk」各一個向量，指向同一 `chunk_id`，取最高分去重 | Q-Q 比對最準、可分開量測 | 索引變大、要去重 |
| 3 分開索引 | chunk 索引與問題索引各一個，BM25 或 RRF 融合（[[hybrid-search-rrf]]） | 好做消融、好調權重 | 流程較複雜 |

**風險** {討論結論}：
- 索引膨脹：每個 chunk 平均約 11.5 到 12.2 個問題
- 生成問題可能引入雜訊（Doc2Query 後續研究）；對策是驗證步驟
- 數字或公式型 chunk 常產不出問題，要保留 chunk 本身的向量當後備；表格多的文件要注意
- context 依賴整份文件：文件改了，同一份文件所有 chunk 的 context 與問題都要重產 {我的判斷}

## 在設計中怎麼用
- 建議從方式 2 或 3 起步，因為能分別量各欄位的貢獻 {我的判斷}
- 消融四組：只有 chunk、+ context、+ 問題、+ 兩者；最後一組再比三種索引方式；指標 recall@k、MRR、端到端答案正確率 {討論結論}
- 文件更新時，把同一 `doc_id` 的衍生欄位整批重產，不只改單一 chunk（[[injected-context-x-cache-invalidation]] 的「衍生資料整批失效」）{我的判斷}
- 代價：生成成本、索引變大、多一個驗證步驟。

## 未解與衝突
- 待辦：每個 chunk 產生幾個問題（參考約 10 個）、驗證與過濾規則、消融的指標與測試題、表格或數字型 chunk 的後備策略 {討論結論}

## 相關
- [[reflection-qa]]：問題的產生方式與防洩漏
- [[hybrid-search-rrf]]：分開索引的融合
- [[knowledge-retrieval-design]]：檢索設計總覽
- [[golden-dataset]]：測試題要和索引分開
- [[injected-context-x-cache-invalidation]]：跨領域：衍生資料的失效
- [[dimension-reduction]]：同一批向量若要降維，文件與 query 要用同一個 PCA
- [[recall-improvement]]：上下文前綴是「更完整」的一種

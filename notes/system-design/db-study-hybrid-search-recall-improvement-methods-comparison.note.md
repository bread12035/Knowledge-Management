---
raw: raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md
raw_sha256: 850e14e5d85d513d7ac6d6f263a1bd937515af5fb00b1eef05b1973742509f81
source: system-design
title: 提高命中率的方法提案（hybrid search：dense + sparse，不含 rerank）
generated: 2026-12-27
---
# 提高命中率的方法提案（hybrid search：dense + sparse，不含 rerank）（note）

## 一句話
漏掉文件只有兩種洞：index 沒記下來，或記了但說法接不到；先量 Recall@k 診斷是哪一種，再依成本由低到高選「更完整」或「多入口」的方法，最後才換 model 或 fine-tune。

## 主張
證據標記對照：原文是 2026-12-16 hybrid search 討論的學習筆記。原文自己的標記 `[建議]` 與無標記內容標 {討論結論}，並在主張中保留「未實測」；原文明寫「推理，未實測」者標 {我的判斷}；`[已查證]` 附 Elastic 官方文件者標 {官方文件}；`[未查證]` 標 {我的判斷}；`[待決]` 標 {討論結論} 並寫明未定；台積電 / TSMC / X 公司等例子是教學示意，標 {示意}。原文明寫「這次討論沒有使用者做出的設計決定」，故不標 {使用者決定}。

### 為什麼需要它（why）
- 命中率（recall）指該找到的文件有沒有進候選名單 {討論結論} (why)
- Sparse 用「字」比對，字不同就漏 {討論結論} (why)
- Dense 用「意思」比對，細節被向量抹平或 model 不認識領域詞就漏 {討論結論} (why)
- Sparse 與 dense 漏的地方不同，所以 hybrid 能互補 {討論結論} (why)
- 本篇範圍只到 search 階段，rerank 在另一篇 rrf-score-fusion-reranker-hybrid-search-concepts {討論結論} (why)

### 方法總表（what）
- 提高命中率有兩個槓桿：「更完整」是把文件裡有的資訊補進 index；「多入口」是同一份內容用多種方式再建 index {討論結論} (what)
- Sparse 更完整：alias、同義詞、中文 analyzer、補關鍵字，解決字不同，代價低，但同義詞太寬會有雜訊；原文標建議 {討論結論} (what 總表)
- Sparse 多入口：同欄位多種 analyzer、多欄位，解決字不同，代價低；原文標建議 {討論結論} (what 總表)
- Sparse 可換評分公式（DFR、IB、LM Dirichlet、boolean、scripted），選項確實存在，但只改排序、仍只比對字、不補同義 {官方文件} (what 總表)
- 換評分公式對命中率的效果沒測 {討論結論} (what 總表)
- Learned sparse（ELSER）用模型把內容展開成帶權重的詞，解決字不同；代價是寫入與查詢都要跑 model，且要授權 {官方文件} (what 總表)
- ELSER 的中文支援未查證 {我的判斷} (what 總表)
- Dense：調 chunk 大小並加上下文前綴（標題、章節、日期），解決細節被抹平，代價低到中、要重算向量；原文標建議 {討論結論} (what 總表)
- Dense 多向量：原文、摘要（L0）、「能回答的問題」各建向量，解決問句和原文形式不同，代價高（儲存與 embedding 成本）；原文標建議 {討論結論} (what 總表)
- Dense 調大 `k` 與 `num_candidates` 可減少近似搜尋的漏抓，代價是變慢；效果未查證 {我的判斷} (what 總表)
- Dense 換更強或更合適的 model，解決 model 不認識領域詞，代價是全部重算；原文標建議 {討論結論} (what 總表)
- Dense fine-tune embedding model 更貼合領域，代價是要標註資料、全部重算、可能變差；原文標建議 {討論結論} (what 總表)
- 固定 chunk 結構可解決形式落差與一塊多主題，代價是資訊遺失與 LLM 改寫成本；是推理，未實測 {我的判斷} (what 總表)
- Link 類方法（Graph、LLM wiki、SAG）解決要跨文件拼起來的 multi-hop 問題，代價是寫入時 LLM 抽取、entity 要合併；未查證 {我的判斷} (what 總表)

### 怎麼運作（how）
- Sparse 補 alias：文件寫「台積電 3 奈米量產」、查詢「TSMC 3nm」會漏；寫入時加 alias `台積電 = TSMC = 2330`、同義詞 `3 奈米 = 3nm` 後，index 出現 `tsmc → [1]`、`3nm → [1]` 而命中 {示意} (how 例 1)
- ELSER 把文件展開成「詞：權重」，展開的詞是學出來的關聯、不是同義詞 {官方文件} (how 例 2)
- ELSER 的結果存進 `sparse_vector` 欄位，底層仍用反向索引；查詢也會被展開，兩邊有共同的詞就命中 {官方文件} (how 例 2)
- ELSER 例：文件「TSMC mass produces 3nm chips」，查詢「foundry」，BM25 漏、ELSER 展開後命中 {示意} (how 例 2)
- 連結搜尋：寫入時抽出 entity，把提到同一 entity 的文件連起來；查詢時先找到起點文件，再沿 entity 走到與問題不像、dense 與 sparse 都找不到的文件 {討論結論} (how 例 3)
- 連結例：Doc 1「TSMC 的光阻由 X 公司供應」、Doc 2「X 公司 Q3 營收成長 12%」，問「供應 TSMC 光阻的公司財報如何」需經 `X 公司` 從 Doc 1 走到 Doc 2 {示意} (how 例 3)

### 決定與規則
- 這次討論沒有使用者設計決定；本節全是 Claude 的建議，尚未實測 {討論結論} (決定與規則)
- 建議順序：先量命中率 → 做便宜的「更完整」→ 再做「多入口」→ 最後才換 model 或 fine-tune；未實測 {討論結論} (決定與規則)
- 建議 embedding 改進順序：改餵進去的內容 → 換 model → fine-tune；未實測 {討論結論} (決定與規則)
- 建議驗證固定 chunk 結構：比較 A 原文、B 原文加上下文前綴、C 固定結構的 Recall@k，C 沒贏 B 就不做 {討論結論} (決定與規則)
- 建議不論用哪種 chunk，原文都留著當最後的證據，對應 rag-methods-comparison 的 L0/L1/L2 {討論結論} (決定與規則)
- 連結搜尋在 Elasticsearch 的最簡單做法：把 entity 存成欄位，找到起點後用起點的 entity 再查一次；未查證 {我的判斷} (決定與規則)

### 容易搞錯
- DFR、LM Dirichlet 等其他統計公式只比對字、不能補同義詞；要補同義要用 alias、同義詞或 learned sparse {討論結論} (容易搞錯)
- 換 model 或 fine-tune 後舊向量不能混用：新舊向量空間不同，文件與查詢都要用同一個 model、全部重算 {討論結論} (容易搞錯)
- 固定 chunk 結構有效的不是「形狀一致」，而是統一用詞、補上下文、一塊一個主題三件事；推理，未實測 {我的判斷} (容易搞錯)
- 模板太長可能稀釋向量：每個 chunk 的共同欄位名會佔掉向量的一部分；未查證 {我的判斷} (容易搞錯)
- Fine-tune 資料少或品質差會變差；有些託管的 embedding API 不開放 fine-tune {討論結論} (容易搞錯)
- 換 model 前先確認問題在 model：chunk 太大把細節抹平時，換 model 沒用 {討論結論} (容易搞錯)
- 連結靠 entity：同一個東西有多種寫法（台積電、TSMC、2330）時連結會斷 {討論結論} (容易搞錯)

### 待決與下一步
- 未定：實際資料的 Recall@k 還沒量，不知道漏的是哪一種洞 {討論結論} (待決)
- 未定：ELSER 支援哪些語言（尤其中文）、需要哪個授權等級；早期官方說明提到的是英文 {討論結論} (待決)
- 未定：entity resolution（把多種寫法合併成同一個 entity）還沒討論 {討論結論} (待決)
- 除標為已查證的項目外，原文其餘內容憑既有知識、沒有上網查 {討論結論} (待決)
- 下一步是 Recall@k 與 golden dataset（怎麼量命中率），可接 structured-rag-golden-eval-hexagonal-pattern {討論結論} (下一步)

### 來源
- 已查證項目的依據是 Elastic 官方文件：Similarity settings、ELSER、Sparse vector，以及 Elastic Search Labs 2023-05 的 ELSER 發表文 {官方文件} (來源)

## 變更
- （首次產生）

## 候選連結
- wiki：hybrid-search-rrf（dense + sparse 互補的融合層，本篇是融合前的 recall 改善）、rerank-strategies 與 rerank-strategies-x-hybrid-search-rrf（本篇明確排除的 rerank 階段）、contextual-chunk-index（chunk 加上下文前綴、多入口 index）、knowledge-retrieval-design（topic：摘要層找、原文當證據，對應 L0/L1/L2）、golden-dataset 與 golden-regression-gate（下一步：用 golden dataset 量 Recall@k）、ontology-knowledge-graph 與 ontology-guided-query（link 類方法、entity 連結 multi-hop）、llm-wiki 與 llm-wiki-x-knowledge-retrieval-design（原文把 LLM wiki 列為 link 類方法）、retrieval-sufficiency-evaluator（判斷檢索結果是否足夠）、error-analysis-loop（先診斷是哪一種洞再改）
- system-design raw：db-study-elasticsearch-inverted-index-bm25-vector-search-concepts、rrf-score-fusion-reranker-hybrid-search-concepts、rag-methods-comparison、structured-rag-golden-eval-hexagonal-pattern、postgres-sag-alias-golden-eval-pattern（alias 與 golden eval）
- ai-new-tech 概念：agent memory 的 notes / wiki 分層（摘要層找、原文層當證據）、dimension-reduction（向量把細節抹平的原理）、ai-evaluation 的先量再改、memory-salience（index 要記下哪些資訊）

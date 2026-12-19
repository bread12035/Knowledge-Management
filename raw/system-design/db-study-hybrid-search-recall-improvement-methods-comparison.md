---
source_project: system design & code style
source_file: claude/db-study-hybrid-search-recall-improvement-methods-comparison.md
title: 提高命中率的方法提案（hybrid search：dense + sparse，不含 rerank）
first_exported: 2026-12-20
updated: 2026-12-20
---
---
name: db-study-hybrid-search-recall-improvement-methods-comparison
aliases: [提高命中率, recall 提升方法, hybrid search recall, dense sparse 命中率, 多入口 index, 更完整 index, learned sparse, ELSER, 固定 chunk 結構, hybrid-search-recall-improvement-methods-comparison]
date: 2026-12-16
updated: [2026-12-16 檔名加上 db-study- 前綴]
sources: [Hybrid search 提高命中率方法討論, 2026-12-16]
related: [[db-study-elasticsearch-inverted-index-bm25-vector-search-concepts]] [[rrf-score-fusion-reranker-hybrid-search-concepts]] [[rag-methods-comparison]] [[structured-rag-golden-eval-hexagonal-pattern]] [[postgres-sag-alias-golden-eval-pattern]]
---

# 提高命中率的方法提案（hybrid search：dense + sparse，不含 rerank）

## 一句話版本

漏掉文件有兩種洞：index 沒記下來，或記了但說法接不到。先診斷是哪一種，再選方法。先量，再改。

## 為什麼需要它（why）

- **命中率（recall）**：該找到的文件，有沒有進候選名單。
- Sparse 用「字」比對。字不同就漏。
- Dense 用「意思」比對。細節被向量抹平，或 model 不認識領域詞，就漏。
- 兩邊漏的地方不同，所以 hybrid 能互補。
- 範圍：只講 search 階段。Rerank 見 [[rrf-score-fusion-reranker-hybrid-search-concepts]]。

## 方法總表（what）

兩個槓桿：
- **更完整**：文件裡有的資訊，補進 index。
- **多入口**：同一份內容，用多種方式再建 index。

| 方向 | 方法 | 解決什麼 | 代價 | 狀態 |
|---|---|---|---|---|
| Sparse | 更完整：alias、同義詞、中文 analyzer、補關鍵字 | 字不同 | 低。同義詞太寬會有雜訊 | `[建議]` |
| Sparse | 多入口：同欄位多種 analyzer、多欄位 | 字不同 | 低 | `[建議]` |
| Sparse | 換評分公式：DFR、IB、LM Dirichlet、boolean、scripted | 排序不同，但仍只比對字，不補同義 | 低 | `[已查證]` 選項存在，效果沒測 |
| Sparse | Learned sparse（ELSER）：模型把內容展開成帶權重的詞 | 字不同 | 寫入與查詢都要跑 model，要授權 | `[已查證]` 機制；中文支援 `[未查證]` |
| Dense | chunk 大小與上下文前綴（標題、章節、日期） | 細節被抹平 | 低到中，要重算向量 | `[建議]` |
| Dense | 多向量：原文、摘要（L0）、「能回答的問題」 | 問句和原文形式不同 | 高，儲存與 embedding 成本 | `[建議]` |
| Dense | `k` 與 `num_candidates` 調大 | 近似搜尋會漏 | 變慢 | `[建議]` `[未查證]` |
| Dense | 換更強或更合適的 model | model 不認識領域詞 | 全部重算 | `[建議]` |
| Dense | Fine-tune embedding model | 同上，更貼合領域 | 要標註資料、全部重算、可能變差 | `[建議]` |
| Dense | 固定 chunk 結構 | 形式落差、一塊多主題 | 資訊遺失、LLM 改寫成本 | `[建議]` 推理，未實測 |
| Link | Graph、LLM wiki、SAG | 要跨文件拼起來的問題（multi-hop） | 寫入時 LLM 抽取，entity 要合併 | `[未查證]` |

## 怎麼運作（how）

**例 1：Sparse 補 alias**
- 文件：`台積電 3 奈米量產`。查詢：`TSMC 3nm`。反向索引沒有這兩個詞，漏。
- 寫入時加 alias `台積電 = TSMC = 2330`、同義詞 `3 奈米 = 3nm`。
- 補完後，index 有 `tsmc → [1]`、`3nm → [1]`。命中。

**例 2：Learned sparse（ELSER）**
- 文件：`TSMC mass produces 3nm chips`。查詢：`foundry`。BM25 沒有這個詞，漏。
- Step 1：model 把文件展開成「詞：權重」。展開的詞是學出來的關聯，不是同義詞。
- Step 2：存進 `sparse_vector` 欄位，底層仍用反向索引。
- Step 3：查詢也被展開。兩邊有共同的詞，所以命中。

**例 3：靠連結（link）**
- Doc 1：`TSMC 的光阻由 X 公司供應`。Doc 2：`X 公司 Q3 營收成長 12%`。
- 問題：「供應 TSMC 光阻的公司，財報怎麼樣？」Doc 2 和問題不像，dense 與 sparse 都找不到。
- 寫入時抽出 entity：`X 公司` 連到 Doc 1 和 Doc 2。
- 查詢：先找到 Doc 1 當起點，再沿 `X 公司` 走到 Doc 2。

## 決定與規則

這次討論沒有使用者做出的設計決定。以下全是 Claude 的建議，尚未實測。

- `[建議]` 順序：先量命中率 → 做便宜的「更完整」→ 再做「多入口」→ 最後才換 model 或 fine-tune。
- `[建議]` Embedding 改進順序：改餵進去的內容 → 換 model → fine-tune。
- `[建議]` 驗證固定 chunk 結構：比較 A 原文、B 原文加上下文前綴、C 固定結構，量 Recall@k。C 沒贏 B，就不做。
- `[建議]` 不論用哪種 chunk，原文都留著當最後的證據。這對應 [[rag-methods-comparison]] 的 L0/L1/L2。
- `[建議]` 連結搜尋在 ES 的最簡單做法：把 entity 存成欄位，找到起點後，用起點的 entity 再查一次。`[未查證]`

## 容易搞錯

- **其他統計公式不能補同義詞。** DFR、LM Dirichlet 等只比對字。要補同義，要用 alias、同義詞或 learned sparse。
- **換 model 或 fine-tune 後，舊向量不能混用。** 新舊 model 的向量空間不同。文件和查詢都要用同一個 model，全部重算。
- **固定 chunk 結構的功勞，不是「形狀一致」。** 有效的是三件事：統一用詞、補上下文、一塊一個主題。這是推理，未實測。
- **模板太長可能稀釋向量。** 每個 chunk 的共同欄位名會佔掉向量的一部分。`[未查證]`
- **Fine-tune 資料少或品質差，會變差。** 有些託管的 embedding API 不開放 fine-tune。
- **先確認問題在 model。** chunk 太大把細節抹平時，換 model 沒用。
- **連結靠 entity。** 同一個東西有多種寫法（台積電、TSMC、2330），連結會斷。

## 待決與下一步

- `[待決]` 實際資料的 Recall@k 還沒量。不知道漏的是哪一種洞。
- `[待決]` ELSER 支援哪些語言（尤其中文）、需要哪個授權等級。早期的官方說明提到的是英文。
- `[待決]` entity resolution（把多種寫法合併成同一個 entity）還沒教。
- `[未查證]` 除了「已查證」標記的項目，其餘內容憑既有知識，沒有上網查。
- 下一步：Recall@k 與 golden dataset，也就是怎麼量命中率。可接 [[structured-rag-golden-eval-hexagonal-pattern]]。

## 來源

- Elastic：Similarity settings：https://www.elastic.co/docs/reference/elasticsearch/index-settings/similarity
- Elastic：ELSER：https://www.elastic.co/docs/explore-analyze/machine-learning/nlp/ml-nlp-elser
- Elastic：Sparse vector：https://www.elastic.co/docs/solutions/search/vector/sparse-vector
- Elastic Search Labs：ELSER 發表（2023-05）：https://www.elastic.co/search-labs/blog/may-2023-launch-sparse-encoder-ai-model

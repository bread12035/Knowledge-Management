---
id: reflection-qa
title: Reflection QA 當檢索資料資產（Reflection QA）
type: concept
summary: 把文件改寫成可獨立理解的 QA，同時當 Q-Q 檢索索引、rerank 訓練與評測資料、evaluator 測試題；關鍵是每題記下 gold chunk，並把索引集與測試集分開
domains: [ai-new-tech]
sources: [raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#1, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#2, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#3, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#4, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#5, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#6, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#7, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#8]
evidence: [討論結論, 我的判斷]
related: [contextual-chunk-index, retrieval-sufficiency-evaluator, golden-dataset, knowledge-retrieval-design, ai-evaluation, rerank-strategies, component-level-evals]
status: active
created: 2026-11-29
last_dreamed: 2026-12-13
review_count: 1
next_review: 2026-12-20
---
# Reflection QA 當檢索資料資產（Reflection QA）

> 把文件改寫成可獨立理解的 QA，同時當 Q-Q 檢索索引、rerank 訓練與評測資料、evaluator 測試題；關鍵是每題記下 gold chunk，並把索引集與測試集分開

## 重點
- 狀態：設計方案，尚未實作（2026-11-27）{討論結論}
- 來源是 MeMo（Memory as a Model）：Generator 把文件改寫成 reflection QA、小型 Memory model 用 QA 做 SFT、Executive model 多輪詢問；本方案只用「產生 QA」那一半，不訓練 {討論結論}
- MeMo 的 baseline 都對原始文件檢索，沒有「對 reflection QA 做 RAG」的對照組，所以分不出優勢來自「改寫成 QA」還是「訓練進權重」{討論結論}
- 同一批 QA 服務三個用途：Q-Q 檢索（索引存問題，命中回答案與 chunk 指標）、rerank（gold chunk 是正樣本）、evaluator（給完整證據該判「夠」、拿掉一份該判「不夠」）{討論結論}{我的判斷}
- 每題都要記 gold chunk；MeMo 刻意不加文件 ID，要做評測就得補回去 {討論結論}
- 洩漏：同一批 QA 同時當索引與測試，Q-Q 幾乎必中、分數是假的；索引 QA 與測試 QA 要分開生成（換 prompt、換模型）或留一批文件不進索引 {討論結論}

## 細節
**五步產生 QA 與題型** {討論結論}：抽取事實（單一事實、推論）→ 合併（多事實題）→ 驗證與改寫（品質關卡：可獨立理解、沒有代名詞）→ 浮出實體（描述屬性、答案是名字）→ 跨文件綜合（gold 是一組 chunk，看整組是否都撈到）。

**單筆欄位** {討論結論}：`qid`、`question`、`answer`、`type`（direct / indirect / multi_fact / entity / cross_doc）、`gold_chunks`（例 `doc1#c3`）、`evidence_spans`、`verified`、`split`（index / test）。

**MeMo 論文數字**（準確度 %，Executive 為 Qwen2.5-32B / Gemini-3-Flash）{討論結論}：NarrativeQA 上 MeMo 26.85 / 53.58、HippoRAG2 21.39 / 23.21、完美檢索 51.42 / 60.41。優勢在整合全文的 synthesis 題，lookup 題差距很小。成本：生成約 240 H200 GPU 小時、訓練 14B 約 180 小時。

**分段量測** {討論結論}：檢索 recall@k、rerank MRR / nDCG、evaluator 判斷準確率、端到端答案正確率；哪段掉分就改哪段。

**風險** {討論結論}：
- 第 3 步只檢查題目能否獨立理解，不檢查答案真偽；要另加一步用原 chunk 檢查有根據 {我的判斷}
- 企業文件重複多，只標一個 gold chunk 會漏標；參考 RARE 拆成原子事實追蹤冗餘
- 合成題不等於真實問題：用合成題擴大覆蓋，再用幾十題真實問題校準
- 跨文件綜合的成本 O(k·C²·Q²)，群組不要切太大

## 在設計中怎麼用
- 驗證實驗：A 對原文 chunk 做 RAG、B 對 reflection QA 做 RAG、C MeMo。B 贏 A 但輸 C → 訓練進權重有價值；B 已接近 C → 不值得付訓練成本 {討論結論}
- 和 [[contextual-chunk-index]] 合用：先為 chunk 補 context，再產生問題。
- 代價：生成與驗證成本；索引膨脹；要維護兩份不重疊的 QA。

## 未解與衝突
- 待辦：索引 QA 與測試 QA 的切分規則、MeMo 的三階段推論協議、答案真偽檢查、幾十題真實問題的校準集 {討論結論}

## 相關
- [[contextual-chunk-index]]：同一套索引的另一半（context + 問題）
- [[retrieval-sufficiency-evaluator]]：QA 答案當 evaluator 的預期事實
- [[golden-dataset]]：防洩漏與 held-out
- [[knowledge-retrieval-design]]：檢索設計總覽
- [[ai-evaluation]]：分段量測的位置
- [[rerank-strategies]]：rerank 的方式與 gold chunk 評測
- [[component-level-evals]]：分段量測的一般做法

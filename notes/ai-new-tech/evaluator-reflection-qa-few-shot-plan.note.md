---
raw: raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md
raw_sha256: 60737fc49077fa095ad4b3697ef5965bd59a2dbb9fa070f530f43352feb01721
source: ai-new-tech
title: Evaluator 用 reflection QA 加真實問題做 few-shot 方案
generated: 2026-11-29
---
# Evaluator 用 reflection QA 加真實問題做 few-shot 方案（note）

## 一句話
把真實常見問題用 Q-Q 比對到 reflection QA，借它的答案當預期事實，組成「夠 / 不夠」的 evaluator 案例，人工抽驗後依相似度動態放進 evaluator prompt；狀態是設計方案，尚未實作。

## 主張
原文證據標記對應：「（推論）」→ {我的判斷}；引用論文 → {原文}；引用產品文件（Databricks、LangChain、LangSmith）→ {官方文件}；其餘方案內容 → {討論結論}。

### §0 狀態
- 本方案更新於 2026-11-27，是設計方案，尚未實作；相關文件是「Reflection QA 改善 QQ retrieval、rerank、evaluator 方案」{討論結論} (§0)

### §1 一句話結論
- 方案目的是讓 evaluator 更貼近使用者實際的提問方式，而不只看 LLM 生成的乾淨問句 {討論結論} (§1)
- 把人工修正案例放進 evaluator prompt、並追蹤與人工判斷的一致性，是已有的做法（LangChain）{官方文件} (§1)
- 本方案相對既有做法多出的部分：reflection QA 能替真實問題補上答案與證據 {討論結論} (§1)

### §2 流程
- Step 1 收集真實常見問題，來源可以是紀錄、FAQ 或人工撰寫 {討論結論} (§2)
- Step 2 用 Q-Q 比對，把每個真實問題對到最接近的 reflection QA {討論結論} (§2)
- Step 3 驗證比對結果，分成完全對應、部分對應、沒有對應三類 {討論結論} (§2)
- Step 4 用對應到的 QA 造案例：給完整證據標為「夠」，拿掉一份證據標為「不夠」{討論結論} (§2)
- Step 5 人工抽驗後，把案例分進 few-shot 池或評測池 {討論結論} (§2)
- Step 6 執行時依當前問題挑 3 到 5 個最相似的案例放進 evaluator prompt {討論結論} (§2)

### §3 為什麼有幫助
- 檢索充分性判斷需要預期事實或預期回答當標準答案（Databricks/MLflow RetrievalSufficiency judge）{官方文件} (§3)
- reflection QA 的答案可以直接當這個預期事實 {討論結論} (§3)

### §4 設計重點
- 比對到不等於同一題：同一實體、不同屬性或時間的 QA 容易誤配，Step 3 要驗證「這個 QA 的答案是否完整回答真實問題」{討論結論} (§4.1)
- 完全對應的案例直接用 {討論結論} (§4.1)
- 部分對應的案例可當「不夠」的範例，因為證據回答的是鄰近問題 {我的判斷} (§4.1)
- 沒有對應的真實問題最有價值：代表 reflection QA 沒涵蓋，交人工標註或補生成 QA {討論結論} (§4.1)
- 用「有沒有 gold 文件」推斷「夠不夠」會讓標準答案出錯，可回答性的 AUROC 最多偏低 0.19（Better Retrievers, Worse Labels）{原文} (§4.2)
- 「夠不夠」的標籤應定義為「context 是否涵蓋預期事實」，不用 gold chunk；企業文件重複多，gold chunk 標註本來就不完整 {討論結論} (§4.2)
- InstaJudge 的 few-shot 範例只用人工撰寫的資料 {原文} (§4.3)
- 本方案的案例是 LLM 比對出來的，進 few-shot 池前必須人工抽驗 {討論結論} (§4.3)
- 範例組成要同時有「夠」「不夠」與困難的近似案例；只放「夠」會讓 evaluator 偏向放行 {我的判斷} (§4.4)
- S2G-RAG 的 sufficiency judge 在 HotpotQA 上誤判為「夠」6.44%、把夠的判成「不夠」31.60%，兩種錯都要量 {原文} (§4.5)
- 在 agentic 流程中，誤判「夠」讓錯誤答案流出，誤判「不夠」多出不必要的檢索輪次 {我的判斷} (§4.5)
- few-shot 範例不能完全消除偏差：某藥物探索評測系統用 DSPy few-shot 最佳化，一致性 0.80 → 0.86，完整度偏差 −0.12 → −0.08，仍未消除 {原文} (§4.6)

### §5 單筆案例格式
- 案例 JSON 欄位：real_question、matched_qid、match_status（例 partial）、expected_facts、context_case（例 missing_hop）、label（例 insufficient）、explanation、pool（例 fewshot）{示意} (§5)

### §6 三份資料不能重疊
- 索引 QA（給 Q-Q retrieval）、few-shot 範例池（放進 prompt）、evaluator 評測集（量準確率）三份資料必須互不重疊 {討論結論} (§6)
- 範例同時出現在 prompt 與評測集時，量到的是「背答案」，不是 evaluator 的能力 {討論結論} (§6)

### §7 驗證實驗
- 比較 A 零樣本、B 固定 few-shot、C 依相似度動態 few-shot 三種 evaluator {討論結論} (§7)
- 在評測集上看與人工判斷的一致性、誤放率、誤擋率 {討論結論} (§7)
- 只有 C 明顯勝過 B，才值得維護比對流程 {討論結論} (§7)

### §8 待辦
- 未決：三份資料的切分規則、真實問題的來源與數量、Step 3 驗證 prompt 與人工抽驗比例、few-shot 數量與挑選方式（相似度加多樣性）{討論結論} (§8)
- 範例池要定期用新紀錄更新，避免分布漂移 {我的判斷} (§8)

### §9 來源
- 引用來源：Databricks/MLflow RetrievalSufficiency judge、Better Retrievers, Worse Labels（arXiv 2610.40966）、InstaJudge（EMNLP 2025 industry）、LangChain LLM-as-a-judge 校準、LangSmith few-shot evaluators、S2G-RAG（arXiv 2604.23783）、藥物探索評測系統人工對齊（arXiv 2608.21057）{原文} (§9)

## 變更
- （首次產生）

## 候選連結
- grader-alignment：evaluator 與人工判斷的一致性、偏差量測與修正
- ai-evaluation：評估主題總覽；誤放率 / 誤擋率對應主指標與護欄
- golden-dataset：dev / held-out 切分，對應三份資料不重疊與「背答案」問題
- error-analysis-loop：沒有對應的真實問題回填 QA，失敗回填題庫
- paired-test：A / B / C 三種 evaluator 的比較可用 paired 檢定（同一評測集）
- primary-guardrail-gate：一致性為主、誤放率為護欄的決策方式
- deterministic-over-llm：比對結果要驗證，不直接信 LLM 比對
- system-design：knowledge-retrieval-design、hybrid-search-rrf（Q-Q retrieval 與檢索充分性）
- system-design：golden-dataset-x-golden-regression-gate、golden-regression-gate（固定案例當回歸集）
- system-design：promotion-gate（LLM 產生的案例經人工抽驗才進 few-shot 池）
- 待建概念：retrieval-sufficiency（檢索充分性判斷）、dynamic-few-shot、reflection-qa

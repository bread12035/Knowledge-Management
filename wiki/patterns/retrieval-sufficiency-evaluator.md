---
id: retrieval-sufficiency-evaluator
title: 檢索充分性 evaluator 與動態 few-shot（Retrieval sufficiency evaluator）
type: pattern
summary: 把真實問題 Q-Q 比對到 reflection QA，借答案當預期事實，造出「夠 / 不夠」案例，人工抽驗後依相似度放進 evaluator prompt；索引、範例池、評測集三份互不重疊
domains: [ai-new-tech]
sources: [raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md#1, raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md#2, raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md#3, raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md#4, raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md#6, raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md#7]
evidence: [官方文件, 原文, 討論結論, 我的判斷, 示意]
related: [reflection-qa, grader-alignment, golden-dataset, promotion-gate, paired-test, primary-guardrail-gate, two-layer-judge-check, component-level-evals]
status: active
created: 2026-11-29
last_dreamed: 2026-12-13
review_count: 1
next_review: 2026-12-20
---
# 檢索充分性 evaluator 與動態 few-shot（Retrieval sufficiency evaluator）

> 把真實問題 Q-Q 比對到 reflection QA，借答案當預期事實，造出「夠 / 不夠」案例，人工抽驗後依相似度放進 evaluator prompt；索引、範例池、評測集三份互不重疊

## 重點
- 狀態：設計方案，尚未實作（2026-11-27）{討論結論}
- 判斷「檢索到的證據夠不夠」需要預期事實當標準答案（Databricks/MLflow RetrievalSufficiency judge）；reflection QA 的答案可以直接當預期事實 {官方文件}{討論結論}
- 「夠不夠」的標籤要定義為「context 是否涵蓋預期事實」，不用「有沒有 gold chunk」；後者會讓可回答性的 AUROC 最多偏低 0.19（Better Retrievers, Worse Labels）{原文}{討論結論}
- 比對到不等於同一題：同一實體不同屬性或時間容易誤配，要驗證「這個 QA 的答案是否完整回答真實問題」；沒有對應的真實問題最有價值，交人標註或補生成 {討論結論}
- LLM 比對出的案例進 few-shot 池前必須人工抽驗（InstaJudge 只用人寫的範例）{原文}{討論結論}
- 索引 QA、few-shot 範例池、evaluator 評測集互不重疊；範例同時在 prompt 與評測集，量到的是背答案 {討論結論}
- 兩種錯都要量：S2G-RAG 在 HotpotQA 誤判「夠」6.44%、誤判「不夠」31.60%。誤判「夠」讓錯答案流出，誤判「不夠」多出檢索輪次 {原文}{我的判斷}

## 細節
**流程** {討論結論}：收集真實常見問題 → Q-Q 比對到最接近的 reflection QA → 驗證（完全 / 部分 / 沒有對應）→ 造案例（完整證據 = 夠，拿掉一份 = 不夠）→ 人工抽驗後分進 few-shot 池或評測池 → 執行時挑 3 到 5 個最相似案例放進 prompt。

- 部分對應的案例可當「不夠」的範例，因為證據回答的是鄰近問題 {我的判斷}
- 範例要同時有「夠」「不夠」與困難的近似案例；只放「夠」會讓 evaluator 偏向放行 {我的判斷}
- Few-shot 不能完全消除偏差：某藥物探索評測用 DSPy few-shot 最佳化，一致性 0.80 → 0.86，完整度偏差 −0.12 → −0.08 {原文}
- 案例欄位：`real_question`、`matched_qid`、`match_status`、`expected_facts`、`context_case`（例 `missing_hop`）、`label`、`explanation`、`pool` {示意}

## 在設計中怎麼用
- 驗證實驗：A 零樣本、B 固定 few-shot、C 依相似度動態 few-shot，在評測集上看與人工的一致性、誤放率、誤擋率；只有 C 明顯勝過 B 才值得維護比對流程 {討論結論}
- 比較用同一份評測集，適用 [[paired-test]]；決策可用一致性當主指標、誤放率當護欄（[[primary-guardrail-gate]]）{我的判斷}
- LLM 產生的案例先待審、抽驗通過才進範例池，是 [[promotion-gate]] 的形式 {我的判斷}
- 代價：維護比對與抽驗流程；範例池要定期用新紀錄更新，避免分布漂移 {我的判斷}

## 未解與衝突
- 待辦：三份資料的切分規則、真實問題的來源與數量、驗證 prompt 與人工抽驗比例、few-shot 數量與挑選方式（相似度加多樣性）{討論結論}

## 相關
- [[reflection-qa]]：預期事實的來源
- [[grader-alignment]]：evaluator 與人的一致性
- [[golden-dataset]]：三份資料不重疊
- [[promotion-gate]]：案例先待審
- [[paired-test]]、[[primary-guardrail-gate]]：比較與決策
- [[two-layer-judge-check]]：evaluator 的打分與邊界檢查設計
- [[component-level-evals]]：retrieval 段的檢查

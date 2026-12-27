---
id: eval-rubric
title: 一份 rubric 只管一種失敗（Eval rubric）
type: pattern
summary: Rubric 把一種 failure mode 寫成可重複的 PASS/FAIL 標準（定義、條件、edge case、例子、Ignore、版本），讓不同的人與 LLM judge 得到同一個判定；用 Cohen's kappa 檢查寫得夠不夠清楚
domains: [ai-new-tech]
sources: [raw/ai-new-tech/ai-evals-rubric-concepts.md#為什麼需要它（why）, raw/ai-new-tech/ai-evals-rubric-concepts.md#它是什麼（what）, raw/ai-new-tech/ai-evals-rubric-concepts.md#怎麼運作（how）, raw/ai-new-tech/ai-evals-rubric-concepts.md#和 `feature_list.json` 的 `rubric` 的關係, raw/ai-new-tech/ai-evals-rubric-concepts.md#檢查 Rubric 夠不夠清楚：Cohen's kappa, raw/ai-new-tech/ai-evals-rubric-concepts.md#容易搞錯 / 失敗診斷]
evidence: [原文, 第三方, 討論結論, 我的判斷, 示意]
related: [error-analysis-loop, llm-judge-calibration, grader-alignment, eval-criteria-checkers, acceptance-criteria]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 一份 rubric 只管一種失敗（Eval rubric）

> Rubric 把一種 failure mode 寫成可重複的 PASS/FAIL 標準（定義、條件、edge case、例子、Ignore、版本），讓不同的人與 LLM judge 得到同一個判定；用 Cohen's kappa 檢查寫得夠不夠清楚

## 重點
- Error analysis 只給失敗類型一個名字，名字不足以讓不同人判斷一致；標準沒寫下來，失敗率不能信、LLM judge 也沒有標準可學 {討論結論}
- 一份 rubric 只管一種 failure mode；越寫越長、什麼都想管時就拆開 {討論結論}
- 範本欄位：Definition、PASS if、FAIL if、Edge cases、Examples（每個標籤至少兩個）、Ignore、Changelog，另有 Version 與 Owner（最後做決定的人）{原文}{第三方}
- Edge case 的團隊決定要寫進 rubric；試標有分歧就改 rubric、版本加一、changelog 記一行 {討論結論}
- 用 Cohen's kappa 檢查清楚程度，不看原始一致率；門檻 kappa > 0.6 可接受、> 0.8 算強 {討論結論}{第三方}

## 細節
- 範例「Assumes the device」：PASS = 客人說了產品名（打錯也算）、只有一個產品符合描述、或 bot 先問；FAIL = 描述符合不只一個產品，bot 卻自己選一個。"the battery dies really fast" 直接給 Pulse 電池步驟 → FAIL（Bell 也有電池）{討論結論}
- Ignore 排除別的 failure mode：這份不管建議本身對不對，那屬於「編造步驟」 {討論結論}
- Kappa = (實際一致率 − 運氣一致率) ÷ (1 − 運氣一致率)；運氣一致率由兩人各自的 PASS 比例算，不是 50%。例：一致率 92%、運氣 78.88%，kappa ≈ 0.62；B 永遠標 PASS 時一致率 88%、kappa 0 {示意}
- 工具：repo 的 `cohens_kappa()` 與 `disagreements()`（列出不一致的列）{原文}
- 和 `feature_list.json` 的 rubric（[[acceptance-criteria]]）的差別：eval rubric 從真實失敗長出、在系統跑過後寫、只有 PASS/FAIL；feature list 的 rubric 從 Goal/Context/Constraints 寫出、在開發前寫、多一個 `unknown` 讓 judge 證據不足時不硬猜 {討論結論}

## 在設計中怎麼用
- 從 [[error-analysis-loop]] 的每個 failure mode 各寫一份；兩人獨立標同一批 trace、算 kappa；太低就讀完所有不一致的 trace、補 edge case 與例子再標。
- 夠一致後才寫成 judge prompt（[[llm-judge-calibration]]）。
- 某條 `llm_rubric` 常判錯時，補 edge case 與兩三個例子 {我的判斷}

## 相關
- [[error-analysis-loop]]：failure mode 的來源
- [[llm-judge-calibration]]：把 rubric 交給 judge 並校準
- [[grader-alignment]]：kappa、McNemar 等一致性檢查
- [[eval-criteria-checkers]]：checker 的三類與標準寫法
- [[acceptance-criteria]]：開發前的簡短版 rubric

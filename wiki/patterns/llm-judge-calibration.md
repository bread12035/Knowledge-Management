---
id: llm-judge-calibration
title: LLM judge 先和人對答案（LLM judge calibration）
type: pattern
summary: LLM judge 照 rubric 標 PASS/FAIL 前，先和人的標註比對：分開看 TPR 與 TNR、在 dev 調 prompt、test 只跑一次；用 Rogan-Gladen 從 judge 的通過率反推真實通過率
domains: [ai-new-tech]
sources: [raw/ai-new-tech/ai-evals-llm-judge-concepts.md#為什麼需要它（why）, raw/ai-new-tech/ai-evals-llm-judge-concepts.md#它是什麼（what）, raw/ai-new-tech/ai-evals-llm-judge-concepts.md#怎麼運作（how）, raw/ai-new-tech/ai-evals-llm-judge-concepts.md#容易搞錯 / 失敗診斷, raw/ai-new-tech/ai-evals-llm-judge-concepts.md#決定與規則, raw/ai-new-tech/ai-evals-llm-judge-concepts.md#待決與下一步]
evidence: [原文, 第三方, 討論結論, OPTIONAL, 示意]
related: [eval-rubric, grader-alignment, two-layer-judge-check, deterministic-over-llm, eval-criteria-checkers, component-level-evals]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# LLM judge 先和人對答案（LLM judge calibration）

> LLM judge 照 rubric 標 PASS/FAIL 前，先和人的標註比對：分開看 TPR 與 TNR、在 dev 調 prompt、test 只跑一次；用 Rogan-Gladen 從 judge 的通過率反推真實通過率

## 重點
- 能用程式判斷的先用程式；只有要理解意思的判斷（如「有沒有假設裝置」）才用 LLM judge（[[deterministic-over-llm]]）{第三方}{討論結論}
- 一個 judge 只管一個 failure mode，判定用二元 PASS/FAIL 而不是分數 {第三方}
- TPR = 人標 PASS 中 judge 也 PASS 的比例；TNR = 人標 FAIL 中 judge 也 FAIL 的比例；永遠說 PASS 的 judge TPR 100%、TNR 0%，所以兩個都要看，目標可設各約 90% {討論結論}{第三方}
- 總一致率很高卻漏掉很多失敗，是因為多數 trace 本來就 PASS；分開看 TPR 與 TNR {討論結論}
- Dev 集調 judge prompt，test 集只跑一次看最後數字；repo 的 Exercise 8 切約 10% train（挑 few-shot）、40% dev、50% test，用 TPR 與 TNR 中較低者評分 {原文}

## 細節
- 校準六步：人先用 rubric 標一批 → 寫成 judge prompt → judge 標同一批 → 讀每一個不一致案例 → 找原因（prompt 不清、rubric 少邊界、人標錯）改一次再跑 → 夠一致才大量標 {討論結論}
- Judge prompt 六部分：角色、app 背景、一個 failure mode、PASS/FAIL 條件、先寫理由再給判定、例子 {第三方}
- 不一致例 A002：使用者已說 kettlebell，bot 仍反問裝置；人標 PASS、judge 標 FAIL——judge 把「多問」也當成「假設裝置」，要在 rubric 的 Ignore 與 edge cases 補上 {原文}{討論結論}
- 已驗算例（101 筆）：dev TPR 22/27 ≈ 81.5%、TNR 17/18 ≈ 94.4%；test TPR 31/34 ≈ 91.2%、TNR 22/22 = 100%；dev 的 TPR 不到 90%，要回去讀不一致案例 {討論結論}
- Rogan-Gladen：真實通過率 ≈ (觀察通過率 + TNR − 1) ÷ (TPR + TNR − 1)，前提 TPR + TNR > 1；TPR 89%、TNR 87%、judge 說 80% → 真實約 88% {討論結論}

## 在設計中怎麼用
- 每個 failure mode 先有 [[eval-rubric]]，再寫 judge；judge 的模型與 prompt 版本要固定並和分數一起存 {第三方}
- 報告 judge 的通過率時附上 TPR、TNR 與修正後的通過率。
- 偏差（順序、長度、自我偏好）的檢查見 [[grader-alignment]]、[[two-layer-judge-check]]。

## 未解與衝突
- 待使用者決定 {OPTIONAL}：校準要標幾筆。[[eval-criteria-checkers]] 的原文寫約 20 筆（示意數字），這篇文章建議 100 到 200 筆；兩者都不是使用者的決定。

## 相關
- [[eval-rubric]]：judge 照著判的標準
- [[grader-alignment]]：kappa、McNemar、偏差檢查
- [[two-layer-judge-check]]：順序交換與第二層檢查
- [[deterministic-over-llm]]：能用程式就不用 judge
- [[eval-criteria-checkers]]：checker 的三類與校準筆數
- [[component-level-evals]]：分段檢查也用 judge

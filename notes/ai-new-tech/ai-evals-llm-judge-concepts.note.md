---
raw: raw/ai-new-tech/ai-evals-llm-judge-concepts.md
raw_sha256: 4c32409cc137be74f3dbc8fe61eeac04e13c5d0c212250f310212226010f5762
source: ai-new-tech
title: 打造可靠的 LLM judge（含 TPR 與 TNR）
generated: 2026-12-27
---
# 打造可靠的 LLM judge（含 TPR 與 TNR）（note）

## 一句話
LLM judge 照 Rubric 替 trace 標 PASS/FAIL，本身會出錯，必須先和人的標註比對；比對時分開看 TPR 與 TNR，不看總一致率。

## 主張
原文證據標記對應：`[已查證]` 但原文註明只讀文章摘要 → {第三方}（文章為 Marina Wyss 的 AI evals 課程部落格）；`[已查證]` 且原文註明直接讀了 notebook 或 repo 錄下的執行結果 → {原文}；`[已驗算]`（原文自己用 repo 資料或 notebook 公式算的）→ {討論結論}，數字保留並註明已驗算；`[待決]` 的校準筆數 → {OPTIONAL}；無標記 → {討論結論}；類比 → {示意}。原文沒有使用者決定。原文章節沒有編號，以章節名稱標示。

### 為什麼需要它（why）
- 人工標幾千筆 trace 太慢、太貴，所以用 LLM judge 擴大標註 {討論結論} (why)
- 程式比對字串判斷不了要理解意思的事（例：「有沒有假設裝置」），這類才需要 LLM judge {討論結論} (why)
- 能用程式判斷的先用程式，LLM judge 是後手 {第三方} (why)

### 它是什麼（what）
- LLM-as-judge：用 LLM 照 Rubric 替 trace 標 PASS 或 FAIL {討論結論} (what)
- TPR（True Positive Rate）= 人標 PASS 的 trace 中 judge 也標 PASS 的比例；TNR（True Negative Rate）= 人標 FAIL 的 trace 中 judge 也標 FAIL 的比例 {討論結論} (what)
- Dev 集用來調 judge prompt；Test 集只跑一次，用來看最後的數字 {討論結論} (what)
- 一個 judge 只管一個 failure mode {第三方} (what)
- 判定格式用二元 PASS/FAIL，比數字分數好 {第三方} (what)
- Judge prompt 有六個部分：角色、app 背景、一個 failure mode、PASS/FAIL 條件、先寫理由再給判定、例子 {第三方} (what)
- 校準要標 100 到 200 筆 trace，分 dev 和 test，在 dev 調、在 test 只跑一次 {第三方} (what)
- TPR 與 TNR 都要看：永遠說 PASS 的 judge，TPR 是 100%、TNR 是 0%；可能的目標是各約 90% {第三方} (what)
- 類比：像新助教照評分細則批改作文，先批十份由老師對照；不同處是 LLM 助教可能有固定的怪習慣，而且每次都會犯 {示意} (what)

### 怎麼運作（how）
- 校準流程六步：人先用 Rubric 標一批當標準答案 → 把 Rubric 寫成 judge prompt → judge 標同一批 → 比對並讀每一個不一致案例 → 找原因（prompt 不清楚、Rubric 少了邊界情況、人標錯）改一次再跑 → 夠一致後才拿 judge 標大量 trace {討論結論} (how)
- repo 的 Exercise 8 把同一批 trace 切成約 10% train（挑 few-shot 例子）、40% dev、50% test；改 prompt 一次，test 只跑一次 {原文} (how)
- Exercise 8 用 TPR 和 TNR 中較低的那個評分 judge {原文} (how)
- 不一致案例 A002：使用者問 "how do i pair the kettlebell"，bot 反問是哪個裝置；人標 PASS（產品已清楚，多問雖無必要但不算「假設裝置」），judge 標 FAIL（認為該直接回答） {原文} (how)
- A002 的解讀：judge 把「多問」也當成了「假設裝置」這個失敗 {討論結論} (how)
- 用 `data/example_runs/judge_assumes_device.csv` 101 筆算：dev 45 筆（人標 PASS 27、FAIL 18）TPR 22/27 ≈ 81.5%、TNR 17/18 ≈ 94.4%；test 56 筆（PASS 34、FAIL 22）TPR 31/34 ≈ 91.2%、TNR 22/22 = 100% {討論結論}（已驗算） (how)
- Dev 的 TPR 不到 90%，要回去讀不一致的案例再改 {討論結論} (how)
- 修正通過率（Rogan-Gladen）：真實通過率 ≈ (觀察通過率 + TNR − 1) ÷ (TPR + TNR − 1)，前提是 TPR + TNR > 1 {討論結論}（已驗算，notebook 公式） (how)
- 算例：TPR 89%、TNR 87%、judge 說 80% 通過，真實通過率約 88% {討論結論}（已驗算，notebook 範例） (how)

### 容易搞錯 / 失敗診斷
- 總一致率很高卻漏掉很多失敗，原因是多數 trace 本來就 PASS、總分被多數類別帶高；修法是分開看 TPR 和 TNR {討論結論} (失敗診斷)
- Judge 把不屬於這個 failure mode 的問題也標 FAIL（如 A002），原因是 prompt 或 Rubric 沒說清楚要忽略什麼；修法是在 Rubric 的 Ignore 與 edge cases 補上再跑 {討論結論} (失敗診斷)

### 決定與規則
- 校準要標幾筆尚未決定：使用者先前的 eval-criteria-and-checkers-cheatsheet 寫約 20 筆（標為示意數字），這篇文章建議 100 到 200 筆；兩者都不是使用者的決定 {OPTIONAL} (決定與規則)

### 待決與下一步
- 尚未學：judge 的偏差，包括順序偏差（文章引用的研究中答案對調順序後 GPT-4 只有約 65% 判定一致）、長度偏差、自我偏好；引用的研究沒有另外查 {第三方} (待決)
- 尚未學：兩兩比較要兩個順序都跑，並固定 judge 的模型與 prompt 版本、和分數一起存；notebook 的 Exercise 9 是順序交換測試 {第三方} (待決)
- Cohen's kappa 也可用在 judge 和人之間，和 TPR、TNR 一起看；kappa 的內容在 ai-evals-rubric-concepts {討論結論} (待決)
- 下一步：Rogan-Gladen 修正的細節，或回到 Retrieval metrics {討論結論} (待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：grader-alignment（judge 和人對齊、kappa、順序交換）、two-layer-judge-check（judge 校準與順序交換）、ai-evaluation（主題總覽）、golden-dataset（dev / test 切分、標註集）、error-analysis-loop（讀不一致案例、failure mode）、eval-criteria-checkers（校準筆數約 20 的出處）、deterministic-over-llm（能用程式判斷先用程式）、paired-test、bootstrap-confidence-interval（小樣本 TPR/TNR 的不確定性）、red-team-eval
- 原文提到但 wiki 尚無對應頁：ai-evals-for-ai-agent-system-overview、ai-evals-rubric-concepts、ai-evals-component-level-concepts、Model evals & Product evals、Rogan-Gladen 修正
- system-design：分類器的 confusion matrix 與 precision / recall（不平衡類別下準確率失真）、測試資料切分（train / dev / test，test 只跑一次避免過擬合）、checker 的 code / LLM / 人三類、版本固定（judge 模型與 prompt 版本和結果一起存，類似可重現建置）

---
raw: raw/ai-new-tech/eval-standard-setting-pattern.md
raw_sha256: a534b65de897de43c06960d6fea5e602d5b476ea35d2a6c42ec49354646fb9fb
source: ai-new-tech
title: Eval 標準設定的三處：題庫、grader、決策閘門
generated: 2026-12-20
---
# Eval 標準設定的三處：題庫、grader、決策閘門（note）

## 一句話
Eval 的標準分三處，事先各定一次：題庫定「測什麼」，grader 定「怎麼打分」，決策閘門定「多好才採用」；三處之間用 error analysis 把失敗回填題庫。

## 主張
原文證據標記對應：原文說內容整理自 KM wiki（2026-12-06 版），wiki 標為討論結論或我的判斷的都標 `[建議]`，因此 `[建議]` 與原文未另外標記的段落 → {我的判斷}；`[決定]`（原文註明 wiki 標「使用者決定」）→ {使用者決定}；`[示意]` → {示意}；`[待決]` → {OPTIONAL}。原文說所有數字都是 wiki 的示意。

### 為什麼需要它（why）
- Acceptance criteria 只回答「這個功能做好了嗎」；評估 AI 系統還要回答「新版比舊版好嗎、能不能採用」{我的判斷} (why)
- 題庫不像 User 的失敗：分數很高，但 User 真正問的題目沒被測到 {我的判斷} (why)
- Grader 不像 User 的失敗：題目答對了，但分數和 User 的感受不同 {我的判斷} (why)

### 它是什麼（what）
- 題庫（golden dataset，`KM:golden-dataset`）定「測什麼」：分 dev 集與 held-out 集，起步 50 到 200 題，固定版本，失敗案例回填 {我的判斷} (what)
- 題庫要從四件事代表 User：比例、內容、難度、邊界 {我的判斷} (what)
- Grader（`KM:grader-alignment`）定「怎麼打分」：能用 Code 評分就用 Code；LLM judge 要和 User 一致、無偏、穩定 {我的判斷} (what)
- Grader 用 kappa、McNemar、mutation test、順序交換檢查來驗證，並把 User 的理由寫進 rubric 修正 {我的判斷} (what)
- 決策閘門（`KM:primary-guardrail-gate`）定「多好才採用」：一個主指標加 3 到 5 個「不能變差」的護欄，門檻事先定，任一護欄沒過就不採用 {我的判斷} (what)
- 三處之間的回饋迴圈是 error analysis（`KM:error-analysis-loop`）：讀約 100 筆 trace → 每筆寫一句自由筆記 → 分類成 failure taxonomy → 計數排序 → 寫成測試 {我的判斷} (what)
- Error analysis 的完整做法、與 TnT 的對照、上線前搭配 Red Team agent 的流程在另一份文件 error-analysis-and-red-team-pattern {我的判斷} (what)

### 怎麼運作（how）
- Step 1 建題庫：從真實紀錄挑題、去識別化、切成 dev 與 held-out，再對照題目分布 {我的判斷} (how)
- Step 2 校準 grader：人先標一批，judge 標同一批，看 kappa 與偏鬆偏嚴，改 rubric，再用 held-out 驗收 {我的判斷} (how)
- Step 3 事先寫決策規則（主指標加護欄門檻），測試中不改 {我的判斷} (how)
- Step 4 跑新舊版，照規則決定採用或不採用；Step 5 失敗案例回題庫，再回到 Step 1 {我的判斷} (how)
- 題庫例：新版平均 86.5%，但題庫比例和真實流量不同；依流量加權後從 79.5% 退步到 77.7%（TVD = 0.20），要補題或加權 {示意} (how)
- Grader 例：judge 和人的原始一致率 92%，但 kappa 只有 0.46；人說錯的 10 題，judge 只抓到 4 題 {示意} (how)
- 決策閘門例：40 題的子群新版差 −7.5%，信賴區間 −22% 到 +7%，不能證明沒變差，結論是不採用或補題再測 {示意} (how)

### 和 acceptance criteria 的關係
- Acceptance criteria 回答「這次做的東西完成了嗎」、在開發功能或系統時用、單位是一條條標準；eval 三處回答「新版比舊版好嗎」、每次改 prompt、模型、workflow 時用、單位是一整批題庫 {我的判斷} (AC 關係)
- Acceptance criteria 的 checker 和 eval 的 grader 是同一類東西：code、LLM、人；寫法在 eval-criteria-and-checkers-cheatsheet {我的判斷} (AC 關係)

### 決定與規則
- 修好的失敗，至少一個 eval 進回歸集；同類失敗第二次才寫進 docs；證據模糊時交給人 {使用者決定} (決定與規則)
- 題庫分 dev 與 held-out，因為同一批題既調又驗，分數會偏高 {我的判斷} (決定與規則)
- 決策規則：主指標的信賴區間下界大於 0，而且所有護欄通過，才採用 {我的判斷} (決定與規則)
- 資源有限時分三階段：階段 1 是 Code 評分、冷啟動題庫與分布對照、dev 與 held-out、一次 error analysis、3 到 5 個護欄 {我的判斷} (決定與規則)
- 階段 2 是分層標註、judge 校準、手動修 grader、Red Team；階段 3 是 PPI、CUPED、GEPA、被動訊號對照、Arena {我的判斷} (決定與規則)

### 容易搞錯 / 失敗診斷
- 一致率很高、judge 卻漏掉很多錯，原因是只看原始一致率；修法是 kappa 看是否一致、McNemar 看偏鬆或偏嚴 {我的判斷} (失敗診斷)
- 系統學著寫很長的答案，原因是 grader 偏好長答案又被當成優化目標；修法是檢查長度偏差並做順序交換檢查 {我的判斷} (失敗診斷)
- 護欄很多卻常誤報，原因是同時檢定太多項；修法是只放最重要的幾個 {我的判斷} (失敗診斷)
- 舊標準不準了，原因是 criteria drift（User 的標準會在打分時改變）；修法是 rubric 加版本，定期拿舊案例重問 {我的判斷} (失敗診斷)

### 待決與下一步
- 使用者的 apps 是內部系統、User 少、標註集小，容易過擬合；held-out 的信賴區間會很寬，要如實報告 {我的判斷} (待決)
- 三處中先做哪幾處，要依階段 1 決定 {OPTIONAL} (待決)
- 下一步：學怎麼挑要人工標註的案例，讓題庫與標註代表真實使用者 {我的判斷} (待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：ai-evaluation（主題總覽，本文是它的骨架版）、golden-dataset、grader-alignment、primary-guardrail-gate、error-analysis-loop、paired-test（McNemar、信賴區間下界）、cuped（階段 3）、two-layer-judge-check（順序交換、judge 校準）、golden-dataset-x-golden-regression-gate、golden-regression-gate、promotion-gate（同類失敗第二次才寫進 docs）
- 原文提到但 wiki 尚無對應頁：error-analysis-and-red-team-pattern、eval-criteria-and-checkers-cheatsheet、acceptance-criteria-concepts、Model evals & Product evals
- system-design：acceptance criteria / 驗收標準、回歸測試與 golden test、CI 中的評估閘門（事先寫門檻、測試中不改）、checker 的 code / LLM / 人三類、規則版本化（rubric 版本）

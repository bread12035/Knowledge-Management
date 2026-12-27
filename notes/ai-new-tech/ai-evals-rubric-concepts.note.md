---
raw: raw/ai-new-tech/ai-evals-rubric-concepts.md
raw_sha256: 815397274458cb8c317a9e7c0e455d035ab18885d8e7a90550e896e871a5b39e
source: ai-new-tech
title: Rubric（評分標準）
generated: 2026-12-27
---
# Rubric（評分標準）（note）

## 一句話
Rubric 是一份只針對一種 failure mode 的書面判斷標準，讓不同的人（之後包含 LLM judge）看同一筆 trace 得到同一個 PASS 或 FAIL；用 Cohen's kappa 檢查它夠不夠清楚。

## 主張
原文證據標記對應：`[已查證]` 且註明「直接讀了檔案／程式」→ {原文}；`[已查證]` 但註明「只讀了文章摘要」→ {第三方}（只看過摘要，不升級為一手）；`[建議]`（原文註明是 Claude 的想法、使用者沒有決定）→ {我的判斷}；`[示意]`（含 `[已驗算]`，表是 Claude 反推的）→ {示意}；`[待決]` → {OPTIONAL}；原文未標記的段落 → {討論結論}。原文來源為 2026-12-14 的 AI evals 學習 session、Marina Wyss 的 AI evals 課程文章與 repo `MarinaWyss/evaluating-ai-systems`。

### 為什麼需要它（why）
- Error Analysis 只給失敗類型一個名字，名字不足以讓不同人判斷一致 {討論結論} (why)
- 兩個人看同一筆 trace 可能判斷不同；例：使用者說「電池很快沒電」，bot 直接給 Pulse 的電池步驟，算 PASS 或 FAIL 不明確 {討論結論} (why)
- 標準沒寫下來時，失敗率不能信，LLM judge 也沒有標準可以學 {討論結論} (why)

### 它是什麼（what）
- 一份 rubric 只管一種 failure mode {討論結論} (一句話版本)
- 文章說 rubric 有六個部分：名稱與定義、PASS/FAIL 條件、edge case 規則、每個標籤至少兩個例子、要忽略什麼（Ignore）、版本號與變更紀錄 {第三方} (what)
- repo 的 `rubric/rubric_template.md` 欄位是 Definition、PASS if、FAIL if、Edge cases、Examples、Ignore、Changelog，另有 Version 與 Owner（最後做決定的人） {原文} (what)
- Rubric 像考試的評分細則，差別是 AI 的 rubric 會隨新發現的 edge case 改版，所以要記版本 {討論結論} (what)

### 怎麼運作（how）
- 寫 rubric 的步驟：只選一個 failure mode → 寫只描述看得到的事的定義 → 寫 PASS if 與 FAIL if → 補 edge case → 加含邊界例的例子並寫 Ignore → 拿 trace 試標 {討論結論} (how)
- 試標有分歧就改 rubric，版本號加一，changelog 記一行 {討論結論} (how Step 6)
- repo 範例「Assumes the device」：沒確認是哪個產品就給裝置專屬建議即為此 failure mode {討論結論} (how)
- 該範例的 PASS 條件：客人說了產品名（打錯字也算）、或只有一個產品符合描述、或 bot 先問是哪個產品；FAIL 條件：描述符合不只一個產品，bot 卻自己選一個 {討論結論} (how Step 3)
- Edge case 的團隊決定要寫進 rubric；例：「心率一直斷線」算 PASS，因為團隊決定 Pulse 是唯一的心率產品 {討論結論} (how Step 4)
- 範例標註："it won't connect" 先問裝置 → PASS；"how do I reset it?" 直接給 Row 的重設步驟 → FAIL；"the battery dies really fast" 給 Pulse 電池步驟 → FAIL（邊界例，Bell 也有電池） {討論結論} (how 小例子)
- Ignore 欄位排除其他 failure mode：此 rubric 不管建議本身對不對，那屬於「編造步驟」 {討論結論} (how Step 5)

### 和 `feature_list.json` 的 `rubric` 的關係
- 兩者核心相同：把判斷標準寫下來，讓不同人得到同一個結果；`feature_list.json` 由 `set-acceptance-criteria` skill 產生 {討論結論} (feature_list 關係)
- Eval rubric 針對一種 failure mode、從 Error Analysis 的真實失敗長出、在系統跑過之後寫；`feature_list.json` 的 rubric 針對一條驗收標準、從 Goal/Context/Constraints 寫出、在開發之前寫 {討論結論} (feature_list 關係)
- Eval rubric 含定義、PASS/FAIL、edge case、例子、Ignore、版本，判定只有 PASS/FAIL；`feature_list.json` 的 rubric 只有 pass、fail、unknown 三句話，判定有 pass、fail、unknown {討論結論} (feature_list 關係)
- repo 範本沒有 unknown；`feature_list.json` 有 unknown，讓 judge 證據不足時不必硬猜 {討論結論} (feature_list 關係)
- 某條 `llm_rubric` 常判錯時，可補 edge case 與兩三個例子；這是 Claude 的建議，使用者未決定 {我的判斷} (feature_list 關係)

### 檢查 Rubric 夠不夠清楚：Cohen's kappa
- Cohen's kappa 表示兩個人用同一份 rubric 標註、扣掉運氣後的一致程度，是 rubric 清楚程度的檢驗 {討論結論} (kappa)
- 不直接看原始一致率，因為多數 trace 本來就是 PASS，兩人都傾向標 PASS 就會一致，與 rubric 好壞無關 {討論結論} (kappa)
- 公式：kappa = (實際一致率 − 運氣一致率) ÷ (1 − 運氣一致率)；運氣一致率是兩人各自照自己的 PASS 比例隨機標的預期一致比例，不是固定 50% {討論結論} (kappa)
- kappa 為 0 表示沒比運氣好，為 1 表示完全一致 {討論結論} (kappa)
- 文章門檻：kappa 高於 0.6 算可接受，高於 0.8 算強 {第三方} (kappa)
- 例：100 筆 trace 的 2×2 表為 84/4/4/8，實際一致率 92%，運氣一致率 0.88×0.88 + 0.12×0.12 = 78.88%，kappa ≈ 0.62；此表由 Claude 反推以符合文章「一致率 92%、kappa 0.62」，不是文章原表 {示意} (kappa 小例子)
- 若 B 永遠只標 PASS，實際一致率 88%、運氣一致率也 88%，kappa 為 0：一致率高但 B 沒在判斷 {示意} (kappa 小例子)
- 檢查步驟：兩人獨立標同一批 trace、標時不互看 → 整理 2×2 表算 kappa → kappa 太低時讀完所有不一致的 trace → 找原因（edge case 沒寫、例子太少）改 rubric、版本加一、再標一批 {討論結論} (kappa 怎麼檢查)
- repo 的 `beefcake/evals.py` 有 `cohens_kappa()` 與 `disagreements()`（列出不一致的列），對應 notebook `03a_rubric_agreement` {原文} (kappa 工具)
- kappa 對類別比例敏感（使用者的《Model evals & Product evals》提醒） {討論結論} (kappa 限制)
- 同樣的 kappa 算法也用在 LLM judge 與人之間的一致度 {討論結論} (kappa 限制)

### 容易搞錯 / 失敗診斷
- 兩人標同一批 trace 常不同，原因是 edge case 沒寫或例子太少；修法是把分歧案例的決定寫進 edge cases、加進例子、版本加一 {討論結論} (失敗診斷)
- Rubric 越寫越長、什麼都想管，原因是一份管了不只一個 failure mode；修法是拆開，一份只管一個 {討論結論} (失敗診斷)

### 待決與下一步
- 尚未用真實 trace 實際跑一次 `03a_rubric_agreement`（寫 rubric、標 trace、算 kappa） {OPTIONAL} (待決)
- 下一步是 component-level evals（ai-evals-component-level-concepts） {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：grader-alignment（kappa、judge 與人一致）、eval-criteria-checkers（標準寫到兩位專家得到同一個 pass/fail）、acceptance-criteria（feature_list.json、pass/fail/unknown）、error-analysis-loop（failure mode 來源、寫成測試）、ai-evaluation（主題總覽）、golden-dataset、two-layer-judge-check（rubric 打分）、promotion-gate（rubric 版本化與規則升級）
- 原文提到但 wiki 尚無對應頁：ai-evals-for-ai-agent-system-overview、ai-evals-error-analysis-concepts、ai-evals-llm-judge-concepts、ai-evals-component-level-concepts、Model evals & Product evals
- system-design：驗收標準與 checker、規則／schema 版本化與 changelog、golden-regression-gate（固定案例斷言）、single-source-of-truth（判斷標準只寫在一處）、Owner 即單一決策者（類比 single-writer）

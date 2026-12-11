---
source_project: AI new tech & studies
source_file: claude/eval-standard-setting-pattern.md
title: Eval 標準設定的三處：題庫、grader、決策閘門
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: eval-standard-setting-pattern
aliases: [eval 標準設定, 題庫 grader 決策閘門, golden dataset, grader alignment, primary guardrail gate, KM 三個做法, error analysis loop]
date: 2026-12-10
updated: [2026-12-10 error analysis 段落加入 [[error-analysis-and-red-team-pattern]] 的連結]
sources: [https://claude.ai/code/session_01BNEgqAvDd3MGzZfYrpJ7Ee, KM:golden-dataset, KM:grader-alignment, KM:primary-guardrail-gate, KM:error-analysis-loop]
related: [[Model evals & Product evals]], [[acceptance-criteria-concepts]], [[eval-criteria-and-checkers-cheatsheet]], [[error-analysis-and-red-team-pattern]]
---

# Eval 標準設定的三處：題庫、grader、決策閘門

做法來自你的 Knowledge-Management wiki（2026-12-06 版）。wiki 把它們標成討論結論或我的判斷，不是外部一手來源。所以下面都標 `[建議]`。wiki 標成「使用者決定」的，才標 `[決定]`。數字都是 wiki 的示意。細節在 [[Model evals & Product evals]]，這裡只留骨架。

## 一句話版本

Eval 的標準分三處，事先各定一次：題庫定「測什麼」，grader 定「怎麼打分」，決策閘門定「多好才採用」。

## 為什麼需要它（why）

- 一條 acceptance criteria 只回答「這個功能做好了嗎」。評估 AI 系統時，還要回答「新版比舊版好嗎？能不能採用？」這個關係是我的整理。`[建議]`
- 題庫不像 User：分數很高，但 User 真正問的題目沒被測到。`[建議]`
- grader 不像 User：題目答對了，但分數和 User 的感受不同。`[建議]`

## 它是什麼（what）

| 處 | 定什麼 | 做法 | KM 頁 |
|---|---|---|---|
| 題庫（golden dataset） | 測什麼 | 分 dev 集與 held-out 集；代表 User 看四件事：比例、內容、難度、邊界；起步 50 到 200 題；固定版本，失敗案例回填 | `KM:golden-dataset` |
| grader | 怎麼打分 | 能用 Code 就用 Code；LLM judge 要和 User 一致、無偏、穩定；用 kappa、McNemar、mutation test、順序交換檢查；用 User 的理由寫進 rubric 修正 | `KM:grader-alignment` |
| 決策閘門 | 多好才採用 | 一個主指標，加 3 到 5 個「不能變差」的護欄，門檻事先定；任一護欄沒過就不採用 | `KM:primary-guardrail-gate` |

三處之間有一個回饋迴圈：**Error analysis**（讀真實失敗，再決定要測什麼）。讀約 100 筆 trace → 每筆寫一句自由筆記 → 分類成 failure taxonomy → 計數排序 → 寫成測試。`KM:error-analysis-loop`。完整做法、和 TnT 的對照、上線前搭配 Red Team agent 的流程，見 [[error-analysis-and-red-team-pattern]]。

## 怎麼運作（how）

Step 1：建題庫。從真實紀錄挑題，去識別化，切成 dev 集與 held-out 集，再對照題目分布。

Step 2：校準 grader。人先標一批，judge 標同一批，看 kappa 與偏鬆偏嚴，改 rubric，再用 held-out 驗收。

Step 3：事先寫決策規則。主指標加護欄門檻，測試中不改。

Step 4：跑新舊版，照規則決定採用或不採用。

Step 5：失敗案例回題庫。回到 Step 1。

小例子，三處各一個 `[示意]`：

| 處 | 輸入 | 輸出 |
|---|---|---|
| 題庫 | 新版平均 86.5%，題庫比例和真實流量不同 | 依流量加權後，從 79.5% 退步到 77.7%（TVD = 0.20）。要補題或加權 |
| grader | judge 和人的原始一致率 92% | kappa 只有 0.46。人說錯的 10 題，judge 只抓到 4 題 |
| 決策閘門 | 40 題的子群，新版差 −7.5%，信賴區間 −22% 到 +7% | 不能證明沒變差。不採用，或補題再測 |

## 和 acceptance criteria 的關係

| | Acceptance criteria | Eval 三處 |
|---|---|---|
| 回答什麼 | 這次做的東西完成了嗎 | 新版比舊版好嗎 |
| 什麼時候用 | 開發一個功能或系統時 | 每次改 prompt、模型、workflow 時 |
| 單位 | 一條一條的標準 | 一整批題庫 |

兩者的 checker 和 grader 是同一類東西：code、LLM、人。寫法見 [[eval-criteria-and-checkers-cheatsheet]]。這個對照是我的整理。`[建議]`

## 決定與規則

- `[決定]` 修好的失敗，至少一個 eval 進回歸集。同類失敗第二次，才寫進 docs。證據模糊，交給人。（wiki 標「使用者決定」。）
- `[建議]` 題庫分 dev 與 held-out。同一批題既調又驗，分數會偏高。
- `[建議]` 決策規則：主指標的信賴區間下界大於 0，而且所有護欄通過，才採用。
- `[建議]` 資源有限時分三階段。
  - 階段 1：Code 評分、冷啟動題庫與分布對照、dev 與 held-out、一次 error analysis、3 到 5 個護欄。
  - 階段 2：分層標註、judge 校準、手動修 grader、Red Team。
  - 階段 3：PPI、CUPED、GEPA、被動訊號對照、Arena。

## 容易搞錯 / 失敗診斷

- 症狀：一致率很高，judge 卻漏掉很多錯。原因：只看原始一致率。修法：kappa 看對角線（一致嗎），McNemar 看偏鬆或偏嚴。
- 症狀：系統學著寫很長的答案。原因：grader 偏好長答案，又被當成優化目標。修法：檢查長度偏差，並用順序交換檢查。
- 症狀：護欄很多，卻常常誤報。原因：同時檢定太多項。修法：只放最重要的幾個。
- 症狀：舊的標準不準了。原因：criteria drift，User 的標準會在打分時改變。修法：rubric 加版本，定期拿舊案例重問。

## 待決與下一步

- `[待決]` 你的 apps 是內部系統，User 少，標註集很小，容易過擬合。held-out 的信賴區間會很寬，要如實報告。三處中，先做哪幾處，要依階段 1 決定。
- 下一步：學習怎麼挑要人工標註的案例，讓題庫和標註代表真實使用者。

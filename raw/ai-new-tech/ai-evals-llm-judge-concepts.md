---
source_project: AI new tech & studies
source_file: claude/ai-evals-llm-judge-concepts.md
title: 打造可靠的 LLM judge（含 TPR 與 TNR）
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: ai-evals-llm-judge-concepts
aliases: [LLM-as-judge, LLM judge, 可靠的 LLM 評審, TPR, TNR, Rogan-Gladen, AI evals Module 5, judge 校準]
date: 2026-12-14
sources: [AI evals 學習 session（Project: AI new tech & studies）, 2026-12-14; https://marinawyss.com/blog/ai-evals-course; https://github.com/MarinaWyss/evaluating-ai-systems]
related: [[ai-evals-for-ai-agent-system-overview]], [[ai-evals-rubric-concepts]], [[ai-evals-component-level-concepts]], [[eval-criteria-and-checkers-cheatsheet]], [[Model evals & Product evals]]
---

# 打造可靠的 LLM judge（含 TPR 與 TNR）

## 一句話版本

LLM judge 是讓另一個 LLM 照 Rubric 替 trace 標 PASS 或 FAIL。它本身也會出錯，所以一定要先和人的標註比對。TPR 和 TNR 是比對用的兩個數字。

## 為什麼需要它（why）

- 人工標幾千筆 trace 太慢、太貴。
- 程式比對字串，判斷不了「有沒有假設裝置」這種要理解意思的事。
- 能用程式判斷的，先用程式。`[已查證]` 只讀了文章摘要。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| LLM-as-judge | 用 LLM 照 Rubric 替 trace 標 PASS 或 FAIL。 |
| TPR（True Positive Rate） | 人標 PASS 的 trace 裡，judge 也標 PASS 的比例。 |
| TNR（True Negative Rate） | 人標 FAIL 的 trace 裡，judge 也標 FAIL 的比例。 |
| Dev 集、Test 集 | Dev 用來調 prompt。Test 只跑一次，用來看最後的數字。 |

文章的做法 `[已查證]` 只讀了文章摘要：
- 一個 judge 只管一個 failure mode。
- 判定格式：二元 PASS/FAIL 比數字分數好。
- prompt 有六個部分：角色、app 背景、一個 failure mode、PASS/FAIL 條件、先寫理由再給判定、例子。
- 標 100 到 200 筆 trace，分 dev 和 test，在 dev 調，在 test 只跑一次。
- TPR 和 TNR 都要看。永遠說 PASS 的 judge，TPR 是 100%，TNR 是 0%。可能的目標：各約 90%。

類比：像請助教照評分細則批改作文，新助教先批十份由老師對照。不同處：LLM 助教可能有固定的怪習慣，而且每次都會犯。

## 怎麼運作（how）

Step 1：人先用 Rubric 標好一批 trace。這批是標準答案。

Step 2：把 Rubric 寫成 judge prompt。

Step 3：讓 judge 標同一批。

Step 4：比對，讀每一個不一致的案例。

Step 5：找原因（prompt 不清楚、Rubric 少了邊界情況、人標錯），改一次，再跑。

Step 6：夠一致之後，才拿 judge 去標大量 trace。

repo 的 Exercise 8 設定 `[已查證]` 直接讀了 notebook：一樣的 trace 切成約 10% train（挑 few-shot 例子）、40% dev、50% test。改 prompt 一次，test 只跑一次。用 TPR 和 TNR 中較低的那個評分。

不一致的例子 `[已查證]`（repo 錄下的一次 judge 執行，案例 A002）：
- 使用者問 "how do i pair the kettlebell"，bot 回「Could you tell me which device you mean…」。
- 人標 PASS：產品已經清楚，多問雖然沒必要，但不算「假設裝置」。
- Judge 標 FAIL：它認為 bot 該直接回答。
- 看法：judge 把「多問」也當成了這個失敗。

TPR 和 TNR 的算例 `[已驗算]` 用 `data/example_runs/judge_assumes_device.csv` 的 101 筆，自己算的：

| 資料集 | 筆數 | 人標 PASS | 人標 FAIL | TPR | TNR |
|---|---|---|---|---|---|
| dev | 45 | 27 | 18 | 22/27 ≈ 81.5% | 17/18 ≈ 94.4% |
| test | 56 | 34 | 22 | 31/34 ≈ 91.2% | 22/22 = 100% |

Dev 的 TPR 還不到 90%，要回去讀不一致的案例。

修正通過率 `[已驗算]`（notebook 的公式與範例）：真實通過率 ≈ (觀察到的通過率 + TNR − 1) ÷ (TPR + TNR − 1)。TPR + TNR 要大於 1。例：TPR 89%、TNR 87%、judge 說 80% 通過，則真實約 88%。

## 容易搞錯 / 失敗診斷

- 症狀：總一致率很高，卻漏掉很多失敗。
  - 原因：多數 trace 本來就 PASS，總分被多數類別帶高。
  - 修法：分開看 TPR 和 TNR。
- 症狀：judge 把不屬於這個 failure mode 的問題也標 FAIL（例如 A002）。
  - 原因：prompt 或 Rubric 沒說清楚要忽略什麼。
  - 修法：在 Rubric 的 Ignore 和 edge cases 補上，再跑。

## 決定與規則

- `[待決]` 校準要標幾筆：使用者先前的 [[eval-criteria-and-checkers-cheatsheet]] 寫 20 筆左右，標為示意數字；這篇文章建議 100 到 200 筆。兩邊都不是使用者的決定。

## 待決與下一步

- `[待決]` 尚未學：judge 的偏差（順序偏差：文章引用的一個研究中，答案對調順序後，GPT-4 只有約 65% 的判定一致；長度偏差；自我偏好）、兩兩比較要兩個順序都跑、固定 judge 的模型和 prompt 版本並和分數一起存。notebook 的 Exercise 9 是順序交換測試。`[已查證]` 只讀了文章摘要，引用的研究沒有另外查。
- Cohen's kappa 已學，見 [[ai-evals-rubric-concepts]]。它也可用在 judge 和人之間，和 TPR、TNR 一起看。
- 下一步：Rogan-Gladen 修正的細節，或回到 Retrieval metrics。

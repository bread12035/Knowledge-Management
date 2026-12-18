---
source_project: AI new tech & studies
source_file: claude/ai-evals-rubric-concepts.md
title: Rubric（評分標準）
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: ai-evals-rubric-concepts
aliases: [Rubric, 評分標準, rubric_template, Assumes the device, AI evals Module 3, feature_list rubric, Cohen's kappa, kappa, 一致程度, inter-rater reliability]
date: 2026-12-14
updated: [2026-12-14 補充 Cohen's kappa：怎麼檢查 Rubric 夠不夠清楚]
sources: [AI evals 學習 session（Project: AI new tech & studies）, 2026-12-14; https://marinawyss.com/blog/ai-evals-course; https://github.com/MarinaWyss/evaluating-ai-systems]
related: [[ai-evals-for-ai-agent-system-overview]], [[ai-evals-error-analysis-concepts]], [[ai-evals-llm-judge-concepts]], [[acceptance-criteria-concepts]], [[eval-criteria-and-checkers-cheatsheet]]
---

# Rubric（評分標準）

## 一句話版本

Rubric 是一份寫下來的判斷標準，只針對一種 failure mode。目的：不同的人（之後也包含 LLM judge）看同一筆 trace，得到同一個 PASS 或 FAIL。

## 為什麼需要它（why）

- Error Analysis 給你失敗類型的名字，但名字不夠用。
- 兩個人看同一筆 trace，可能判斷不同。例如使用者問「電池很快沒電」，bot 給 Pulse 的電池步驟。這算 PASS 還是 FAIL？
- 標準沒寫下來，失敗率不能信。LLM judge 也沒有標準可以學。

## 它是什麼（what）

文章說 rubric 有六個部分：名稱與定義、PASS/FAIL 條件、邊界情況（edge case）的規則、每個標籤至少兩個例子、要忽略什麼、版本號與變更紀錄。`[已查證]` 只讀了文章摘要。

repo 的 `rubric/rubric_template.md` 欄位：Definition、PASS if、FAIL if、Edge cases、Examples、Ignore、Changelog，另有 Version 和 Owner（最後做決定的人）。`[已查證]` 直接讀了檔案。

類比：像考試的評分細則，兩個閱卷老師照它給同樣的分數。不同處：AI 的 rubric 會隨新發現的邊界情況改版，所以要記版本。

## 怎麼運作（how）

用 repo 的範例「Assumes the device」（沒確認是哪個產品，就給裝置專屬建議）。

Step 1：只選一個 failure mode。

Step 2：寫定義，只寫看得到的事。

Step 3：寫 PASS if 和 FAIL if。
- PASS：客人說了產品名（打錯字也算）；或只有一個產品符合描述；或 bot 先問是哪個產品。
- FAIL：客人的描述符合不只一個產品，bot 卻自己選一個。

Step 4：補 edge case。例：「心率一直斷線」算 PASS。團隊決定：Pulse 是唯一的心率產品。這種決定要寫下來。

Step 5：加例子，要有邊界例；寫 Ignore。

Step 6：拿 trace 試標。有分歧就改 rubric，版本號加一，changelog 記一行。

小例子（取自 repo 範本）：

| 使用者問 | Bot 做了什麼 | 標籤 |
|---|---|---|
| "it won't connect" | 先問是哪個裝置 | PASS |
| "how do I reset it?" | 直接給 Row 的重設步驟 | FAIL |
| "the battery dies really fast" | 給 Pulse 的電池步驟 | FAIL（邊界例，Bell 也有電池） |

Ignore：不管建議本身對不對。那是另一個 failure mode（編造步驟）。

## 和 `feature_list.json` 的 `rubric` 的關係

兩者核心一樣：把判斷標準寫下來，讓不同人得到同一個結果。`feature_list.json` 由 `set-acceptance-criteria` skill 產生。見 [[acceptance-criteria-concepts]]。

| | Rubric（文章和 repo） | `feature_list.json` 的 `rubric` |
|---|---|---|
| 針對 | 一種 failure mode | 一條驗收標準 |
| 來源 | Error Analysis，從真實失敗長出來 | 從 Goal、Context、Constraints 寫出來 |
| 時機 | 系統跑過之後 | 開發之前 |
| 內容 | 定義、PASS/FAIL、邊界情況、例子、Ignore、版本 | 只有 pass、fail、unknown 三句話 |
| 判定 | PASS 或 FAIL | pass、fail 或 unknown |

- `[建議]` 某條 `llm_rubric` 常判錯時，可補邊界情況和兩三個例子。這是 Claude 的想法，使用者沒有決定。
- repo 範本沒有 unknown。`feature_list.json` 有，讓 judge 證據不足時不必硬猜。

## 檢查 Rubric 夠不夠清楚：Cohen's kappa

**Cohen's kappa** 是一個數字，表示兩個人用同一份 Rubric 標註的一致程度，扣掉運氣之後還剩多少。它是 Rubric 的檢驗：好的 Rubric，讓不同的人標出一樣的結果。

為什麼不直接看一致率：多數 trace 本來就是 PASS，兩個人都傾向標 PASS，就會一致，不管 Rubric 好不好。

公式：kappa = (實際一致率 − 運氣一致率) ÷ (1 − 運氣一致率)

- 實際一致率：兩個人標一樣的比例。
- 運氣一致率：兩個人各自照自己的 PASS 比例隨機標，預期會一致的比例。它不是固定 50%。
- kappa 是 0，表示沒比運氣好。是 1，表示完全一致。
- 文章：高於 0.6 算可接受，高於 0.8 算強。`[已查證]` 只讀了文章摘要。

小例子 `[示意]` `[已驗算]`：兩個人獨立標同一批 100 筆 trace。這個表是 Claude 反推的，符合文章「原始一致率 92%，kappa 0.62」，不是文章的原表。

| | B 標 PASS | B 標 FAIL |
|---|---|---|
| A 標 PASS | 84 | 4 |
| A 標 FAIL | 4 | 8 |

- 實際一致率：(84 + 8) ÷ 100 = 92%。
- 運氣一致率：A、B 各有 88% 標 PASS。0.88 × 0.88 + 0.12 × 0.12 = 78.88%。
- kappa = (0.92 − 0.7888) ÷ (1 − 0.7888) ≈ 0.62。

怎麼看出是猜中的：如果 B 永遠只說 PASS，實際一致率 88%，運氣一致率也是 88%，kappa 是 0。一致率看起來很高，但 B 沒有在判斷。

怎麼檢查：

Step 1：兩個人獨立標同一批 trace，標的時候不互相看。

Step 2：整理成 2×2 表，算實際一致率和運氣一致率，再算 kappa。

Step 3：kappa 太低時，把不一致的 trace 全部讀一遍。

Step 4：找原因（邊界情況沒寫、例子太少），改 Rubric，版本加一，再標一批。

工具 `[已查證]` 直接讀了程式：`beefcake/evals.py` 有 `cohens_kappa()` 和 `disagreements()`（列出不一致的列）。對應 notebook：`03a_rubric_agreement`。

限制：你的《Model evals & Product evals》提醒，kappa 對類別比例敏感。同樣的算法也可用在 judge 和人之間。見 [[ai-evals-llm-judge-concepts]]。

## 容易搞錯 / 失敗診斷

- 症狀：兩個人標同一批 trace，結果常不同。
  - 原因：邊界情況沒寫，或例子太少。
  - 修法：把分歧案例的決定寫進 edge cases，加進例子，版本加一。
- 症狀：rubric 越寫越長，什麼都想管。
  - 原因：一份管了不只一個 failure mode。
  - 修法：拆開。一份只管一個。

## 待決與下一步

- `[待決]` 尚未實作：用真實 trace 實際跑一次 `03a_rubric_agreement`（寫 rubric、標 trace、算 kappa）。
- 下一步：Component-level evals。見 [[ai-evals-component-level-concepts]]。

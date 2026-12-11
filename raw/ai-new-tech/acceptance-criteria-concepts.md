---
source_project: AI new tech & studies
source_file: claude/acceptance-criteria-concepts.md
title: Acceptance criteria（驗收標準）
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: acceptance-criteria-concepts
aliases: [acceptance criteria, 驗收標準, 完成標準, definition of done, feature list, feature_list.json, underspecification, 規格不足]
date: 2026-12-09
updated: [2026-12-10 寫標準與 checker 的細節移到 [[eval-criteria-and-checkers-cheatsheet]]；加入 [[eval-standard-setting-pattern]] 的連結]
sources: [https://claude.ai/code/session_01BNEgqAvDd3MGzZfYrpJ7Ee]
related: [[eval-criteria-and-checkers-cheatsheet]], [[eval-standard-setting-pattern]], [[Model evals & Product evals]], [[Agent 七種 Orchestration Pattern 整理]], [[Structure of agent system]]
---

# Acceptance criteria（驗收標準）

## 一句話版本

Acceptance criteria 是把「做好」拆成一條一條、能回答 pass 或 fail 的句子。

## 為什麼需要它（why）

- 你知道「做好」長什麼樣子。Agent 只看得到你寫的字。
- 中間的缺口，agent 會自己猜。猜錯了，你就覺得它沒做好。這個問題叫 underspecification（規格不足）。
- 長任務的 agent，每個新 session 開始時沒有前一個 session 的記憶。完成的定義如果只存在對話裡，對話結束它就消失。`[已查證]` [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- 規格不足時讓 agent 能跟使用者互動，表現最多進步 74%。`[已查證]` Ambig-SWE，arXiv 2502.13069，只讀了摘要。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Acceptance criteria | 一條可以回答 pass 或 fail 的句子。 |
| Feature list | 一份 acceptance criteria 的清單，存成檔案。Anthropic 用 JSON。 |
| Goal、Context、Constraints | 任務描述的三塊：目標、背景、限制。`[已查證]` AM-Bench 的分法，arXiv 2610.18090，只讀了搜尋摘要。 |
| checker | 每一條標準由誰檢查：`code`（腳本）、`llm_rubric`（LLM judge）、`human`（人）。 |
| Evaluator | 負責跑所有 checker、更新 `passes` 的角色。 |
| `passes` | 完成旗標。起始是 `false`。 |
| Sprint contract | 開工前，寫程式的一方和 evaluator 談定「done」是什麼。 |

Anthropic 的 feature list 每一項有四個欄位：`category`、`description`（一行行為）、`steps`（測試步驟）、`passes`。`[已查證]` 本 note 的範例另外加了 `checker`。

## 怎麼運作（how）

Step 1：從 Goal、Context、Constraints 寫出標準。一條只寫一個行為。

Step 2：不清楚的地方，agent 先反問你，再動手。

Step 3：存成檔案。所有 `passes` 從 `false` 開始。寫程式的 agent 只能改 `passes`，不能刪除或修改條目。`[已查證]` Anthropic 的 claude.ai clone 例子有 200 多項，起始全部是 failing。

Step 4：Evaluator 逐條跑 checker。有證據才把 `passes` 改成 `true`。

小例子 `[示意]`：

- 輸入（一條標準）：

```json
{
  "id": "F01",
  "description": "輸出表含下月預測值與 80% 區間",
  "steps": [
    "執行 python forecast.py --month 2027-01",
    "讀取 output/forecast.csv",
    "確認欄位 pred、low80、high80 存在且沒有空值"
  ],
  "checker": "code",
  "passes": false
}
```

- 輸出：指令跑完，三個欄位都存在，沒有空值。`passes` 改成 `true`。

寫標準的規則、steps 的寫法、checker 的選法與檢查，見 [[eval-criteria-and-checkers-cheatsheet]]。

Eval 標準設定的三處（題庫、grader、決策閘門），見 [[eval-standard-setting-pattern]]。

## 決定與規則

- `[決定]` 建立 `set-acceptance-criteria` skill。它放在 grillme 之後、system design 之前。grillme 和 system design 不放進這個 skill。
- `[決定]` 標準分兩部分：功能面、系統面。兩部分合計不超過 20 條。完成後逐條詢問 description、steps、checker，由使用者認可。
- `[決定]` 把這個 skill 放進 `ryan-coding-skills`，位置在 grillme 之後、`plan-system-design` 之前。
- `[建議]` 在 `ryan-coding-skills` 裡做成階段 1 的第二步（1b）。`passes` 在測試與驗證階段，依證據更新。

## 容易搞錯 / 失敗診斷

- 誤解：`checker` 就是 evaluator agent。
  - 原因：`code` 這種 checker 只是腳本，不是 agent。
  - 正確：Evaluator 是「跑所有 checker 的角色」。`checker` 是「每一條標準的檢查方法」。
- 誤解：只在最後評分。
  - Anthropic 的 harness 設計裡，evaluator 每個 sprint 評一次。`[已查證]` [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
  - 但 Opus 4.6 的版本拿掉了 sprint 和逐 sprint 評分，只留結尾一次評分。`[已查證]` 同上，只讀了摘要。
- 誤解：標準要一次寫完。
  - 人要看到結果，才知道自己的標準是什麼。這叫 criteria drift（標準漂移）。
  - 做法：先寫幾條，跑一次，看到失敗就加一條。見 [[Model evals & Product evals]]。
- 誤解：標準可以寫「怎麼做」。
  - 標準只寫結果。技術與架構是 system design 的工作。

## 待決與下一步

- `[待決]` 要不要有獨立、乾淨 context 的 evaluator agent。目前 `ryan-coding-skills` 的設計是同一個 agent 依證據更新 `passes`。乾淨 context 的好處見 [[Agent 七種 Orchestration Pattern 整理]] 的 Pattern 1。
- `[待決]` 對 `ryan-coding-skills` 的修改（1b 位置、`passes` 更新時機）要不要採用。
- 下一步：學習怎麼挑要人工標註的案例，讓題庫和標註代表真實使用者。

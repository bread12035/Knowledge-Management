---
source_project: AI new tech & studies
source_file: claude/gepa-reflective-prompt-evolution-concepts.md
title: GEPA：讀執行紀錄、用文字檢討、改 prompt
first_exported: 2027-01-02
updated: 2027-01-02
---
---
name: gepa-reflective-prompt-evolution-concepts
aliases: [GEPA, Genetic-Pareto, reflective prompt evolution, prompt 演化]
date: 2026-12-31
sources: ["SDFT 與 prompt 改進對話, 2026-12-31", "https://arxiv.org/html/2507.19457"]
related: [[teacher-explain-prompt-optimization-pattern]] [[meta-harness-vs-harness2-comparison]]
---

# GEPA：讀執行紀錄、用文字檢討、改 prompt

## 一句話版本
LLM 讀失敗紀錄和回饋，改寫 prompt。保留多個各有強項的版本。模型權重不動。`[已查證]`

## 為什麼需要它（why）
- 只給分數，看不出哪裡錯。
- 只改目前分數最高的版本，容易卡住。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Reflection LM | 讀紀錄、寫新指令的模型 |
| Feedback | 分數加文字，例如哪條 rubric 沒過 |
| Candidate pool | 保存多個 prompt 版本的清單 |
| Pareto selection | 只要在某一題最好，這個版本就有機會被留下挑選 |
| Module | 系統裡一段可單獨改的 prompt |
| Merge | 把兩個版本各自改好的部分合起來 |

## 怎麼運作（how）`[已查證]`
訓練題分兩組：feedback 組用來檢討，pareto 組用來挑版本。

- Step 1：從版本清單挑一個，挑一段 prompt。
- Step 2：在 feedback 組抽幾題跑。論文實驗用 3 題。
- Step 3：Reflection LM 讀 prompt、紀錄、分數、回饋，寫新指令。
- Step 4：這幾題的平均分數進步，才往下。
- Step 5：在整個 pareto 組評分，加進版本清單。
- Step 6：重複到預算用完。回傳 pareto 組平均最高的版本。
- 偶爾做 Merge。

小例子（示意）：
- 回饋（輸入）：「沒有附條文出處。」
- 新指令（輸出）：「回答後附上條文出處。」

## 容易搞錯 / 失敗診斷
- 「GEPA 不會過擬合」：不對。只能減少。要用 held-out set 驗收。
- 大部分預算花在整組驗證上。
- Merge 不一定有幫助。論文中一個模型變好，另一個變差。
- 和範例解釋法的差別：範例解釋法從答對的老師學。GEPA 從執行紀錄和回饋學，並保留多個版本。
- 和 SDFT 的差別：SDFT 改權重。GEPA 只改 prompt。

## 決定與規則
- `[決定]` 加進 skill `agent-harness-training-meta-square`，和 SDFT 想法（範例解釋法）放在同一個選擇。

## 待決與下一步
- `[未查證]` 在內部系統的效果，還沒實測。
- `[未查證]` 本 note 依論文網頁的摘要式讀取，且只讀到前半部。
- 程式：https://github.com/gepa-ai/gepa
- 下一步：Pareto front（沒有任何版本在每一題都贏過它的那些版本）。

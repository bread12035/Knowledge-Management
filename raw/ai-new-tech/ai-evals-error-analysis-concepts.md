---
source_project: AI new tech & studies
source_file: claude/ai-evals-error-analysis-concepts.md
title: Error Analysis（錯誤分析）：讀 trace，找出 bot 怎麼壞
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: ai-evals-error-analysis-concepts
aliases: [Error Analysis, 錯誤分析, open coding, axial coding, failure mode, AI evals Module 2, 讀 trace]
date: 2026-12-14
sources: [AI evals 學習 session（Project: AI new tech & studies）, 2026-12-14; https://marinawyss.com/blog/ai-evals-course; https://github.com/MarinaWyss/evaluating-ai-systems]
related: [[ai-evals-for-ai-agent-system-overview]], [[ai-evals-why-hard-to-evaluate-concepts]], [[ai-evals-rubric-concepts]], [[error-analysis-and-red-team-pattern]], [[Model evals & Product evals]]
---

# Error Analysis（錯誤分析）：讀 trace，找出 bot 怎麼壞

## 一句話版本

先讀真實的 trace，每筆寫一句筆記，再歸類計數，找出最常見、最傷人的失敗類型。然後才決定要測什麼。

## 為什麼需要它（why）

- 不知道 AI 會怎麼壞，就不知道要測什麼。
- 憑想像寫的測試，常測錯地方。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Trace | 一次對話的完整紀錄：問題、檢索到的文件、回答。 |
| Failure mode（失敗類型） | 一種固定的錯誤類型，有名字和定義。 |
| Open coding | 每筆 trace 寫一句自由筆記。沒問題就寫 PASS。先不修。 |
| Axial coding | 把相似的筆記合成一個 failure mode，並計數。 |

## 怎麼運作（how）

流程來自文章 Module 2 `[已查證]` 只讀了文章摘要：

Step 1：收集約 100 個真實或模擬的使用者問題。讓 bot 回答，存完整 trace（含檢索到的文件和 prompt）。

Step 2：Open coding。每筆一句筆記。先不修任何東西。

Step 3：Axial coding。把筆記分成 failure mode，各取名字，數次數。

Step 4：排優先順序。看「多常發生」「多傷人」「會不會被抓到」。

Step 5：再讀新的 trace，直到不再出現新類型。

小例子：

- 輸入：T01，使用者問 "how do I reset it?"，bot 直接給 Row 的重設步驟。
- Open coding 筆記：「沒問是哪個產品，就給 Row 的步驟」。
- Axial coding：歸入 failure mode「Assumes the device」（repo 的 rubric 用這個名字）。
- 文章的 25 筆範例中，「invented policy」出現在 8 筆。

## 和 `fail-cases-error-analysis` skill 的關係

核心做法幾乎一樣：open coding → axial coding → 計數 → 決定要測什麼。差別在起點和終點。

| | 文章 Module 2 | `fail-cases-error-analysis` skill |
|---|---|---|
| 起點 | 自己收集問題、跑 bot、存 trace | 使用者先提供失敗案例。沒有就不開始 |
| 筆記 | 沒問題寫 PASS | 只讀失敗案例 |
| 夠不夠用 | 分輪讀到沒有新類型 | 約七成建分類，剩下的驗證有沒有新類別 |
| 終點 | 優先順序 | 測試規格（`code`、`llm_rubric`、`human`）加報告 |

## 決定與規則

- `[決定]` 約七成案例建分類、剩下的驗證；失敗的測試重跑 3 次。這是 [[error-analysis-and-red-team-pattern]] 已記錄的決定，本 session 沒有重新決定。
- 出處：該 skill 的流程出自使用者的《Model evals & Product evals》第 10 節。該節標為一般知識（Hamel Husain 與 Shreya Shankar 的做法），沒有網址。`[未查證]` 文章是否引用同一組人，沒有查證，也沒讀文章的參考清單。

## 容易搞錯 / 失敗診斷

- 誤解：去重就是丟掉重複的。
  - 正確：合併同類，保留次數。次數決定先修哪一項。
- 誤解：open coding 時順手修問題。
  - 正確：先全部讀完、分完類，再修。
- 誤解：先設好檢查表再讀。
  - 正確：類別從資料長出來。

## 待決與下一步

- `[待決]` 尚未學：用 LLM 組合出合成問題的做法（先選維度，再組合，再分開生成問題）；針對會採取行動的 app 的五類錯誤（judgment、groundedness、execution、completion、propagation）。`[已查證]` 只讀了文章摘要。
- 下一步：Rubric。見 [[ai-evals-rubric-concepts]]。

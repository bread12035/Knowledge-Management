---
raw: raw/ai-new-tech/ai-evals-error-analysis-concepts.md
raw_sha256: fef2663550fcc882bdada54281736e80733fd4102a6d3180912cfe783093c124
source: ai-new-tech
title: Error Analysis（錯誤分析）：讀 trace，找出 bot 怎麼壞
generated: 2026-12-27
---
# Error Analysis（錯誤分析）：讀 trace，找出 bot 怎麼壞（note）

## 一句話
先讀真實 trace、每筆寫一句筆記（open coding），再歸類成 failure mode 並計數（axial coding），找出最常見、最傷人的失敗類型，之後才決定要測什麼。

## 主張
原文證據標記對應：`[已查證]`（原文註明只讀了 Marina Wyss 部落格文章的摘要）→ {第三方}；`[決定]`（原文註明是 error-analysis-and-red-team-pattern 已記錄的決定）→ {使用者決定}；`[未查證]` → {我的判斷}；`[待決]` → {OPTIONAL}；原文標為「小例子」的段落 → {示意}；原文未另外標記的段落 → {討論結論}。原文來源為 2026-12-14 的 AI evals 學習 session。

### 為什麼需要它（why）
- 不知道 AI 會怎麼壞，就不知道要測什麼 {討論結論} (why)
- 憑想像寫的測試常測錯地方；類別要從資料長出來 {討論結論} (why)

### 它是什麼（what）
- Trace 是一次對話的完整紀錄：問題、檢索到的文件、prompt、回答 {討論結論} (what)
- Failure mode（失敗類型）是一種固定的錯誤類型，有名字和定義 {討論結論} (what)
- Open coding：每筆 trace 寫一句自由筆記，沒問題就寫 PASS，先不修 {討論結論} (what)
- Axial coding：把相似的筆記合成一個 failure mode，並計數 {討論結論} (what)

### 怎麼運作（how）
- 流程來自 AI evals 課程文章的 Module 2，但只讀了文章摘要 {第三方} (how)
- Step 1：收集約 100 個真實或模擬的使用者問題，讓 bot 回答，存完整 trace（含檢索文件和 prompt）{第三方} (how)
- Step 2：open coding，每筆一句筆記，先不修任何東西 {第三方} (how)
- Step 3：axial coding，把筆記分成 failure mode，各取名字、數次數 {第三方} (how)
- Step 4：依「多常發生」「多傷人」「會不會被抓到」三個面向排優先順序 {第三方} (how)
- Step 5：再讀新的 trace，直到不再出現新類型（飽和）{第三方} (how)
- 例：T01 使用者問 "how do I reset it?"，bot 沒問是哪個產品就給 Row 的重設步驟，歸入 failure mode「Assumes the device」（repo rubric 的名字）{示意} (how)
- 文章的 25 筆範例中，「invented policy」出現在 8 筆 {討論結論} (how)

### 和 `fail-cases-error-analysis` skill 的關係
- 兩者核心相同：open coding → axial coding → 計數 → 決定要測什麼；差別在起點和終點 {討論結論} (skill 關係)
- 起點：文章是自己收集問題、跑 bot、存 trace；skill 要使用者先提供失敗案例，沒有就不開始 {討論結論} (skill 關係)
- 筆記：文章對沒問題的 trace 寫 PASS；skill 只讀失敗案例 {討論結論} (skill 關係)
- 夠不夠用：文章分輪讀到沒有新類型；skill 用約七成案例建分類、剩下的驗證有沒有新類別 {討論結論} (skill 關係)
- 終點：文章停在優先順序；skill 產出測試規格（`code`、`llm_rubric`、`human`）加報告 {討論結論} (skill 關係)

### 決定與規則
- 約七成案例建分類、剩下三成驗證；失敗的測試重跑 3 次；此決定已記錄在 error-analysis-and-red-team-pattern，本 session 沒有重新決定 {使用者決定} (決定與規則)
- `fail-cases-error-analysis` skill 的流程出自使用者的《Model evals & Product evals》第 10 節，該節標為一般知識（Hamel Husain 與 Shreya Shankar 的做法），沒有網址 {討論結論} (決定與規則)
- 文章是否引用同一組人（Hamel Husain、Shreya Shankar）沒有查證，也沒讀文章的參考清單 {我的判斷} (決定與規則)

### 容易搞錯 / 失敗診斷
- 去重不是丟掉重複的，而是合併同類、保留次數；次數決定先修哪一項 {討論結論} (失敗診斷)
- open coding 時不順手修問題；先全部讀完、分完類，再修 {討論結論} (失敗診斷)
- 不先設好檢查表再讀；類別從資料長出來 {討論結論} (失敗診斷)

### 待決與下一步
- 尚未學：用 LLM 組合合成問題的做法（先選維度，再組合，再分開生成問題）{OPTIONAL} (待決)
- 尚未學：會採取行動的 app 的五類錯誤：judgment、groundedness、execution、completion、propagation；這部分也只讀了文章摘要 {OPTIONAL} (待決)
- 下一步是 Rubric（ai-evals-rubric-concepts）{討論結論} (待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：error-analysis-loop（同一流程，最直接對應）、red-team-eval（上線前紅軍，搭配 error analysis）、ai-evaluation（主題總覽）、golden-dataset（failure 回填題庫、約 100 筆 trace）、eval-criteria-checkers（測試規格的 code / llm_rubric / human 三類 checker）、grader-alignment（下一步 rubric 與 judge 校準）、two-layer-judge-check、golden-regression-gate（修好的失敗進回歸集）
- 原文提到但 wiki 尚無對應頁：ai-evals-for-ai-agent-system-overview、ai-evals-why-hard-to-evaluate-concepts、ai-evals-rubric-concepts、error-analysis-and-red-team-pattern、Model evals & Product evals、合成問題生成（維度組合）、agentic app 五類錯誤（judgment、groundedness、execution、completion、propagation）
- system-design：事故檢討（postmortem）的分類與計數、log / trace 驅動的除錯、從失敗案例寫回歸測試、acceptance-criteria（測試規格）、deterministic-over-llm（能用 code 檢查就不用 LLM）

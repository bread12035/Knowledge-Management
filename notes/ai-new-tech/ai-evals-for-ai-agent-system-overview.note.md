---
raw: raw/ai-new-tech/ai-evals-for-ai-agent-system-overview.md
raw_sha256: 622e5ddae3dd4c0062cd2acb2cd92d5051946ce7880daf6c3d47e33c170c64d9
source: ai-new-tech
title: AI evals for AI agent system：統整
generated: 2026-12-27
---
# AI evals for AI agent system：統整（note）

## 一句話
評估 AI 系統的順序是：先讀真實失敗（Error Analysis），把失敗寫成 Rubric，再用 Component-level evals 找出壞在哪一段，最後用 LLM judge 大量標註，並用人工標註（TPR、TNR）驗證 judge。

## 主張
原文證據標記對應：`[已查證]` 且原文寫明直接讀了 repo 檔案 → {原文}；`[已查證]` 但原文註明只讀了網頁摘要 → {第三方}；`[決定]`（原文寫明是使用者列出的順序）→ {使用者決定}；`[待決]` → {OPTIONAL}；無標記 → {討論結論}。原文章節沒有編號，以章節名稱標示。

### 為什麼需要它（why）
- AI 系統輸出不固定、沒有唯一正解、出錯不報錯，所以不能只用傳統測試 {討論結論} (why)
- Evals 的目標是從「它好像還行」走到「有可信的數字」 {討論結論} (why)

### 它是什麼（what）
- 主要來源是 marinawyss.com/blog/ai-evals-course 的長篇課程式指南（約 53 分鐘），只讀了網頁摘要，沒讀全文與約 60 個參考來源 {第三方} (what)
- 練習 repo 是 `MarinaWyss/evaluating-ai-systems`（systems 有 s），README、rubric 範本、notebook 說明與資料檔都直接讀過 {原文} (what)
- 範例主角是虛構公司 BeefCake Fitness 的客服 bot，回答 Row、Bell、Pulse、Coach 四個產品；文件與 FAQ 自己寫，所以容易判斷 bot 是否編造 {原文} (what)
- Bot 有三個版本：v1 是 RAG bot；v2 是有工具的 agent（搜尋文件、查訂單、開退貨、查保固、轉人工）；v3 是 router 把問題交給「裝置支援」或「訂單與帳務」兩個 agent {原文} (what)
- 文章的四階段循環是 observe、benchmark、evaluate、improve {第三方} (what)

### 怎麼運作（how）：五個主題的關係
- 五個主題對應文章 Module 1 到 5：為什麼難評估（無 notebook）、Error Analysis（`02_error_analysis`）、Rubric 含 Cohen's kappa（`03a`、`03b`）、Component-level evals（`04_component_evals`）、LLM judge（`05_llm_judge`） {討論結論} (how)
- Error Analysis 是讀 trace、歸類計數，找出失敗類型 {討論結論} (how)
- Rubric 把一種失敗寫成可重複判斷的標準，並用 Cohen's kappa 檢查兩位標註者是否真的一致 {討論結論} (how)
- Component-level evals 分段檢查，找出失敗發生在哪一段 {討論結論} (how)
- 可靠的 LLM judge 用 TPR、TNR 驗證 judge 與人的一致程度 {討論結論} (how)
- 資料流：Error Analysis 產出失敗類型 → 每個失敗類型寫成一份 Rubric → 人用 Rubric 標一批 trace → Component-level evals 定位失敗段落 → LLM judge 照 Rubric 大量標註並以 TPR、TNR 驗證 {討論結論} (how)

### 和既有 skill 與 note 的關係
- `fail-cases-error-analysis` skill 對應 Module 2 的後半段：已有失敗案例時做歸類、計數、寫測試規格 {討論結論} (關係)
- `set-acceptance-criteria` skill 的 `docs/feature_list.json`（steps、checker、rubric）是開發前寫的簡短版 Rubric {討論結論} (關係)
- `checker` 的三種值 `code`、`llm_rubric`、`human` 是評分方式的選擇 {討論結論} (關係)
- `red-team-error-analysis` skill 用於上線前製造失敗 {討論結論} (關係)
- 「Model evals & Product evals」note 有 Cohen's kappa、McNemar、順序交換等統計工具，是這份統整之後要補的部分 {討論結論} (關係)

### 決定與規則
- 學習順序是：為什麼難評估 → Error Analysis → Rubric → Component-level evals → LLM judge {使用者決定} (決定與規則)
- Retrieval metrics 何時補還沒決定；Cohen's kappa 已補在 rubric 那份 note {OPTIONAL} (決定與規則)

### 容易搞錯 / 失敗診斷
- Repo 名稱是 `evaluating-ai-systems`，不是 `evaluating-ai-system`；文章網址是 `marinawyss.com`，不是 `marrinawyss.com` {討論結論} (失敗診斷)
- Repo 的 trace 中問題與檢索是真實的，回答是手寫的（標為 `curated`），所以每個人看到同樣的失敗 {討論結論} (失敗診斷)

### 待決與下一步
- 尚未學：Retrieval metrics、Groundedness、Tool-call 檢查、judge 的偏差與版本管理、Rogan-Gladen 修正的細節 {OPTIONAL} (待決)
- Module 6 只讀過摘要，內容含多 agent 系統與 router、用 OpenTelemetry 與 Arize Phoenix 記錄 trace、多輪測試、MAST 失敗分類（14 種，分三大類）、上線後抽樣 1% 到 10% 流量、護欄、CI 閘門 {第三方} (待決)
- CI 閘門的陷阱：整體通過率門檻可能掩蓋單項失敗 {第三方} (待決)
- Module 7 的改進循環（只讀過摘要）：先寫假設，再依「資料 → prompt → 工具 → 模型 → 設定」的順序介入 {第三方} (待決)
- Module 6 與 7 最貼近 AI agent system，還沒開始；下一步是 Retrieval metrics 或 Module 6 的 agent 評估 {OPTIONAL} (待決)

## 變更
- （首次產生）

## 候選連結
- ai-evaluation（topic：本文是同一主題的學習地圖）
- error-analysis-loop、grader-alignment、eval-criteria-checkers、acceptance-criteria、golden-dataset
- primary-guardrail-gate（CI 閘門與「整體通過率掩蓋單項失敗」）
- red-team-eval、paired-test、two-layer-judge-check、agent-orchestration-patterns（v3 router 多 agent）
- System design：golden-regression-gate（CI 閘門擋退步）、bridge golden-dataset-x-golden-regression-gate
- System design 概念：分段檢查對應 seam / 模組邊界測試（state-machine-ownership 的 seam 測試）；trace 記錄（OpenTelemetry）對應 trigger-audit-log 式的可觀測紀錄

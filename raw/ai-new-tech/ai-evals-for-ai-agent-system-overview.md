---
source_project: AI new tech & studies
source_file: claude/ai-evals-for-ai-agent-system-overview.md
title: AI evals for AI agent system：統整
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: ai-evals-for-ai-agent-system-overview
aliases: [AI evals for AI agent system, AI evals 統整, AI Evals Full Course, evaluating-ai-systems, BeefCake 課程, AI evals 學習地圖]
date: 2026-12-14
sources: [AI evals 學習 session（Project: AI new tech & studies）, 2026-12-14; https://marinawyss.com/blog/ai-evals-course; https://github.com/MarinaWyss/evaluating-ai-systems]
related: [[ai-evals-why-hard-to-evaluate-concepts]], [[ai-evals-error-analysis-concepts]], [[ai-evals-rubric-concepts]], [[ai-evals-component-level-concepts]], [[ai-evals-llm-judge-concepts]], [[acceptance-criteria-concepts]], [[eval-criteria-and-checkers-cheatsheet]], [[eval-standard-setting-pattern]], [[error-analysis-and-red-team-pattern]], [[Model evals & Product evals]]
---

# AI evals for AI agent system：統整

## 一句話版本

評估 AI 系統的順序是：先讀真實的失敗，把失敗寫成標準（Rubric），再分段檢查哪一段壞了，最後用 LLM judge 大量標註，並用人工標註驗證 judge。

## 為什麼需要它（why）

- AI 系統輸出不固定、沒有唯一正解、出錯不報錯，不能用傳統測試。
- 要有一條從「它好像還行」到「我有可信的數字」的路。

## 它是什麼（what）

資料來源：

- 文章：marinawyss.com/blog/ai-evals-course。長篇課程式指南，約 53 分鐘。`[已查證]` 只讀了網頁摘要，沒讀全文，沒讀約 60 個參考來源。
- Repo：MarinaWyss/evaluating-ai-systems（注意是 systems，有 s）。文章的練習都在這裡。`[已查證]` 直接讀了 README、rubric 範本、notebook 說明和資料檔。
- 主角：BeefCake Fitness，一間虛構的居家健身器材公司，客服 bot 回答 Row、Bell、Pulse、Coach 四個產品的問題。文件和 FAQ 是自己寫的，所以容易判斷 bot 有沒有編造。

Bot 的三個版本 `[已查證]`：

| 版本 | 內容 |
|---|---|
| v1 | RAG bot：檢索文件，再回答 |
| v2 | 一個有工具的 agent：搜尋文件、查訂單、開退貨、查保固、轉人工 |
| v3 | 一個 router，把問題交給「裝置支援」或「訂單與帳務」兩個 agent |

文章的四階段循環：observe、benchmark、evaluate、improve。`[已查證]` 只讀了摘要。

## 怎麼運作（how）：五個主題的關係

| 主題 | 文章 Module | Repo notebook | 一句話 | 本專案 note |
|---|---|---|---|---|
| 為什麼難評估 | 1 | 無 | 輸出不固定、沒有唯一正解、壞掉不報錯 | [[ai-evals-why-hard-to-evaluate-concepts]] |
| Error Analysis | 2 | `02_error_analysis` | 讀 trace，歸類計數，找出失敗類型 | [[ai-evals-error-analysis-concepts]] |
| Rubric（含 Cohen's kappa） | 3 | `03a`、`03b` | 把一種失敗寫成可重複判斷的標準，並用 kappa 檢查兩人是否真的一致 | [[ai-evals-rubric-concepts]] |
| Component-level evals | 4 | `04_component_evals` | 分段檢查，找出哪一段壞了 | [[ai-evals-component-level-concepts]] |
| 可靠的 LLM judge | 5 | `05_llm_judge` | 用 TPR、TNR 驗證 judge 和人的一致程度 | [[ai-evals-llm-judge-concepts]] |

資料怎麼流動：

Step 1：Error Analysis 產出失敗類型。

Step 2：每個失敗類型寫成一份 Rubric。

Step 3：人用 Rubric 標一批 trace。

Step 4：Component-level evals 告訴你每個失敗在哪一段。

Step 5：LLM judge 照 Rubric 大量標註，TPR 和 TNR 驗證它。

## 和你已有的 skill 與 note 的關係

| 你的東西 | 對應 |
|---|---|
| `fail-cases-error-analysis` skill | Module 2 的後半段：已有失敗案例，做歸類、計數、寫測試規格 |
| `set-acceptance-criteria` skill 的 `docs/feature_list.json`（steps、checker、rubric） | Rubric 的簡短版，在開發前寫。見 [[acceptance-criteria-concepts]] |
| `checker`：`code`、`llm_rubric`、`human` | 評分方式的選擇。見 [[eval-criteria-and-checkers-cheatsheet]] |
| `red-team-error-analysis` skill | 上線前製造失敗。見 [[error-analysis-and-red-team-pattern]] |
| [[Model evals & Product evals]] | 有 Cohen's kappa、McNemar、順序交換等，是這份統整後面要補的統計工具 |

## 決定與規則

- `[決定]` 學習順序：為什麼難評估 → Error Analysis → Rubric → Component-level evals → LLM judge。這是使用者列出的順序。
- `[待決]` Retrieval metrics 還沒學，什麼時候補，還沒決定。Cohen's kappa 已補，放在 [[ai-evals-rubric-concepts]]。

## 容易搞錯 / 失敗診斷

- repo 名稱是 `evaluating-ai-systems`，不是 `evaluating-ai-system`。
- 文章網址是 `marinawyss.com`，不是 `marrinawyss.com`。
- repo 的 trace：問題和檢索是真實的，回答是手寫的（標為 `curated`），所以每個人看到同樣的失敗。

## 待決與下一步

- `[待決]` 尚未學：Retrieval metrics；Groundedness；Tool-call 檢查；judge 的偏差與版本管理；Rogan-Gladen 修正的細節。
- `[待決]` 尚未學 Module 6 和 7（只讀了文章摘要）：多 agent 系統與 router、用 OpenTelemetry 和 Arize Phoenix 記錄 trace、多輪測試、MAST 失敗分類（14 種，分三大類）、上線後抽樣 1% 到 10% 的流量、護欄、CI 閘門（提醒：整體通過率門檻可能掩蓋單項失敗）；Module 7 的改進循環（先寫假設，再依「資料 → prompt → 工具 → 模型 → 設定」的順序介入）。
- `[待決]` Module 6 和 7 是最貼近「AI agent system」的部分，還沒開始。
- 下一步：Retrieval metrics，或 Module 6 的 agent 評估。

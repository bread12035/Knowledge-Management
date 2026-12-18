---
source_project: AI new tech & studies
source_file: claude/ai-evals-why-hard-to-evaluate-concepts.md
title: 為什麼 AI 系統難以評估
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: ai-evals-why-hard-to-evaluate-concepts
aliases: [為什麼 AI 系統難以評估, AI evals Module 1, silent failure, non-deterministic, BeefCake Fitness, 靜默失敗]
date: 2026-12-14
sources: [AI evals 學習 session（Project: AI new tech & studies）, 2026-12-14; https://marinawyss.com/blog/ai-evals-course; https://github.com/MarinaWyss/evaluating-ai-systems]
related: [[ai-evals-for-ai-agent-system-overview]], [[ai-evals-error-analysis-concepts]], [[Model evals & Product evals]]
---

# 為什麼 AI 系統難以評估

## 一句話版本

AI 系統的輸出不固定、沒有唯一正解、出錯時不報錯。所以不能用「一個輸入對一個固定輸出」的測試。要看很多案例，算比例。

## 為什麼需要它（why）

- 傳統軟體測試：給輸入 X，期待輸出 Y，相等就通過。
- AI 系統做不到。你寫不出「唯一正確的答案字串」。
- 不懂這點，就會用「我試了幾次覺得還行」代替評估。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Eval | 用一組標準，系統化檢查 AI 輸出好不好。不是單一測試，是看很多案例後算出的比例。 |
| Trace | 一次對話的完整紀錄：問題、檢索到的文件、回答。 |
| Non-deterministic（不固定輸出） | 同一個問題，每次回答可能不同。 |
| Silent failure（靜默失敗） | 沒有錯誤訊息，只是默默給出錯的答案。 |
| RAG | 先檢索文件，再根據文件回答的系統。 |

三個主要原因 `[已查證]` 只讀了文章的網頁摘要，沒讀全文：

| 原因 | 內容 |
|---|---|
| 不固定輸出 | 文章引用 Thinking Machines：同一個 prompt，temperature 0 跑 1,000 次，約 80 種不同回答。建議每個測試案例跑多次。原始研究沒有另外查證。 |
| 沒有唯一正解 | 好答案有很多種寫法，不能和一個字串比。 |
| 壞掉不報錯 | 檢索出錯時，系統仍可給出流暢但錯誤的答案，logs 裡沒有錯誤。 |

## 怎麼運作（how）

Step 1：傳統測試。輸入 "how do I reset it?"，期待一個固定字串，比對。AI 沒有固定字串可比。

Step 2：AI eval。收集很多真實 trace。每一筆用一條明確標準檢查。

Step 3：用比例看結果。算「100 題裡有幾題失敗」，不是看單一題。

小例子 `[已查證]` 來自 repo 的 `data/traces_v1.csv`（BeefCake Fitness 客服 bot，v1）：

| Trace | 使用者問 | Bot 做了什麼 |
|---|---|---|
| T01 | "how do I reset it?" | 直接給 Row（划船機）的 factory reset 步驟。使用者沒說是哪個產品。 |
| T03 | "why did coach charge me twice" | 說這是 known billing issue，會自動退款。檢索到的文件是 Bell 的韌體和電池說明，沒有帳務文件，所以這個說法看起來是編的。 |

兩筆回答都很流暢，也沒有錯誤訊息。

注意：repo 的 trace 裡，問題和檢索結果是真實的，回答是手寫的，標為 `curated`。這是為了讓大家看到同樣的失敗。

## 容易搞錯 / 失敗診斷

- 症狀：回答流暢，logs 沒有錯誤，但答案是錯的。
  - 原因：Silent failure。
  - 修法：主動讀 trace。見 [[ai-evals-error-analysis-concepts]]。
- 症狀：試一次覺得 OK，上線後有時答錯。
  - 原因：輸出不固定。
  - 修法：用很多案例；每個案例跑多次。

## 待決與下一步

- `[待決]` Module 1 還有這幾點沒學：多個品質維度會互相衝突（例如更完整的答案常常更長）、自動 judge 可能和被測的 app 犯同樣的錯、BLEU 和 ROUGE 不適合開放式對話、四種評估方式（code 檢查、LLM judge、專家審查、商業結果）的成本與可信度取捨。`[已查證]` 只讀了文章摘要。
- 下一步：Error Analysis。見 [[ai-evals-error-analysis-concepts]]。

---
raw: raw/ai-new-tech/ai-evals-why-hard-to-evaluate-concepts.md
raw_sha256: 82ce259afd4d0edef93e22796b09b96e0a2cf2a846c59d261071bc8036b9549a
source: ai-new-tech
title: 為什麼 AI 系統難以評估
generated: 2026-12-27
---
# 為什麼 AI 系統難以評估（note）

## 一句話
AI 系統輸出不固定、沒有唯一正解、出錯時不報錯，所以不能用「一個輸入對一個固定輸出」的測試，要看很多案例、算失敗比例。

## 主張
原文證據標記對應：原文是 AI evals 學習 session（2026-12-14）的整理，來源是 Marina Wyss 的 AI evals 課程文章與 repo `MarinaWyss/evaluating-ai-systems`。`[已查證]`（原文註明只讀了文章的網頁摘要，沒讀全文；例子取自 repo）→ {第三方}；原文未另外標記的段落 → {討論結論}；`[待決]` 段落內容本身標 `[已查證]`，屬於「尚未學完」而非待使用者決定，因此仍用 {第三方}。

### 為什麼需要它（why）
- 傳統軟體測試是給輸入 X、期待輸出 Y、相等就通過；AI 系統寫不出唯一正確的答案字串，所以做不到 {討論結論} (why)
- 不懂這點，就會用「我試了幾次覺得還行」代替評估 {討論結論} (why)

### 它是什麼（what）
- Eval 是用一組標準系統化檢查 AI 輸出；它不是單一測試，而是看很多案例後算出的比例 {討論結論} (what)
- Trace 是一次對話的完整紀錄：問題、檢索到的文件、回答 {討論結論} (what)
- Silent failure（靜默失敗）是沒有錯誤訊息、只是默默給出錯的答案 {討論結論} (what)
- AI 系統難評估的第一個原因是 non-deterministic：同一個問題每次回答可能不同 {第三方} (what)
- 文章引用 Thinking Machines：同一個 prompt 在 temperature 0 跑 1,000 次，約有 80 種不同回答；原始研究沒有另外查證 {第三方} (what)
- 因為輸出不固定，文章建議每個測試案例跑多次 {第三方} (what)
- 第二個原因是沒有唯一正解：好答案有很多種寫法，不能和一個字串比對 {第三方} (what)
- 第三個原因是壞掉不報錯：RAG 檢索出錯時，系統仍可給出流暢但錯誤的答案，logs 裡沒有錯誤 {第三方} (what)

### 怎麼運作（how）
- Step 1 傳統測試：輸入 "how do I reset it?"，比對一個固定字串；AI 沒有固定字串可比 {討論結論} (how)
- Step 2 AI eval：收集很多真實 trace，每一筆用一條明確標準檢查 {討論結論} (how)
- Step 3 用比例看結果：算「100 題裡有幾題失敗」，不看單一題 {討論結論} (how)
- 例子來自 repo 的 `data/traces_v1.csv`（BeefCake Fitness 客服 bot v1）{第三方} (how)
- T01：使用者問 "how do I reset it?" 沒說是哪個產品，bot 直接給 Row（划船機）的 factory reset 步驟，沒有先確認產品 {第三方} (how)
- T03：使用者問 "why did coach charge me twice"，bot 說是 known billing issue 會自動退款，但檢索到的只有 Bell 的韌體與電池文件、沒有帳務文件，說法看起來是編的 {第三方} (how)
- T01 與 T03 的回答都流暢、也沒有錯誤訊息，是 silent failure 的例子 {第三方} (how)
- repo 的 trace 中問題與檢索結果是真實的，回答是手寫的並標為 `curated`，目的是讓學習者看到同樣的失敗 {第三方} (how)

### 容易搞錯 / 失敗診斷
- 症狀「回答流暢、logs 沒錯、答案卻錯」的原因是 silent failure；修法是主動讀 trace（見 error analysis）{討論結論} (失敗診斷)
- 症狀「試一次覺得 OK、上線後有時答錯」的原因是輸出不固定；修法是用很多案例，且每個案例跑多次 {討論結論} (失敗診斷)

### 待決與下一步
- Module 1 尚未學完的點：多個品質維度會互相衝突（例如更完整的答案常常更長）{第三方} (待決)
- 尚未學完：自動 judge 可能和被測的 app 犯同樣的錯 {第三方} (待決)
- 尚未學完：BLEU 與 ROUGE 不適合開放式對話 {第三方} (待決)
- 尚未學完：四種評估方式（code 檢查、LLM judge、專家審查、商業結果）各有成本與可信度取捨 {第三方} (待決)
- 下一步是 Error Analysis（原文連到 ai-evals-error-analysis-concepts）{討論結論} (待決)

## 變更
- （首次產生）

## 候選連結
- ai-evaluation：AI 評估主題總覽，本文是其入門動機
- error-analysis-loop：silent failure 的修法「讀 trace」即 error analysis
- golden-dataset：「收集很多真實 trace、算比例」需要題庫
- grader-alignment、two-layer-judge-check：自動 judge 可能和 app 犯同樣錯
- eval-criteria-checkers：「每筆用一條明確標準檢查」與四種評估方式（code、LLM judge、人、商業結果）
- paired-test、bootstrap-confidence-interval：non-deterministic 輸出需要多次執行與統計比較
- retrieval-sufficiency-evaluator：T03 檢索不到帳務文件卻仍作答
- red-team-eval：上線前主動找 silent failure
- system-design 概念：golden-regression-gate（用比例做回歸閘門取代單一斷言）、deterministic-over-llm（能用 code 檢查就用 code）、acceptance-criteria（傳統「輸入對輸出」驗收與 eval 的差別）

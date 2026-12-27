---
raw: raw/ai-new-tech/ai-evals-component-level-concepts.md
raw_sha256: 4c0ace59488a110c736c3999420dcdff89929a9ab1d52ea4dee5061708a70d62
source: ai-new-tech
title: Component-level evals（元件層級評估）
generated: 2026-12-27
---
# Component-level evals（元件層級評估）（note）

## 一句話
把系統拆成 retrieval、generation、tool call 幾段，每段用適合的方法單獨檢查；答錯時才知道是哪一段壞了，避免修錯地方。

## 主張
原文證據標記對應：`[已查證]`（原文說直接讀了 repo 的 `04_component_evals.ipynb`、Exercise 5，或讀了文章摘要）→ {原文}；`[建議]`（原文註明是 Claude 畫的流程，使用者沒有另外決定）→ {我的判斷}；`[待決]`（尚未學的主題）→ {OPTIONAL}；原文沒有標記的段落 → {討論結論}；蛋糕類比是教學例子 → {示意}。原文來源是 2026-12-14 的 AI evals 學習 session，參考 Marina Wyss 的 AI evals 課程文章與 repo `MarinaWyss/evaluating-ai-systems`（AI evals Module 4）。

### 為什麼需要它（why）
- 只看最後的答案，只知道「答錯了」，不知道是哪一段錯 {討論結論} (why)
- Bot 的答案由檢索文件、生成答案、有時呼叫工具等多段組成，任何一段壞了答案都會錯 {討論結論} (why)
- 不先分段就修，容易修錯地方而白做 {討論結論} (why)

### 它是什麼（what）
- Retrieval 段檢查「找到對的文件片段了嗎」 {討論結論} (what)
- Generation 段檢查「答案有照拿到的文件說嗎」 {討論結論} (what)
- Tool call 段（例：查訂單、開退貨單）檢查「呼叫對了嗎」 {討論結論} (what)
- Repo 的 notebook 把「哪一段壞了」分成四類：retrieval、prompt（缺指示）、generation、tool call {原文} (what)
- 和蛋糕難吃不同，bot 的答案很流暢、錯誤不明顯，所以要主動檢查每一段 {示意} (what)

### 怎麼運作（how）
- 分段檢查的流程：拿一筆失敗 trace → 看 retrieval → 看 generation → 決定修哪一段 {討論結論} (how)
- Exercise 5（blame game）trace B1：使用者問 "my rower keeps disconnecting"，bot 回答把電極片弄濕、拉緊綁帶，這是 Pulse（心率胸帶）的建議 {原文} (how)
- B1 的檢索結果是 `pulse_manual#signal-drops-or-keeps-disconnecting`、`bell_manual#about-the-bell`、`bell_manual#changing-the-weight`，沒有 Row 的手冊，所以 retrieval 壞了 {原文} (how)
- B1 的答案和拿到的 Pulse 文件一致、沒有編造，所以 generation 沒壞；該修檢索，不是改 prompt {原文} (how)
- 檢查順序從前面的段落開始，因為前段錯了後段再好也沒用 {我的判斷} (how)

### 容易搞錯 / 失敗診斷
- Bot 看起來在亂講，常常是檢索拿到錯的文件、生成只是忠實照著回答；先看檢索，再決定要不要改 prompt 或模型 {討論結論} (失敗診斷)
- 改了 prompt 問題沒變，原因是壞的是別的段落；先分段檢查再修 {討論結論} (失敗診斷)

### 待決與下一步
- 尚未學 retrieval metrics：hit rate@k、recall@k、precision@k、MRR，文章另提 nDCG；notebook Exercise 6 要標出相關 chunk，算 hit rate@3 與 MRR {OPTIONAL} (待決)
- 尚未學 groundedness：把答案拆成一個個說法逐一對照檢索文字，一個沒依據就標記整個答案；notebook 說這個檢查者本身也要用人工標註驗證 {OPTIONAL} (待決)
- 尚未學 tool-call 檢查：對的工具、對的參數、不編造工具、不需要時不呼叫；最後狀態與過程順序要分開評（只讀了文章摘要） {OPTIONAL} (待決)
- 下一步是 retrieval metrics，或接著學 LLM judge（ai-evals-llm-judge-concepts） {討論結論} (待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：ai-evaluation（主題總覽，可加「分段檢查」一節）、error-analysis-loop（從失敗 trace 找出壞的段落）、eval-criteria-checkers（outcome 為主、過程為輔；tool-call 最後狀態與順序分開評）、grader-alignment（groundedness 檢查者也要用人工標註驗證）、golden-dataset（標出相關 chunk 當檢索題庫）、reflection-qa（每題記下 gold chunk，可算 hit rate、MRR）、retrieval-sufficiency-evaluator、contextual-chunk-index、rerank-strategies、hybrid-search-rrf（修檢索時的手段）、two-layer-judge-check
- 原文提到但 wiki 尚無對應頁：ai-evals-for-ai-agent-system-overview、ai-evals-rubric-concepts、ai-evals-llm-judge-concepts、Model evals & Product evals、retrieval metrics（hit rate@k、MRR、nDCG）、groundedness
- system-design：分段測試與 seam（state-machine-ownership 的「模組只透過 seam 測試」）、knowledge-retrieval-design（檢索層可單獨評估）、golden-regression-gate（每段各自的 golden cases）、單元測試 vs. 端到端測試、故障定位先查上游

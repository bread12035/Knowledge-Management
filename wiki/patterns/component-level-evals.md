---
id: component-level-evals
title: 分段測試：先找出壞在哪一段（Component-level evals）
type: pattern
summary: 把系統拆成 retrieval、generation、tool call 幾段各自檢查；答錯時先從前段查起，知道哪一段壞了才修，避免改 prompt 修錯地方
domains: [ai-new-tech]
sources: [raw/ai-new-tech/ai-evals-component-level-concepts.md#為什麼需要它（why）, raw/ai-new-tech/ai-evals-component-level-concepts.md#它是什麼（what）, raw/ai-new-tech/ai-evals-component-level-concepts.md#怎麼運作（how）, raw/ai-new-tech/ai-evals-component-level-concepts.md#容易搞錯 / 失敗診斷, raw/ai-new-tech/ai-evals-component-level-concepts.md#待決與下一步]
evidence: [原文, 討論結論, 我的判斷, OPTIONAL]
related: [ai-evaluation, reflection-qa, retrieval-sufficiency-evaluator, recall-improvement, component-level-evals-x-recall-improvement, llm-judge-calibration]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 分段測試：先找出壞在哪一段（Component-level evals）

> 把系統拆成 retrieval、generation、tool call 幾段各自檢查；答錯時先從前段查起，知道哪一段壞了才修，避免改 prompt 修錯地方

## 重點
- 只看最後的答案只知道「答錯了」，不知道哪一段錯；不先分段就修，容易修錯地方 {討論結論}
- 三段各問一件事：retrieval「找到對的片段了嗎」、generation「答案有照拿到的文件說嗎」、tool call「呼叫對了嗎」 {討論結論}
- 課程 notebook 把「哪一段壞了」分成四類：retrieval、prompt（缺指示）、generation、tool call {原文}
- 從前面的段落查起：前段錯了，後段再好也沒用 {我的判斷}
- Bot 看起來在亂講，常常是檢索拿錯文件、生成只是忠實照著回答；先看檢索，再決定要不要改 prompt 或模型 {討論結論}

## 細節
- 例（Exercise 5，trace B1）：問 "my rower keeps disconnecting"，bot 給 Pulse 心率胸帶的建議；檢索結果是 `pulse_manual#...` 與兩份 Bell 手冊、沒有 Row 手冊，答案與拿到的文件一致。結論：retrieval 壞了、generation 沒壞，該修檢索 {原文}
- 尚未學 {OPTIONAL}：retrieval metrics（hit rate@k、recall@k、precision@k、MRR、nDCG）；groundedness（把答案拆成說法逐一對照檢索文字，檢查者本身也要用人工標註驗證）；tool-call 檢查（對的工具與參數、不編造、不需要時不呼叫，最後狀態與過程分開評）。

## 在設計中怎麼用
- 什麼情況用：多段式系統（RAG、agent）答錯，要決定修哪裡。
- 怎麼用：每筆失敗 trace 依序看 retrieval → generation → tool call，記下第一個壞的段落再計數；retrieval 段的量法見 [[reflection-qa]]、[[retrieval-sufficiency-evaluator]]，修法見 [[recall-improvement]]。
- 代價：每段要存中間結果（檢索片段、tool-call log），trace 要完整。

## 相關
- [[ai-evaluation]]：評估總覽中的一步
- [[reflection-qa]]：agentic RAG 的分段量測
- [[retrieval-sufficiency-evaluator]]：檢索是否足夠的 evaluator
- [[recall-improvement]]：retrieval 壞了之後怎麼補
- [[component-level-evals-x-recall-improvement]]：跨領域：先診斷再修
- [[llm-judge-calibration]]：分段用的 judge 也要校準

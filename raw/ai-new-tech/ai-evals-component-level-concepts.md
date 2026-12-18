---
source_project: AI new tech & studies
source_file: claude/ai-evals-component-level-concepts.md
title: Component-level evals（元件層級評估）
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: ai-evals-component-level-concepts
aliases: [Component-level evals, 元件層級評估, 分段檢查, blame game, AI evals Module 4, 檢索與生成分開測]
date: 2026-12-14
sources: [AI evals 學習 session（Project: AI new tech & studies）, 2026-12-14; https://marinawyss.com/blog/ai-evals-course; https://github.com/MarinaWyss/evaluating-ai-systems]
related: [[ai-evals-for-ai-agent-system-overview]], [[ai-evals-rubric-concepts]], [[ai-evals-llm-judge-concepts]], [[Model evals & Product evals]]
---

# Component-level evals（元件層級評估）

## 一句話版本

把系統拆成幾段，每一段用適合它的方法單獨檢查。這樣答錯時，才知道是哪一段壞了。

## 為什麼需要它（why）

- 只看最後的答案，你只知道「答錯了」，不知道哪裡錯。
- bot 的答案由好幾段做成：檢索文件、生成答案、有時還要呼叫工具。任何一段壞了，答案都會錯。
- 修錯地方就是白做。

## 它是什麼（what）

| 段落 | 它做什麼 | 要問的問題 |
|---|---|---|
| Retrieval（檢索） | 找出相關文件片段 | 找到對的文件了嗎？ |
| Generation（生成） | 根據文件寫答案 | 答案有照文件說嗎？ |
| Tool call（工具呼叫） | 查訂單、開退貨單 | 呼叫對了嗎？ |

repo 的 notebook 把「哪一段壞了」分成四種：retrieval、prompt（缺指示）、generation、tool call。`[已查證]` 直接讀了 `04_component_evals.ipynb`。

類比：像做蛋糕。難吃時，先看材料（檢索），再看做法（生成）。不同處：蛋糕難吃你一口就知道；bot 的答案很流暢，所以要主動檢查每一段。

## 怎麼運作（how）

小例子 `[已查證]` 來自 repo 的 Exercise 5（blame game）第一筆 trace B1：

- 使用者問："my rower keeps disconnecting"（划船機一直斷線）。
- Bot 回答：把電極片弄濕、拉緊綁帶。這是 Pulse（心率胸帶）的建議。

Step 1：拿一筆失敗的 trace。

Step 2：看 Retrieval。檢索到三個片段：`pulse_manual#signal-drops-or-keeps-disconnecting`、`bell_manual#about-the-bell`、`bell_manual#changing-the-weight`。沒有 Row 的手冊。結論：Retrieval 壞了。

Step 3：看 Generation。答案和拿到的 Pulse 文件一致，沒有亂編。結論：Generation 沒壞。

Step 4：決定要修哪裡。問題在檢索，所以修檢索，不是改 prompt。

檢查順序：`[建議]` 從前面的段落開始檢查。前面錯了，後面再好也沒用。這是 Claude 畫的流程圖，使用者沒有另外決定。

## 容易搞錯 / 失敗診斷

- 症狀：bot 看起來在亂講。
  - 原因：常常是檢索拿到錯的文件，生成只是忠實地照著回答。
  - 修法：先看檢索，再決定要不要改 prompt 或模型。
- 症狀：改了 prompt，問題沒變。
  - 原因：壞的是別的段落。
  - 修法：先分段檢查，再修。

## 待決與下一步

- `[待決]` 尚未學：Retrieval metrics（hit rate@k、recall@k、precision@k、MRR；文章還提到 nDCG）。notebook 的 Exercise 6 要標出相關 chunk，算 hit rate@3 和 MRR。
- `[待決]` 尚未學：Groundedness（把答案拆成一個個說法，逐一對照檢索到的文字；一個沒有依據就標記整個答案）。notebook 說明：這個檢查者本身也要用人工標註驗證。
- `[待決]` 尚未學：Tool-call 檢查（對的工具、對的參數、不編造工具、不需要時不呼叫）；以及最後狀態與過程順序要分開評。`[已查證]` 只讀了文章摘要。
- 下一步：Retrieval metrics，或接著學 LLM judge。見 [[ai-evals-llm-judge-concepts]]。

---
source_project: AI new tech & studies
source_file: claude/memory-agent-answer-cache-concepts.md
title: Agent cache：memory agent 回答主 agent
first_exported: 2026-12-26
updated: 2026-12-26
---
---
name: memory-agent-answer-cache-concepts
aliases: [agent cache, memory agent, 常見問題快取, answer cache, semantic cache, 語意快取]
date: 2026-12-25
sources: ["RAG 快取想法：memory agent 回答主 agent（對話）, 2026-12-25"]
related: [[Reflection QA 改善 QQ retrieval、rerank、evaluator 方案]], [[Contextualize 加常問問題的索引方案]], [[Evaluator 用 reflection QA 加真實問題做 few-shot 方案]]
---

# Agent cache：memory agent 回答主 agent

## 一句話版本
讓 memory agent 先讀好常見問題與答案。主 agent 被問到時，由 memory agent 回答主 agent。
狀態：使用者提出的想法，尚未實作。

## 為什麼需要它（why）
- 很多問題會重複出現。每次重新檢索和生成，又慢又花錢。
- 一般 RAG 每次只撈幾段文字。主 agent 看不到段落之間的關係。

## 它是什麼（what）
- **memory agent**：事先讀好一批內容、專門回答問題的 agent。它像資深同事。不一樣的是，它只記得放進它 context 的內容。
- **semantic cache**（語意快取）：問題意思相近，就重用舊答案。
- **prompt caching**：重複的開頭內容不用每次重算。它省成本，不重用答案。
- **MeMo**：把知識訓練進一個小模型，讓另一個模型來問它。

兩種做法不同：

| 做法 | 命中時誰回答 | 主要好處 |
|---|---|---|
| semantic cache | 直接回存好的答案 | 快、省錢 |
| memory agent | agent 讀內容後現場回答 | 可整合多段內容 |

## 怎麼運作（how）
- Step 1：整理常見問題、答案、原文出處。
- Step 2：放進 memory agent 的 context。
- Step 3：主 agent 把問題交給 memory agent。
- Step 4：memory agent 回傳答案和出處。
- Step 5：主 agent 用出處核對。查不到，就走原本的 RAG。

例子：
- 輸入：「外派員工的特休和加班怎麼算？」
- 輸出：整合《特休規章》第 3 節和《外派辦法》第 5 節的答案，附上這兩段。（虛構範例）

## 決定與規則
- `[建議]` 回答一定附出處。理由：主 agent 很難發現 memory agent 的錯。
- `[建議]` 保留原文，不要只留摘要。理由：摘要會掉細節。
- `[建議]` 快取的單位是「問題」，不是熱門文件或向量區域。理由：同一份文件可回答很多不同問題。
- `[建議]` 來源文件一改，相關答案就失效。
- `[建議]` 快取要遵守權限。A 能看的答案，不能因為快取給 B。

## 容易搞錯 / 失敗診斷
- 向量很近，但年份或對象不同 → 回了舊題的答案 → 命中後再檢查條件是否相同。
- 「消化過就更精準」 → 不一定 → 要用測試比較。
- MeMo 的數字不能直接套用。MeMo 改了模型權重，本想法只放進 context。

## 證據
- `[已查證]` MeMo 在整合型問題優勢大。但在 BrowseComp-Plus 它沒有勝出：MeMo 54.22，HippoRAG2 56.11（Executive 為 Qwen2.5-32B）。數字引自 Project 文件，本次沒有重查原論文：https://arxiv.org/abs/2605.15156
- `[未查證]` MeMo 的優勢來自「改寫成問答」還是「訓練進權重」，目前分不出來。

## 待決與下一步
- `[待決]` 複雜問題上，memory agent 是否勝過一般 RAG？使用者認為應該有幫助，尚未驗證。
- `[建議]` 最小實驗：20–30 題整合型問題。一般 RAG 和 memory agent 各答一次。用 paired test（同一批題目比兩個版本）比較。
- `[建議]` 測試題不要從 memory agent 讀過的摘要生成。否則分數偏高。
- 下一步：學整合型測試題怎麼出。

---
source_project: AI new tech & studies
source_file: claude/single-vs-multi-agent-decision-pattern.md
title: 單 agent 或多 agent：什麼時候才值得加 subagent
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: single-vs-multi-agent-decision-pattern
aliases: [單 agent vs 多 agent, 要不要用 subagent, multi-agent overhead, 單一模型夠不夠, first mate crew mate, swarm arena voting]
date: 2026-12-15
sources: [Claude 對話「查一下magnetic orchestration概念」2026-12-15, https://arxiv.org/abs/2512.08296, https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/, https://www.media.mit.edu/publications/capable-language-models-can-outgrow-the-benefits-of-collaboration/, https://www.anthropic.com/engineering/multi-agent-research-system, https://cognition.com/blog/dont-build-multi-agents, https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems]
related: [[magentic-orchestration-concepts]], [[Agent 七種 Orchestration Pattern 整理]], [[Structure of agent system]], [[Ensemble 方法與 Bias、Variance]]
---

# 單 agent 或多 agent：什麼時候才值得加 subagent

## 一句話版本

任務是循序的、程式碼放得進一個 context、單一模型已經做得不錯時，用單一 agent。可平行的廣度任務、context 放不下、需要獨立驗證時，才加 subagent。

## 為什麼需要它（why）

- 多 agent 的架構越來越多：first mate / crew mate、arena、swarm、voting、Magentic。
- 每多一個 agent，就多一層溝通：傳 context、等回報、判斷誰做下一步。
- 使用者的疑問：模型已經很強，程式碼又不大，一個模型是不是就夠了？

## 證據（what）

| 來源 | 發現 | 等級 |
|---|---|---|
| Google，180 種設定（arXiv 2512.08296） | 可平行的任務（例：財務推理）中央協調 +80.8%。循序推理任務，所有多 agent 設計都退步 39% 到 70%。 | `[已查證]` |
| 同一份研究 | 單一 agent 基線超過約 45% 時，協調的回報遞減，甚至是負的。 | `[已查證]` |
| MIT / UW（Nature MI 2026） | 單一 agent 的基線表現，是「協調有沒有幫助」最穩的預測因子。門檻在 SWE-bench Verified 和 Terminal-Bench 預測對 94% 的驗證設定。作者稱它是實用選擇規則，不是普遍定律。 | `[已查證]` |
| Anthropic Research 系統 | Opus 4 當主 agent、Sonnet 4 當子 agent，比單一 Opus 4 高 90.2%（內部評測）。多 agent 用的 token 約是聊天的 15 倍。作者說效果主要來自花足夠的 token。 | `[已查證]`，廠商內部數字 |
| Cognition（Devin） | 決策太分散，context 傳不完整。子 agent 只拿到摘要就會誤解子任務。 | `[已查證]`，立場文章 |
| LangChain | 以「讀」為主的多 agent，比以「寫」為主的容易做。 | `[已查證]` |

## 怎麼判斷（how）

這四步是 Claude 的整理，不是研究的原文流程。

Step 1：任務是循序還是可平行？循序、以寫為主（例如改一個 repo）：用單一 agent。
Step 2：單一 agent 的成功率已經很高嗎？高：不要加協調。
Step 3：一個 context 裝得下嗎？裝不下：用子 agent 做「壓縮」，只回傳精華。
Step 4：需要獨立驗證嗎？需要：用乾淨 context 的審查者，或有自動測試的 Best of N。

小例子（示意）：
- 輸入：「修一個 500 行的 parser bug」。
- Step 1：循序，以寫為主。Step 2：模型通常做得到。
- 輸出：單一 agent，加一個乾淨 context 的審查者（可選）。

## 決定與規則

- `[建議]` 預設用單一 agent。只在碰到上面三種情況時才加 subagent：廣度平行、context 放不下、要獨立驗證。
- `[建議]` 階層式組織（first mate / crew mate）是在模仿人類組織。人類分工是因為時間和腦容量有限。模型的限制是 context 長度、成本和傳話失真，所以不一定要照搬組織圖。這是 Claude 的判斷，不是研究結論。
- `[建議]` 多 agent 裡最值得留的是 Pattern 1（建構者／分析者分離）。價值是「審查者沒看過作者的思考過程」，不是組織層次。
- `[建議]` Arena 和 voting：沒有客觀驗證時，容易選出「最安全的平均解」。有自動測試時，Best of N 才有意義。

## 容易搞錯

- 「多 agent 比較強」：Anthropic 自己說，效果主要來自多花 token 和多個獨立 context。
- 把 benchmark 結果直接當成你的任務：研究測的是 benchmark，不一定等於內部的真實任務。
- 把廠商內部評測當通則：Anthropic 的 90.2% 是內部研究評測。

## 待決與下一步

- `[待決]` 使用者的假設：「程式碼不太大時，一個模型就夠」。Claude 的評估是大致支持，但這個專案還沒用自己的評測驗證。
- `[待決]` 專案內哪些任務屬於「廣度平行、以讀為主」？還沒盤點。
- 下一步：context engineering（決定每個 agent 該看到什麼）。

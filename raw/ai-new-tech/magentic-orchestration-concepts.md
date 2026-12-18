---
source_project: AI new tech & studies
source_file: claude/magentic-orchestration-concepts.md
title: Magentic orchestration：manager 用兩本帳本動態派工
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: magentic-orchestration-concepts
aliases: [Magentic orchestration, Magnetic orchestration, Magentic-One, Task Ledger, Progress Ledger, 任務帳本, 進度帳本]
date: 2026-12-15
sources: [Claude 對話「查一下magnetic orchestration概念」2026-12-15, https://learn.microsoft.com/agent-framework/workflows/orchestrations/magentic, https://www.microsoft.com/en-us/research/articles/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks/, https://arxiv.org/abs/2411.04468]
related: [[Agent 七種 Orchestration Pattern 整理]], [[Structure of agent system]], [[single-vs-multi-agent-decision-pattern]]
---

# Magentic orchestration：manager 用兩本帳本動態派工

## 一句話版本

Magentic orchestration 是多 agent 編排模式。一個 manager 先寫計畫，再一輪一輪選下一位 agent。卡住就重寫計畫。

拼法是 Magentic，不是 magnetic。名字來自 Magentic-One。有些二手文章把它拼成 Magnetic。

## 為什麼需要它（why）

- 有些任務事先不知道要幾步，也不知道要用哪些 agent。
- 寫死順序的流程（例如 Sequential）做不到這種任務。
- `[已查證]` 官方說它適合「解法路徑事先不明、需要多輪推理、研究和運算」的情境。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| orchestration | 用一個主角色或一套規則，指揮多個 agent。 |
| Magentic-One | Microsoft Research 的多 agent 系統（arXiv 2411.04468，2024）。Magentic orchestration 以它為基礎。 |
| Orchestrator / manager | 負責規劃、派工、追蹤進度的 agent。 |
| ledger | 帳本。記事情的清單。 |
| Task Ledger | 記事實、猜測和計畫。外圈（outer loop）用它。 |
| Progress Ledger | 每一輪記進度和下一位 agent。內圈（inner loop）用它。 |
| stall | 連續幾輪沒有進度。 |

Magentic-One 的四位專家 agent：
- WebSurfer：控制瀏覽器。
- FileSurfer：讀本機檔案。
- Coder：寫程式、整理資訊。
- ComputerTerminal：在終端機執行程式。

Agent Framework 允許自訂 agent。`[已查證]` 官方提醒：離開原本 Magentic-One 的設計後，效果還沒被測過。

### 和其他編排模式比較（角度：誰決定下一步？）

| 模式 | 誰決定下一步 |
|---|---|
| Magentic | manager 依計畫和進度決定。 |
| Group Chat | manager 選下一位發言人，不做規劃。`[已查證]` 官方說 Magentic 和 Group Chat 架構相同，差別是 manager 會規劃。 |
| Sequential | 程式寫死順序。`[未查證]` |
| Concurrent | 全部同時做，再合併。`[未查證]` |
| Handoff | 目前的 agent 自己決定交給誰。`[未查證]` |

## 怎麼運作（how）

Step 1：收到任務。Manager 列出已知事實和猜測。
Step 2：寫計畫，存進 Task Ledger。
Step 3：每一輪寫 Progress Ledger。內容：任務完成了嗎？在繞圈嗎？有進度嗎？下一位是誰？給他什麼指令？
Step 4：被點名的 agent 做事並回報。Manager 更新帳本，回到 Step 3。
Step 5：連續沒進度超過上限（stall），Manager 重置並回到 Step 2 重寫計畫。完成時，Manager 合成最終答案。

小例子（示意，不是官方範例）：
- 輸入：「查 S&P 500 近一年趨勢，畫成圖」。
- Step 2 計畫：1. WebSurfer 查每月收盤價。2. Coder 畫折線圖。
- Step 3、4：點名 WebSurfer，拿到一張表。再點名 Coder，拿到圖。
- 輸出：Manager 合成最終答案和圖。

`[已查證]` 實作上的控制項：最大 stall 次數、最大重置次數、最大總輪數，以及可選的「人工審核計畫」。計畫審核預設：.NET 開、Python 關。

## 決定與規則

- `[建議]` Magentic 是重型工具，適合開放式的網頁加檔案任務。寫程式這類循序、以寫為主的任務，先不要把它當預設。（依據見 [[single-vs-multi-agent-decision-pattern]]。）

## 容易搞錯

- 拼成 magnetic：正確是 Magentic。
- 以為 Magentic 等於 Group Chat：差在 manager 有沒有維護計畫和進度帳本。
- 以為它免費：manager 每一輪都要呼叫 LLM，成本會增加。`[未查證]` 這是依機制推論，沒有查到 Magentic 專屬的成本數字。

## 待決與下一步

- `[待決]` 這個專案的哪個任務，真的需要動態計畫？還沒討論。
- 下一步：context engineering（決定每個 agent 該看到什麼）。

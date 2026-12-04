---
source_project: AI new tech & studies
source_file: claude/Agent 七種 Orchestration Pattern 整理.md
title: Agent 七種 Orchestration Pattern 整理
first_exported: 2026-12-05
updated: 2026-12-05
---
# Agent 七種 Orchestration Pattern 整理

- 來源：YouTube「7 orchestration patterns backed by research」（七種有研究支持的編排模式）
- 整理日期：2026-12-02
- 說明：「做法」來自使用者對影片的整理。「優勢／劣勢／選擇口訣」是 Claude 的分析，不是影片原文。

## 1. Why：這些 pattern 在解決什麼問題

Orchestration（編排）是指：用一個主 agent 或一套規則，指揮多個 agent 完成工作。

單一 agent 做大任務時，常見三個問題：

- 自己檢查自己的作品，會看不到盲點。
- 一個 agent 要做太多事，context（agent 目前看得到的所有文字）會變長、變雜。
- 指令經過多層傳遞，會慢慢變形。

七種 pattern 各自針對其中一個問題。

## 2. What：七種 Pattern

### Pattern 1：建構者／分析者分離（Builder–Analyst Split）
- **做法**：Agent A 負責做。Agent B 在乾淨的 context 中驗證與分析。
- **優勢**：B 沒看過 A 的思考過程，不會被帶偏。盲點比較容易被抓到。
- **劣勢**：多一次呼叫，成本和延遲增加。B 沒有明確驗收標準時，容易挑剔無重點，或是直接放水。

### Pattern 2：獨立工作線拆分（Independent Workstreams）
- **做法**：把任務切成幾條獨立的線。每個 agent 負責一條。最後再整合。
- **優勢**：可以平行做，速度快。每個 agent 的 context 小而專注。
- **劣勢**：拆得不乾淨時，整合會衝突（介面、命名不一致）。需要一個整合者。拆分本身需要好的規劃。

### Pattern 3：自動化評估的 Best of N
- **做法**：N 個 agent 各在獨立的 git worktree（同一個 repo 的獨立工作目錄）中實作。再用自動驗證挑出最佳方案。
- **優勢**：有測試或 benchmark 時，選擇是客觀的，效果最好。worktree 讓各方案互不污染。
- **劣勢**：成本約為 N 倍。沒有自動驗證時，選擇變成主觀，效果大打折扣。N 個方案可能太相似，缺少多樣性。

### Pattern 4：多模型委員會（Multi-model Committee）
- **做法**：多個模型各自提方案。再匿名投票。
- **優勢**：不同模型的盲點不同，可以互補。匿名投票可以降低對特定模型的偏好。
- **劣勢**：成本和延遲高。要串接多個模型。投票容易選出「最安全的平均解」，創新的方案可能被淘汰。

### Pattern 5：專精分工的審查團隊（Specialist Review Panel）
- **做法**：每個 agent 只審查一個領域，例如 UX、Data。
- **優勢**：每位審查者的 context 專注單一領域，深度比通才好。可以依需求增減審查者。
- **劣勢**：領域切太細時，意見會重複或互相衝突，需要有人排優先順序。小改動也啟動全團隊會浪費成本。

### Pattern 6：逐字傳達命令（Verbatim Relay）
- **做法**：把使用者的原話，原封不動交給 subagent（由主 agent 啟動的子 agent）。目的是避免指令在傳遞中偏離最初的需求。
- **優勢**：避免傳話失真。成本最低，幾乎不用改架構。
- **劣勢**：原話可能含雜訊，或與主 agent 的計畫衝突。原話模糊時，沒有人先釐清，錯誤會被放大。

### Pattern 7：超級團隊 Agent 迴圈（Super-team Loop）
- **做法**：依序組合 Pattern 4 → 1 → 5。先用委員會定方案。再用建構者／分析者實作與驗證。最後由專精團隊審查。
- **優勢**：覆蓋面最廣。設計、實作、品質把關各有對應的 pattern。
- **劣勢**：最貴、最慢、最難除錯。小任務會過度設計。迴圈需要停止條件，否則可能一直改不完。

## 3. 比較表

| # | 主要解決的問題 | 成本 | 最適合 | 最大風險 |
|---|---|---|---|---|
| 1 | 自我檢查的盲點 | 中 | 任何需要驗證的產出 | 驗收標準不明 |
| 2 | 任務太大、太慢 | 中 | 可獨立切分的大任務 | 整合衝突 |
| 3 | 方案品質不穩 | 高（N 倍） | 有自動測試的任務 | 沒有自動驗證時失效 |
| 4 | 單一模型盲點 | 高 | 高風險的設計決策 | 選出平均解 |
| 5 | 審查不夠深 | 中到高 | 上線前審查 | 意見衝突 |
| 6 | 指令失真 | 低 | 所有 subagent 場景 | 原話含雜訊 |
| 7 | 全面品質 | 最高 | 重要且複雜的專案 | 過度設計 |

## 4. 選擇口訣（Claude 的整理）

- 預設先加上 Pattern 6，它幾乎沒有成本。
- 一般任務加上 Pattern 1。
- 大任務用 Pattern 2。
- 有測試可以驗證時，用 Pattern 3。
- 重大決策用 Pattern 4。上線前審查用 Pattern 5。
- 重要且複雜的專案，才用 Pattern 7。

## 5. 相關文件（依標題推測，尚未逐篇核對）

- Pattern 1 ↔ `Pointwise 加 Pairwise 兩層檢查設計：Evaluator 與 SQL Agent`
- Pattern 3 ↔ `agent evaluation: Harness 2 & AB test 指南`
- Pattern 4 ↔ `Ensemble 方法與 Bias、Variance`
- 整體 agent 架構 ↔ `Structure of agent system`、`Hakka agent system reference`

## 6. 待學習（下一步）

- Best of N 如何用 git worktree 隔離環境，並設計自動驗證。

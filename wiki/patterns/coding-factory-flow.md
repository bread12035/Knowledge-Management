---
id: coding-factory-flow
title: Coding Factory 的 8 步開發流程（Coding factory flow）
type: pattern
summary: 一個需求先走 8 步（原文 → grill → AC → spec → 審查 → 定稿 → 架構與 Feature Map → 任務卡），再一次開發一個 leaf feature，接著 review、錯誤分析、交接；每一步由聊天驅動，順序由 db 強制，批准只由使用者給
domains: [ai-new-tech]
sources: [raw/ai-new-tech/coding-factory-flow-pattern.md#它是什麼（what）, raw/ai-new-tech/coding-factory-flow-pattern.md#怎麼運作（how）, raw/ai-new-tech/coding-factory-flow-pattern.md#決定與規則, raw/ai-new-tech/coding-factory-flow-pattern.md#容易搞錯]
evidence: [原文, 使用者決定, 討論結論, 我的判斷]
related: [pm-agent-system, acceptance-criteria, eval-criteria-checkers, red-team-eval, error-analysis-loop, state-machine-ownership, pm-agent-system-x-state-machine-ownership, cache-invalidation, promotion-gate]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# Coding Factory 的 8 步開發流程（Coding factory flow）

> 一個需求先走 8 步（原文 → grill → AC → spec → 審查 → 定稿 → 架構與 Feature Map → 任務卡），再一次開發一個 leaf feature，接著 review、錯誤分析、交接；每一步由聊天驅動，順序由 db 強制，批准只由使用者給

## 重點
- 這個流程是使用者的 Agent 開發精華，要列出並做成 bridge（[[pm-agent-system]]）{使用者決定}
- 8 步：需求原文 → grill（反問決策樹）→ acceptance criteria → spec → doc review → 定稿 → 架構與 Feature Map → 任務卡 {原文}
- 每一步由聊天驅動、順序由 db 強制：前一步沒 `done` 不能開始；上游內容改了，已完成的下游變 `stale` 依序重做 {原文}
- Step 6、7 的 Approve 只來自使用者；doc review 的 finding 分 `must` / `should` / `nit`，由使用者決定 `adopted` 或 `dismissed` {原文}
- Step 8 之後一次開發一個 leaf feature，再走 review、錯誤分析、交接 {原文}

## 細節
- Doc review 用 `elephant-goldfish-doc-reviewer`：全新 context、唯讀的 subagent 分階段審 spec {原文}
- AC 這一步用 `set-acceptance-criteria`（功能面 + 系統面，合計 ≤ 20 條，逐條確認），細節見 [[acceptance-criteria]] {原文}
- 錯誤分析與攻擊測試分別用 `fail-cases-error-analysis` 與 `red-team-error-analysis`，見 [[red-team-eval]] {原文}
- commit 13c45d2 之後的 4 條變更原文標「決定」但沒寫明是誰做的，這裡標 {討論結論} 不升級 {討論結論}

## 在設計中怎麼用
- 新功能從 grill 開始，不直接寫 spec；寫 spec 前先有可回答 pass / fail 的 AC。
- 每個需要人判斷的點都設成明確的批准關卡，不讓 agent 自己通過 {我的判斷}
- 上游改了就讓下游失效重做，而不是就地修補（和 [[state-machine-ownership]] 的轉換表、[[cache-invalidation]] 的整批失效同一個想法）{我的判斷}

## 未解與衝突
- 使用者決定要做成 bridge，但還沒指定和哪一頁接；候選是 [[state-machine-ownership]]（見 [[pm-agent-system-x-state-machine-ownership]]）或 [[promotion-gate]] {我的判斷}

## 相關
- [[pm-agent-system]]：推動這個流程的系統與原則
- [[acceptance-criteria]]：Step 3
- [[eval-criteria-checkers]]：AC 每條怎麼檢查
- [[red-team-eval]]：開發後的錯誤分析與攻擊測試
- [[error-analysis-loop]]：失敗回填
- [[state-machine-ownership]]：db 強制順序的系統設計對應
- [[pm-agent-system-x-state-machine-ownership]]：跨領域：步驟順序由 db 強制
- [[cache-invalidation]]：上游改了下游變 stale
- [[promotion-gate]]：人審關卡

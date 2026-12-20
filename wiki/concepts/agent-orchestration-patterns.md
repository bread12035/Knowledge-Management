---
id: agent-orchestration-patterns
title: 多 agent 的七種 orchestration pattern（Agent orchestration patterns）
type: concept
summary: 單一 agent 做大任務有自我檢查盲點、context 過長、指令層層變形三個問題；七種 pattern 各治其一，依成本由低到高選，預設先加逐字傳達
domains: [ai-new-tech]
sources: [raw/ai-new-tech/agent-seven-orchestration-patterns.md#1, raw/ai-new-tech/agent-seven-orchestration-patterns.md#2, raw/ai-new-tech/agent-seven-orchestration-patterns.md#3, raw/ai-new-tech/agent-seven-orchestration-patterns.md#4, raw/ai-new-tech/agent-seven-orchestration-patterns.md#5]
evidence: [演講整理, 我的判斷, 討論結論]
related: [agent-harness-design, harness2, grader-alignment, single-writer, two-layer-judge-check, ensemble-bias-variance, agent-orchestration-patterns-x-partition-by-key]
status: active
created: 2026-12-06
last_dreamed: 2026-12-20
review_count: 1
next_review: 2026-12-27
---
# 多 agent 的七種 orchestration pattern（Agent orchestration patterns）

> 單一 agent 做大任務有自我檢查盲點、context 過長、指令層層變形三個問題；七種 pattern 各治其一，依成本由低到高選，預設先加逐字傳達

## 重點
- 單一 agent 做大任務的三個問題：自己檢查自己看不到盲點、context 變長變雜、指令經多層傳遞後變形 {討論結論}
- 來源是 YouTube 影片「7 orchestration patterns backed by research」的整理；優劣與比較是 Claude 的分析，不是影片原文 {演講整理}{我的判斷}
- 預設先加 Pattern 6（逐字傳達使用者原話給 subagent，幾乎沒有成本），一般任務再加 Pattern 1（建構者 / 分析者分離）{我的判斷}
- 有自動測試時 Best of N 最有效；沒有自動驗證，選擇變主觀、效果大打折扣 {我的判斷}

## 細節
| # | Pattern | 做法 {演講整理} | 成本 | 最大風險 {我的判斷} |
| --- | --- | --- | --- | --- |
| 1 | Builder–Analyst split | A 做，B 在乾淨 context 驗證 | 中 | 沒有驗收標準時 B 挑剔無重點或放水 |
| 2 | Independent workstreams | 切成獨立的線各自做再整合 | 中 | 拆不乾淨時整合衝突 |
| 3 | Best of N | N 個 agent 各在獨立 git worktree 實作，自動驗證挑最佳 | 高（N 倍） | 沒有自動驗證就失效；方案太相似 |
| 4 | Multi-model committee | 多模型各提方案再匿名投票 | 高 | 選出最安全的平均解 |
| 5 | Specialist review panel | 每個 agent 只審一個領域 | 中到高 | 意見重複或衝突 |
| 6 | Verbatim relay | 使用者原話原封不動交給 subagent | 低 | 原話含雜訊或模糊時錯誤被放大 |
| 7 | Super-team loop | 4 → 1 → 5 依序組合 | 最高 | 過度設計；迴圈要有停止條件 |

- 選擇口訣：大任務用 2、有測試用 3、重大決策用 4、上線前審查用 5、重要且複雜才用 7 {我的判斷}
- 原文依標題推測的對應（尚未逐篇核對）：P1 ↔ 兩層檢查設計、P3 ↔ harness2 與 A/B test、P4 ↔ ensemble {我的判斷}

## 在設計中怎麼用
- Pattern 1 的分析者就是 evaluator，要給它明確驗收標準與校準（[[grader-alignment]]、[[two-layer-judge-check]]）{我的判斷}
- Pattern 2、3 的每個 agent 寫自己的範圍（worktree、自己的檔案），整合由一個人做，是 [[single-writer]] 的形式 {我的判斷}
- 這個 repo 的 dreaming 用了 Pattern 2 的形式：每份 raw 交給一個 subagent 寫自己的 note，wiki 只由主流程一個人寫 {我的判斷}
- 待學習：Best of N 如何用 git worktree 隔離並設計自動驗證 {討論結論}

## 相關
- [[agent-harness-design]]：使用者自己的 subagent 決策流程
- [[harness2]]：Best of N 與確認執行的評估方法
- [[grader-alignment]]、[[two-layer-judge-check]]：分析者 / 評審要校準
- [[single-writer]]：拆分後各寫各的
- [[ensemble-bias-variance]]：多模型委員會為什麼有效、何時沒效
- [[agent-orchestration-patterns-x-partition-by-key]]：跨領域：拆工作與依 key 分區

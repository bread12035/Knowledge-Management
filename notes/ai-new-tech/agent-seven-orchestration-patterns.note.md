---
raw: raw/ai-new-tech/agent-seven-orchestration-patterns.md
raw_sha256: cb80ebcf58ef7f4a0ff9e4fbceaa783faf8cc8c9d2ff9c504d124a08a7e1f7a5
source: ai-new-tech
title: Agent 七種 Orchestration Pattern 整理
generated: 2026-12-06
---
# Agent 七種 Orchestration Pattern 整理（note）

## 一句話
單一 agent 做大任務會有自我檢查盲點、context 過長、指令層層變形三個問題；七種 orchestration pattern 各針對其一，依成本由低到高選用，預設先加逐字傳達（Pattern 6）。

## 主張
原文證據標記對應：「做法」是使用者對 YouTube 影片「7 orchestration patterns backed by research」的整理 → {演講整理}；「優勢／劣勢／比較表／選擇口訣」原文明寫是 Claude 的分析、不是影片原文 → {我的判斷}；未標示的段落 → {討論結論}。原文沒有標為使用者決定的內容。

### §1 Why
- Orchestration 是用一個主 agent 或一套規則指揮多個 agent 完成工作 {討論結論} (§1)
- 單一 agent 做大任務的三個常見問題：自己檢查自己看不到盲點、context 變長變雜、指令經多層傳遞後變形 {討論結論} (§1)
- 七種 pattern 各自針對上述三個問題之一 {討論結論} (§1)

### §2 Pattern 1：建構者／分析者分離（Builder–Analyst Split）
- Agent A 負責做，Agent B 在乾淨的 context 中驗證與分析 {演講整理} (§2 P1)
- B 沒看過 A 的思考過程，不會被帶偏，較容易抓到盲點 {我的判斷} (§2 P1)
- 代價是多一次呼叫；B 沒有明確驗收標準時會挑剔無重點或直接放水 {我的判斷} (§2 P1)

### §2 Pattern 2：獨立工作線拆分（Independent Workstreams）
- 把任務切成幾條獨立的線，每個 agent 負責一條，最後再整合 {演講整理} (§2 P2)
- 可平行做、每個 agent 的 context 小而專注 {我的判斷} (§2 P2)
- 拆得不乾淨時整合會衝突（介面、命名不一致），需要整合者，拆分本身需要好的規劃 {我的判斷} (§2 P2)

### §2 Pattern 3：自動化評估的 Best of N
- N 個 agent 各在獨立的 git worktree 中實作，再用自動驗證挑出最佳方案 {演講整理} (§2 P3)
- 有測試或 benchmark 時選擇是客觀的，效果最好；worktree 讓各方案互不污染 {我的判斷} (§2 P3)
- 成本約 N 倍；沒有自動驗證時選擇變主觀、效果大打折扣；N 個方案可能太相似、缺少多樣性 {我的判斷} (§2 P3)

### §2 Pattern 4：多模型委員會（Multi-model Committee）
- 多個模型各自提方案，再匿名投票 {演講整理} (§2 P4)
- 不同模型盲點不同可互補；匿名投票降低對特定模型的偏好 {我的判斷} (§2 P4)
- 成本與延遲高、要串接多個模型；投票傾向選出「最安全的平均解」，創新方案可能被淘汰 {我的判斷} (§2 P4)

### §2 Pattern 5：專精分工的審查團隊（Specialist Review Panel）
- 每個 agent 只審查一個領域，例如 UX、Data {演講整理} (§2 P5)
- 審查者的 context 專注單一領域，深度比通才好，可依需求增減審查者 {我的判斷} (§2 P5)
- 領域切太細時意見重複或衝突，需要有人排優先順序；小改動也啟動全團隊會浪費成本 {我的判斷} (§2 P5)

### §2 Pattern 6：逐字傳達命令（Verbatim Relay）
- 把使用者的原話原封不動交給 subagent，避免指令在傳遞中偏離最初需求 {演講整理} (§2 P6)
- 避免傳話失真，成本最低，幾乎不用改架構 {我的判斷} (§2 P6)
- 原話可能含雜訊或與主 agent 的計畫衝突；原話模糊時沒人先釐清，錯誤會被放大 {我的判斷} (§2 P6)

### §2 Pattern 7：超級團隊 Agent 迴圈（Super-team Loop）
- 依序組合 Pattern 4 → 1 → 5：委員會定方案、建構者／分析者實作與驗證、專精團隊審查 {演講整理} (§2 P7)
- 覆蓋面最廣，設計、實作、品質把關各有對應 pattern {我的判斷} (§2 P7)
- 最貴、最慢、最難除錯，小任務會過度設計；迴圈需要停止條件，否則可能一直改不完 {我的判斷} (§2 P7)

### §3 比較表
- 成本：P6 低；P1、P2 中；P5 中到高；P3 高（N 倍）、P4 高；P7 最高 {我的判斷} (§3)
- 最適合：P1 任何需要驗證的產出；P2 可獨立切分的大任務；P3 有自動測試的任務；P4 高風險設計決策；P5 上線前審查；P6 所有 subagent 場景；P7 重要且複雜的專案 {我的判斷} (§3)
- 最大風險：P1 驗收標準不明；P2 整合衝突；P3 沒有自動驗證時失效；P4 選出平均解；P5 意見衝突；P6 原話含雜訊；P7 過度設計 {我的判斷} (§3)

### §4 選擇口訣
- 預設先加 Pattern 6（幾乎沒有成本），一般任務再加 Pattern 1 {我的判斷} (§4)
- 大任務用 Pattern 2；有測試可驗證時用 Pattern 3 {我的判斷} (§4)
- 重大決策用 Pattern 4，上線前審查用 Pattern 5；重要且複雜的專案才用 Pattern 7 {我的判斷} (§4)

### §5–6 相關文件與待學習
- 原文依標題推測（尚未逐篇核對）的對應：P1 ↔ Pointwise 加 Pairwise 兩層檢查設計；P3 ↔ Harness 2 & AB test 指南；P4 ↔ Ensemble 方法與 Bias、Variance；整體架構 ↔ Structure of agent system、Hakka agent system reference {我的判斷} (§5)
- 待學習：Best of N 如何用 git worktree 隔離環境並設計自動驗證 {討論結論} (§6)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki：agent-harness-design（scale-out、多 agent 架構）、harness2（P3 的自動驗證／Propose-Probe-Compose）、grader-alignment（P1 的 B 需要明確驗收標準；P4 匿名投票降偏差）、primary-guardrail-gate（驗收門檻）、golden-regression-gate（P3 的自動驗證）、deterministic-over-llm（能自動驗證就不靠主觀選）、agent-system-memory-layers-x-saga-compensation（P7 迴圈需要停止條件）、single-writer（P2 每條工作線一個寫入者）、progressive-disclosure（context 小而專注）
- 本 source 的 raw：pointwise-pairwise-two-layer-check-design（P1）、agent-evaluation-harness-2-ab-test-guide（P3）、ensemble-methods-bias-variance（P4）、structure-of-agent-system、hakka-agent-system-reference
- system-design：分工與整合的介面契約（P2 拆分要先定介面、命名）、職責分離／四眼原則與 code review（P1、P5）、平行 worker 與 fan-out / fan-in、retry 迴圈的停止條件與 dead-letter（P7）、ensemble / 投票式容錯（P4）

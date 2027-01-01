---
source_project: AI new tech & studies
source_file: claude/fold-subagents-into-main-loop-pattern.md
title: 什麼時候把 subagent 收回 main agent loop
first_exported: 2027-01-02
updated: 2027-01-02
---
---
name: fold-subagents-into-main-loop-pattern
aliases: [fold subagents, 把 subagent 收回主 agent, single agent loop, progressive disclosure, Building agents When to fold subagents]
date: 2026-12-29
sources: [對話「查詢並總結 Anthropic 技術文件 when to fold subagents」2026-12-29, https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop]
related: [[single-vs-multi-agent-decision-pattern]], [[magentic-orchestration-concepts]], [[idea-to-production-agent-playbook-pattern]]
---

# 什麼時候把 subagent 收回 main agent loop

原文：Diane Sarkis，Anthropic，2026-10-22。
`[已查證]` 2026-12-29 用瀏覽器讀過全文文字。圖沒有看。

## 一句話版本
很多情況下，一個 agent loop 加上「用到才載入」的 skills 和 tools，勝過多個 subagents。要不要收回，用 eval 決定。

## 為什麼需要它（why）
公司常讓每個 team 各做一個 subagent，再加一個 orchestrator。結果：

- 交接時掉資訊。
- subagent 越長越多，沒人負責。
- 每個 team 往 system prompt 加一句，規則互相衝突（原文稱 Frankenprompt）。
- 各 team 的 eval 只顧自己那段。
- 多一層呼叫，latency 變高。`[已查證]` 廠商案例：一家客戶改用單一 loop 後約快 2 倍。

## 它是什麼（what）
- **Agent loop**：模型反覆思考、呼叫 tool、看結果。
- **Subagent**：有自己 context 的另一個 agent。
- **Fold**：把 subagent 的工作收回 main agent。
- **Progressive disclosure**：平常只給簡短說明，用到才載入全文。
- **Skill**：一個 team 的做事步驟、規則、判斷。
- **Tool**：做動作、讀即時資料、回固定格式。驗證和審批閘門也放在 tool。
- **Knowledge base**：偶爾才需要的參考資料。

## 仍然使用 subagent 的三種情況
1. 單一 loop 因 context 太滿，表現可量測地變差。
2. 多個工作要平行做，各自的 context 用完可丟。
3. 一個 agent 選不好 tool，或 system prompt 指令互相衝突。

保留時：
- 優先讓 main agent 把 subagent 當 tool 呼叫。只有 subagent 必須直接和 user 對話時，才整段交出去。
- 按 context 切分工作。不要按問題類型切分。

## 怎麼運作（how）
Step 1：建 eval set。一套中央團隊的 end-to-end 題，加上每個 skill 的小題組。10 題好例子就能開始。
Step 2：先合併緊密相依的 subagents（互相接力、讀同一批資料、常一起被呼叫）。從共用 context、使用最多的開始。
Step 3：暫時留下的 subagent，改成當 tool 呼叫。這一版當 baseline。
Step 4：一次 fold 一個。prompt 變 skill，API 呼叫變 MCP tool。
Step 5：比較前後分數。也看哪幾題翻盤。每題跑不只一次。
Step 6：fold 版分數較差，才保留 subagent。

eval 要涵蓋：production 中每一條串接的 agent 鏈，以及每一條不能違反的規則。

評分指標：
- 回答品質：用 rubric 評最後訊息。
- 有 orchestrator 時：routing accuracy（有沒有選對 subagent）。
- fold 之後：有沒有載入對的 skill、呼叫對的 tool。

### 小例子（原文案例的簡化）
- 輸入：support agent 被問到貨日。
- 改動：把一個 subagent 併入另一個。
- 輸出：latency 變低。但 main agent 自己查訂單就回答，沒有去問 shipping specialist 要到貨日。原本通過的流程壞了。
- 這個錯兩次執行只出現一次。

## 組織分工
- 一個小的中央團隊負責 system prompt 和 end-to-end 品質。
- 各 team 從「擁有 agent」改成「擁有 skills 和 tools」。
- 新的 skill、tool、eval 上線前由中央團隊審。

## 原文提到的工具
- `/claude-api build-eval`、`prompt-audit`、`hillclimb`、`cost-optimize`。
- `/skill-creator`、`/skill-doctor`。
- migration kit：https://github.com/anthropics/single-agent-loop-kit （沒有開過）。
- tool 定義超過 30–50 個時，選 tool 的表現傾向變差。用 tool search 延後載入。

## 容易搞錯
- 「以後不要用 subagent」：原文沒有這樣說。驗證、平行工作、權限分隔仍然適合。
- 「分數沒掉就安全」：總分相同時，個別題目仍可能翻盤。
- 「廠商比較等於通則」：效果數字是 Anthropic 自己的案例。自己的系統要用自己的 eval 驗證。

## 和舊 note 的關係
[[single-vs-multi-agent-decision-pattern]] 回答「何時才加 subagent」。本篇回答「已經加了，怎麼安全地收回」。

## 待決與下一步
- `[待決]` 使用者的系統中，有沒有該 fold 的 subagent？還沒盤點。
- 下一步：怎麼為 fold 建 eval set。

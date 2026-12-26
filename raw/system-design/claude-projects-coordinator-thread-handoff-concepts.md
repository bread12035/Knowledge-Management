---
source_project: system design & code style
source_file: claude/claude-projects-coordinator-thread-handoff-concepts.md
title: Coordinator + threads，以及 handoff
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: claude-projects-coordinator-thread-handoff-concepts
aliases: [coordinator, threads, Claude Projects beta, handoff, 交接, 派工單, subagent, 調度者]
date: 2026-12-22
sources: ["Claude Projects coordinator / threads 與 always-on 維運 agent 討論, 2026-12-22"]
related: [[event-driven-mediator-vs-broker-topology-comparison]], [[always-on-agent-coordinator-mediator-usage-deviation-pattern]]
---

# Coordinator + threads，以及 handoff

## 一句話版本
以前是人當調度員。新版是一個 agent 當調度員。

## 為什麼需要它（why）
多個 session 時，分工、交接、合併結果都要人做。

## 它是什麼（what）
| 名詞 | 白話 |
|---|---|
| Coordinator | 主聊天室。拆工作、派工、追進度、看結果 |
| Thread | 做一件事的獨立 session |
| Project memory | 所有 thread 共同讀寫的筆記 |
| Handoff | 一個 agent 把工作交給另一個 agent 時傳的內容 |

Thread 像 subagent：各有自己的 context，做完回報。不同處：人可以直接打開 thread 指揮它。Thread 自己還能再開 subagent。`[已查證]`

來源：https://claude.com/resources/articles/projects-redesigned 、https://code.claude.com/docs/en/claude-projects

## 怎麼運作（how）
- Step 1：人在 coordinator 說「修登入 bug」。
- Step 2：coordinator 寫派工單，開 thread。
- Step 3：thread 做事，過程留在 thread 裡。
- Step 4：thread 回報。Coordinator 看得到回報，看不到每一步。`[已查證]`

交接欄位是通用設計做法，不是 Claude Projects 公開的內部格式。`[建議]`

| 派工 | 回報 |
|---|---|
| Goal：要做到什麼 | Status：完成、失敗、需要人決定 |
| Context：已知什麼 | Result：做出什麼 |
| Constraints：不可以做什麼 | Evidence：怎麼確認是對的 |
| Done：怎樣算完成 | Open：什麼沒解決 |

## 取捨
以下主要是推論。`[建議]`

| 角度 | 好處 | 代價 |
|---|---|---|
| 系統 | 可平行。雲端 thread 在關電腦後繼續 | Coordinator 是瓶頸。可能改到同一份東西 |
| Agent | 每個 thread 的 context 乾淨 | 交接會掉資訊 |
| User | 一個地方下指令 | 控制感較低。額度用得快（官方有說明） |

- 適合：多件彼此獨立的工作。
- 不適合：一次一層、需要連續對話的學習。

## 容易搞錯 / 失敗診斷
症狀：thread 改了不該改的東西。原因：派工單漏了 Constraints。修法：派工前檢查四個欄位。

## 待決與下一步
- 下一步：project memory，哪些事讓所有 thread 自己讀到，不用每次寫進派工單。

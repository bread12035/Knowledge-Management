---
source_project: system design & code style
source_file: claude/always-on-agent-coordinator-mediator-usage-deviation-pattern.md
title: Always-on 維運 agent：coordinator 當 mediator 查用量偏離
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: always-on-agent-coordinator-mediator-usage-deviation-pattern
aliases: [用量偏離偵測, 光阻用量偏離, 維運 coordinator, always-on agent operation, mediator agent, 中介架構 agent]
date: 2026-12-22
sources: ["Claude Projects coordinator / threads 與 always-on 維運 agent 討論, 2026-12-22"]
related: [[event-driven-mediator-vs-broker-topology-comparison]], [[mediator-progress-reply-queue-vs-task-table-comparison]], [[always-on-agent-event-inbox-session-outbox-loop-concepts]], [[agent-session-lane-per-session-sequential-cross-session-parallel-pattern]], [[always-on-agent-operation-tool-tier-memory-auth-pattern]], [[claude-projects-coordinator-thread-handoff-concepts]]
---

# Always-on 維運 agent：coordinator 當 mediator 查用量偏離

## 一句話版本
程式偵測偏離。Coordinator 決定查什麼。Thread 各查一個原因。

## 為什麼需要它（why）
實際用量和預測用量可能偏離。採購需要知道偏多少、多久、可能原因。「有沒有偏離」是固定計算。「為什麼偏離」的查法不固定。

## 它是什麼（what）
| 角色 | 做什麼 | 對應 |
|---|---|---|
| 程式 + Timer | 定時比對，超過門檻才發 event | Initiating event 的來源 |
| Event Inbox | 所有 event 的單一入口 | always-on 閉環 |
| Coordinator | 開 case、派工、記進度、彙整 | Event mediator |
| Thread | 只查一個原因，回報 | Event processor |
| Outbox | 把 report 給採購 | always-on 閉環 |

和 mediator topology 的不同處：教科書例子的步驟和順序是固定的。這裡的 mediator 是 LLM，派工可能每次不一樣。

和 broker 的不同處：這裡需要一個角色彙整原因，所以用 mediator。`[建議]`

## 怎麼運作（how）
例子（數字是假設的）：預測 100 L，實際 70 L，門檻 ±15%。

- Step 1：Timer 觸發程式。程式算出 -30%，發 event 進 Inbox。
- Step 2：Coordinator 開 case。同一個偏離再出現時，更新同一個 case。
- Step 3：同一個 case 的 event 走同一條 lane。
- Step 4：Coordinator 平行派 thread：PM 或停機、cycle time、投片量。
- Step 5：每個 thread 回報：有沒有、證據、能解釋多少。
- Step 6：Coordinator 把 report 寫入 Outbox。

輸出：

```
狀況：材料 A 用量比預測低 30%（70 / 100 L）
持續：9 天
已確認：機台 X 做 PM 3 天，約解釋 18 L
推測：剩下 12 L 可能是投片量下修（未確認）
影響：庫存 DOI 變長，建議先確認下一批叫貨量
```

## 決定與規則
- 使用者的構想：coordinator 配 timer；偏離時起 thread 查 cycle time、PM 等原因；能查就查並出 report；查不到就描述狀況、持續多久、推測原因給採購。
- `[建議]` 偵測交給程式，不交給 agent（理由：結果一致、便宜）。
- `[建議]` Report 分開寫「已確認」和「推測」。
- `[建議]` 偏高和偏低分開查。PM 或 cycle time 延長通常讓同期用量變少。偏高查 rework、dispense 量改變。`[未查證]`
- `[建議]` Agent 只有唯讀 tool。叫貨量由採購決定。
- `[建議]` 每次都查同樣幾件事時，用固定流程。查法要看前一步結果時，才用 thread。

## 容易搞錯 / 失敗診斷
| 症狀 | 原因 | 修法 |
|---|---|---|
| 用量看起來偏低 | 資料晚到 | 先查資料本身 |
| 同一偏離開很多 case | 每次 timer 都當新事件 | 用同一個 case key 更新 |

## 待決與下一步
- `[待決]` 偏離門檻和持續多久才開 case。
- `[待決]` 是否採用「程式偵測 + agent 調查」的分工。
- 下一步：定義偏離規則。

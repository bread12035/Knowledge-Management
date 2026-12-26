---
source_project: system design & code style
source_file: claude/always-on-agent-operation-tool-tier-memory-auth-pattern.md
title: Always-on agent 做系統維運：tool 分級、memory、auth
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: always-on-agent-operation-tool-tier-memory-auth-pattern
aliases: [維運 agent, operation agent, 一線值班 agent, AIOps agent, tool 風險分級, agent runbook 權限]
date: 2026-12-22
sources: [Always-on agent 用於 operation 的設計討論, 2026-12-22]
related: [[always-on-agent-event-inbox-session-outbox-loop-concepts]], [[agent-session-lane-per-session-sequential-cross-session-parallel-pattern]], [[authn-authz-every-layer-verifies-decision]], [[pagerduty-escalation-chatops-runbook-pattern]], [[always-on-agent-coordinator-mediator-usage-deviation-pattern]]
---

# Always-on agent 做系統維運：tool 分級、memory、auth

## 一句話版本

Agent 當一線值班。簡單的問題自己解決。解決不了或超出權限，就通知二線。設計重點是先決定 agent 可以自己做到哪裡。

## 為什麼需要它（why）

- 一線值班原本是助理工程師或工程師。很多問題簡單，不需要升到二、三線。
- Agent 可以用 timer 過一陣子回頭檢查問題有沒有解決。
- Agent 可能判斷錯。查錯 log 沒有傷害。重啟錯服務會讓問題變大。所以每個動作要有不同的門檻。

## 它是什麼（what）

主幹（`[決定]` 使用者的設計）：

- **Inbox**：收 event，觸發 agent session。
- **Timer**：定期或依 agent / 人的設定發出 event。
- **Agent**：有 tool、memory、auth 模組。
- **Outbox**：把結果回給使用者。

名詞：

- **Runbook**（處理手冊）：寫什麼症狀、可以做什麼、怎樣算解決。
- **Escalation**（升級）：交給下一線的人。
- **RBAC**（K8s 的權限規則）：誰能對什麼資源做什麼。
- **HPA**（K8s 自動調整 pod 數量的功能）。
- **Commit SHA**：某一版 code 的編號。
- **Prompt injection**（資料裡藏指令，騙 agent 照做）。

## 怎麼運作（how）

例子。輸入：alert「服務 A p99 延遲 3 秒」。

- Step 1：Alert 進 inbox。同一事故的 alert 進同一個 session。
- Step 2：Agent 讀 runbook 和事故紀錄。
- Step 3：Agent 用唯讀 tool 查證。發現 CPU 滿載，最近沒有部署。
- Step 4：Agent 呼叫 `scale_service(A, +2)`。程式檢查上限，然後執行。
- Step 5：Agent 設 10 分鐘的 timer。
- Step 6：延遲低於 runbook 的門檻就結案。否則通知二線。

輸出：「A 已恢復。我把 pod 從 3 個加到 5 個。」

## 決定與規則

### Tool 按風險分級

| 級別 | 規則 | Tool 例子 |
|---|---|---|
| L0 唯讀 | 自己做 | log、metrics、K8s events、最近部署紀錄、runbook |
| L1 可恢復的小動作 | 自己做，有次數和數量上限 | rolling restart（逐一換 pod）、上限內加 pod |
| L2 影響較大 | 二線同意才做 | rollback 版本、超過上限的擴容 |
| L3 禁止 | 不提供 tool | 刪除資源、`exec` 進 pod、讀 Secret、改 DB |

- `[建議]` 分級表如上。使用者原本提出看 log、重啟（標為需要討論）、加 pod。
- `[建議]` 另外需要：查 metrics、查最近的變更、讀寫事故紀錄、通知二線（附症狀、證據、已做的動作）。二線沒回應時，timer 再通知一次。

### Auth

- `[建議]` 不直接給 agent kubectl。給窄的 tool，例如 `restart_service(name)`。
- `[未查證]` 重啟需要 `patch deployment` 權限。這個權限也能改 image。RBAC 分不出兩者，要靠 tool 限制。RBAC 仍要設最小權限。
- `[建議]` 上限用程式強制執行，不靠 prompt。

### Memory

- `[建議]` Runbook：由人審核。
- `[建議]` 事故紀錄：這次做了什麼、做了幾次。
- `[建議]` Source code 不存進 memory。用唯讀 tool，依線上版本的 commit SHA 讀。
- `[建議]` Memory 只記指標：服務對應哪個 repo、查過哪些檔案、結論、當時的 SHA。

## 容易搞錯 / 失敗診斷

| 症狀 | 原因 | 修法 |
|---|---|---|
| Agent 很有信心但判斷錯 | 讀到的 code 不是線上版本 | 依線上的 commit SHA 讀 |
| 密碼出現在 LLM、紀錄或通知 | code 或設定檔含密碼 | 讀出前掃描並遮蔽，不開放設定檔 |
| Agent 照著 log 或註解裡的指令做 | Prompt injection | code 和 log 只當證據，動作由 runbook 和程式檢查決定 |
| Agent 開始改 code | 超出一線職責 | 一線只止血，要改 code 就升級 |
| 又貴又抓錯重點 | 整個 repo 塞進 context | 搜尋後只讀相關檔案和行數 |
| 手動加的 pod 數量被改回 | `[未查證]` HPA 可能蓋掉手動設定 | 擴容 tool 要考慮 HPA |

## 待決與下一步

- `[待決]` 重啟要不要讓 agent 自己做，還是要人同意。
- `[待決]` L1 的次數和數量上限。
- `[待決]` 公司是否允許把 source code 送到使用的模型。
- 下一步：事故紀錄要存哪些欄位，讓 agent 醒來後接得上，也不會用到舊資訊。

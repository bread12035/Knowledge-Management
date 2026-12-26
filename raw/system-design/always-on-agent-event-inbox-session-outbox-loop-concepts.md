---
source_project: system design & code style
source_file: claude/always-on-agent-event-inbox-session-outbox-loop-concepts.md
title: Always-on agent：Event Inbox → Agent session → Outbox 的閉環
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: always-on-agent-event-inbox-session-outbox-loop-concepts
aliases: [always-on agent, 常駐 agent 系統設計, event inbox, agent outbox, 事件驅動 agent, agent 閉環]
date: 2026-12-21
sources: [Always-on agent 系統設計討論, 2026-12-21]
related: [[agent-session-lane-per-session-sequential-cross-session-parallel-pattern]], [[scheduled-task-session-bound-vs-fresh-session-comparison]], [[event-trigger-cronjob-vs-db-polling-notify-deadline-comparison]], [[outbox-separate-table-vs-business-table-flag-comparison]], [[authn-authz-every-layer-verifies-decision]], [[always-on-agent-coordinator-mediator-usage-deviation-pattern]]
---

# Always-on agent：Event Inbox → Agent session → Outbox 的閉環

## 一句話版本

Always-on agent 不是一個一直醒著的程式。它是一個隨時能收 event 的系統。Event 一來，就喚醒 agent session。做完就休眠。結果由 outbox 通知使用者。

## 為什麼需要它（why）

- 人不能一直盯著系統。
- 問題發生、處理、確認有沒有好，都需要有人在場。
- 要解決的事：agent 在沒人盯著時，也能接事、做事、回頭檢查、再通知人。

## 它是什麼（what）

- **Event Inbox**（事件收件匣）：所有 event 的單一入口。它像郵局的收件窗口。不同處：它還要決定這個 event 交給哪個 session。
- **Agent session**：agent 處理一件事的上下文。被 event 喚醒，做完就休眠。
- **Timer**（計時器）：時間到就產生 event。
- **Memory**：session 的狀態存放處。休眠時，狀態留在這裡。
- **Tool**：agent 做事用的能力。
- **Auth**：每次 tool 呼叫都要通過權限檢查。
- **Outbox**（寄件匣）：要通知使用者的訊息，先記在這裡，再由送出的程式寄出。

## 怎麼運作（how）

小例子：使用者說「服務 A 變慢了」。

- Step 1：訊息進 Event Inbox，類型是 `user_msg`。
- Step 2：Inbox 把 event 交給對應的 agent session。Agent 從 memory 載入前後文。
- Step 3：Agent 用 tool 查 log 並修正。每個 tool 呼叫都通過 auth 檢查。
- Step 4：Agent 註冊一個 timer：「10 分鐘後檢查延遲」。Session 休眠。
- Step 5：10 分鐘後，timer 發出 event，進 Inbox，再喚醒 agent。Agent 檢查問題有沒有改善。
- Step 6：改善了，就寫入 outbox，通知「已恢復」。沒改善，就再處理，或通知使用者。

輸出：使用者收到「服務 A 已恢復」。

使用者回覆（例如「好，請重啟」）會變成新的 event，回到 Inbox。所以整個系統是閉環，不是直線。

## 決定與規則

- 使用者對主幹的理解（inbox → session → 用 timer 回頭檢查 → outbox 通知），討論後確認方向正確。
- `[建議]` Timer 和 user 是同一種入口，都只是產生 event 的來源。Timer 不直接叫 agent，一律走 Inbox。
- `[建議]` Agent 註冊 cronjob，意思是「寫入一個未來的 event」。時間到了，它和 user 訊息走同一條路。
- `[建議]` Outbox 後面要接回 Inbox：使用者的回覆是新的 event。

## 容易搞錯 / 失敗診斷

- 症狀：以為 always-on 是 agent 一直在跑。原因：把「系統隨時能收 event」當成「agent 不休眠」。修法：session 被喚醒、做完就休眠，狀態存在 memory。
- 症狀：把 timer 畫成直接叫 agent 的另一條路。原因：只看到「時間到了要做事」。修法：timer 只發 event 進 Inbox，入口只留一個。
- 症狀：流程畫成一條直線，停在 outbox。原因：漏了使用者的回覆。修法：回覆也進 Inbox。

## 待決與下一步

- 下一步：同一個 session 同時收到兩個 event 時，怎麼處理。見 [[agent-session-lane-per-session-sequential-cross-session-parallel-pattern]]。

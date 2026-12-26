---
source_project: system design & code style
source_file: claude/agent-session-lane-per-session-sequential-cross-session-parallel-pattern.md
title: Agent session 的順序：同一個 session 循序，不同 session 平行
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: agent-session-lane-per-session-sequential-cross-session-parallel-pattern
aliases: [per-session ordering, session lane, 同 session 循序跨 session 平行, agent worker 設計, event 排隊, 多 worker vs 單 worker]
date: 2026-12-21
sources: [Always-on agent 系統設計討論, 2026-12-21]
related: [[always-on-agent-event-inbox-session-outbox-loop-concepts]], [[partition-by-key-hash-routing-vs-locks-comparison]], [[lost-update-lock-vs-version-check-single-pod-pattern]], [[case-study-3c-recycling-service-sequential-vs-worker-pool]]
---

# Agent session 的順序：同一個 session 循序，不同 session 平行

## 一句話版本

分界線不是 event 的數量。分界線是：兩個 event 有沒有共用同一個 session 的 state。
共用同一個 session，就循序處理。不同 session，就平行處理。

## 為什麼需要它（why）

- Agent session 有一份 memory。同一個 session 的 event 都讀寫這一份。
- 兩個 worker 同時改它，會發生 lost update（後寫的蓋掉先寫的）。
- 要解決的事：多個 event 同時進來時，結果仍然正確。

## 它是什麼（what）

- **Session_id**：session 的編號，用來決定 event 屬於哪個 session。
- **Lane**：每個 session 一條佇列。同一條 lane 的 event 排隊。
- **Worker**：真正執行 event 的程式。它像櫃台的行員。不同處：行員數量只影響速度，不影響結果對不對。

## 怎麼運作（how）

小例子：session S1 先收到 E1「重啟服務」，緊接著收到 E2「取消重啟」。

平行處理（錯）：

- 兩個 worker 同時讀 S1，都看到「尚未重啟」。
- E2 判斷「沒東西可取消」。E1 照常重啟。
- 使用者的取消失效。

循序處理（對）：

- E1 做完，寫回 memory：「已重啟」。
- E2 再讀，看到「已重啟」，回覆「來不及取消，已重啟」。

規則：

- Step 1：Inbox 依 session_id，把 event 放進各自的 lane。
- Step 2：同一條 lane，一次只交給一個 worker。做完一個，才給下一個。
- Step 3：不同 lane 同時跑。S1 的 E1 和 S2 的 E3 由不同 worker 處理，互不等待。

## 決定與規則

- 使用者的判斷：多個 worker 去接，或一個 worker 循序處理，兩種都有可能，要看情況設計。
- `[建議]` 看情況的分界線，是「是否共用同一個 session state」，不是 event 數量或 thread 數量。
- `[建議]` 兩種設計可以合併：session 之間用多個 worker 平行，session 內循序。這和 [[partition-by-key-hash-routing-vs-locks-comparison]] 是同一個想法（用 key 分流，取代鎖）。
- `[建議]` Worker 的數量只影響吞吐量，不影響正確性。
- `[建議]` 同一個 session 內，後面的 event 要等前面的。Agent 處理一個 event 可能很久（LLM 加 tool）。通常可接受，因為同一個 session 內的動作本來就有先後關係。
- `[待決]` 實際專案要用哪一種設計，使用者還沒選。

## 容易搞錯 / 失敗診斷

- 症狀：以為「兩個 event = 兩個 thread」。原因：把 event 數量當成平行的依據。修法：先問它們有沒有共用 session state。
- 症狀：取消、停止類的 event 失效。原因：同一個 session 的兩個 event 被平行處理，讀到舊 state。修法：同一個 session 用同一條 lane 循序處理。

## 待決與下一步

- `[待決]` E1 還在跑時，E2 又進來。要照順序排隊、合併，還是中斷 E1（例如使用者說「停」）。
- 下一步：處理上面這個問題，也就是同一個 session 內，排隊中的 event 該排隊、合併，還是中斷。

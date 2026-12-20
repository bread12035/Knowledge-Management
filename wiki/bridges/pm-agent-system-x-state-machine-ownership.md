---
id: pm-agent-system-x-state-machine-ownership
title: PM agent 的 db 流程 ↔ DB 狀態機（PM agent system × State machine ownership）
type: bridge
summary: 兩者都把「現在走到哪一步、誰能推進」存在資料庫，並讓資料庫而不是呼叫者擋住不合法的跳轉；PM 靠唯一寫入口與 stale 標記，GG 靠轉換表、trigger 與每個狀態一個寫入者
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/pm-agent-design-pattern.md#怎麼運作（how）, raw/ai-new-tech/pm-agent-design-pattern.md#決定與規則, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#4, raw/system-design/case-study-3c-recycling-service-workflow-to-module-and-state.md#6]
evidence: [原文, 討論結論, 我的判斷]
related: [pm-agent-system, state-machine-ownership, single-writer, state-transition-authz]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# PM agent 的 db 流程 ↔ DB 狀態機

> 兩者都把「現在走到哪一步、誰能推進」存在資料庫，並讓資料庫而不是呼叫者擋住不合法的跳轉；PM 靠唯一寫入口與 stale 標記，GG 靠轉換表、trigger 與每個狀態一個寫入者

## 對照
| | AI new tech：[[pm-agent-system]] | System design：[[state-machine-ownership]] |
| --- | --- | --- |
| 解決的問題 | agent 跳步、在前一步沒完成時就開始下一步 {原文} | 多個模組處理同一張單時未審核就付款、重複付款 {討論結論} |
| 機制 | 所有寫入走 `ops.apply_batch()`；db 強制前一步 `done` 才能開始；上游改了下游變 `stale`；批准只有使用者能給 {原文} | `order_transitions` 表列合法轉換，trigger 在更新前檢查；每個狀態只有一個寫入者 {討論結論} |
| 代價 / 限制 | 單機 SQLite、單一寫入口，不處理多寫入者並行 {我的判斷} | 轉換表要維護；邏輯分散在程式與 DB 兩處 {討論結論} |

## 共同原理
- 流程狀態是資料，不是呼叫者腦中的假設；順序由儲存層強制，呼叫者寫錯也跳不過去 {我的判斷}
- 推進狀態的權限是收斂的：PM 是唯一寫入口加「批准只有使用者」，GG 是每個狀態唯一的寫入者（[[single-writer]]）{我的判斷}

## 差異
- 寫入者：PM 只有一個寫入口、由不同 skill 呼叫；GG 有多個模組各自擁有不同狀態，權限掛在轉換表上（[[state-transition-authz]]）{我的判斷}
- 上游變更：PM 有 `stale`，上游改了會讓已完成的下游重做；GG 的單是往前走的，回頭用例外狀態（`MISMATCH`、`RETURNING`）表達，沒有「下游失效」的概念 {我的判斷}
- 人：PM 的批准一定是人；GG 的轉換多數由服務身份自動推進，人只在 `PAY_FAILED` 等例外接手 {我的判斷}

## 在設計中怎麼用
- 設計 agent 工作流程時，把步驟狀態放進 db、加一張「哪一步可以接哪一步」的表，比在 prompt 裡要求 agent 照順序可靠 {我的判斷}
- 上游產物會被改的流程（需求 → 設計 → 程式），從 PM 借 `stale` 標記；只會往前的業務流程，用 GG 的例外支線即可 {我的判斷}

## 相關
- [[pm-agent-system]]：P1 唯一寫入口、P10 順序由 db 強制
- [[state-machine-ownership]]：轉換表與每個狀態一個寫入者
- [[single-writer]]：兩邊共同的寫入收斂
- [[state-transition-authz]]：GG 把權限掛在轉換表上

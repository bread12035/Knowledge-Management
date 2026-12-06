---
id: skill-state-x-scheduled-task-modes
title: SKILL.state 的固定 prompt ↔ 排程任務的綁定與新 session
type: bridge
summary: 兩邊都在選「帶著累積的歷史繼續」還是「每次從乾淨的入口加明確狀態重新開始」；後者成本固定、不帶錯誤假設，代價是狀態要事先寫成結構
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/hakka-agent-system-reference.md#3.4, raw/ai-new-tech/hakka-agent-system-reference.md#3.5, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#4, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#6, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#7]
evidence: [原文, 討論結論, 我的判斷]
related: [skill-state, scheduled-task-modes, km-dreaming-design, agent-system-memory-layers]
status: active
created: 2026-12-06
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# SKILL.state 的固定 prompt ↔ 排程任務的綁定與新 session

> 兩邊都在選「帶著累積的歷史繼續」還是「每次從乾淨的入口加明確狀態重新開始」；後者成本固定、不帶錯誤假設，代價是狀態要事先寫成結構

## 對照
| | AI new tech：[[skill-state]] | System design：[[scheduled-task-modes]] |
| --- | --- | --- |
| 解決的問題 | 每步 prompt 隨歷史變長（O(T²)）{原文} | 綁定 session 的上下文每次接續都累積，成本上升、錯誤假設被帶到下一次 {討論結論} |
| 機制 | 每步只給程序規格 + 結構化狀態 + 最新觀察，推理丟棄 {原文} | 每次新 session 只讀自給自足的 prompt，跨次狀態存在檔案或 doc {討論結論} |
| 代價 / 限制 | 早期沒寫進 state 的觀察會消失 {原文} | 沒有記憶、冷啟動要重讀環境、需要人確認的動作沒人在就停 {討論結論} |

## 共同原理
- 累積歷史讓每次的成本與出錯機會一起長大；固定入口加明確狀態讓每次大小固定、可重現 {原文}{討論結論}{我的判斷}
- 能不能這樣做取決於「需要的東西是否已寫成結構」：SKILL.state 的 schema、新 session 的 checkpoint 檔與自給自足 prompt {原文}{討論結論}
- 都要處理重複執行：state patch 由 runtime 驗證合併；新 session 用 idempotency key 讓重做只算一次 {原文}{討論結論}

## 差異
- SKILL.state 的單位是一個任務內的「一步」，狀態由 runtime 合併；排程的單位是「一次執行」，狀態由任務自己寫進檔案 {我的判斷}
- 排程還多一個面向：授權。綁定 session 帶著已核准的權限，新 session 沒有；所以要把「需要人決定」的步驟改成寫清單等人確認 {討論結論}
- Persistent subagent 的 resume 保留完整歷史，又回到 O(T²)，正是綁定 session 的同一個代價 {原文}{我的判斷}

## 在設計中怎麼用
- 週期性的 agent 工作（例如這個 repo 的 dreaming）：每次從固定的規則檔與狀態檔開始，不依賴對話記憶；這個 repo 的 `prompts/dream.md`、`dream/state.json`、`dream/log.md` 就是這個角色（[[km-dreaming-design]]）{我的判斷}
- 判斷要不要保留歷史：下一次需要「為什麼變成這樣」嗎？需要就寫進 log（像 EXEC_PLAN 的 Decision Log，見 [[agent-system-memory-layers]]），不要靠對話累積。

## 相關
- [[skill-state]]、[[scheduled-task-modes]]：兩端的細節
- [[km-dreaming-design]]：本 repo 的排程與狀態檔
- [[agent-system-memory-layers]]：歷史寫進檔案而不是對話

---
id: agent-orchestration-patterns-x-partition-by-key
title: 多 agent 拆工作 ↔ 依 key 分區
type: bridge
summary: 兩邊都靠「每份資料只交給一個執行者」從源頭消除衝突；代價都是拆不乾淨時要整合、共用位置仍會撞，所以共用的東西要另有單一寫入者
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/agent-seven-orchestration-patterns.md#2, raw/ai-new-tech/anthropic-agent-memory-guide.md#6.2, raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md#為什麼需要它（why）, raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md#決定與規則]
evidence: [演講整理, 原文, 討論結論, 我的判斷]
related: [agent-orchestration-patterns, partition-by-key, single-writer, km-dreaming-design, dreaming]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 多 agent 拆工作 ↔ 依 key 分區

> 兩邊都靠「每份資料只交給一個執行者」從源頭消除衝突；代價都是拆不乾淨時要整合、共用位置仍會撞，所以共用的東西要另有單一寫入者

## 對照
| | AI new tech：[[agent-orchestration-patterns]] | System design：[[partition-by-key]] |
| --- | --- | --- |
| 解決的問題 | 單一 agent context 過長；多個 agent 寫同一張表會互相覆蓋（LAB 57 個事實只留 41 個）{演講整理}{原文} | 重做很貴或衝突多時，等待與重做都痛 {討論結論} |
| 機制 | Pattern 2 把任務切成獨立的線，每個 agent 一條；Best of N 每個 agent 一個 worktree {演講整理} | `hash(key) % N`，同一個 key 永遠交給同一個 worker {討論結論} |
| 代價 / 限制 | 拆不乾淨時整合衝突（介面、命名），需要整合者 {我的判斷} | head-of-line blocking、負載不均、共用位置仍會撞 {討論結論} |

## 共同原理
- 衝突最便宜的處理是讓它不發生：每份資料只有一個執行者（[[single-writer]]），不需要鎖也不需要重做 {討論結論}{原文}
- 拆分的 key 要和要保護的東西一致：LAB 任務改成「每份合約一頁」，分區要「保護哪種資源就用哪種 key」{原文}{討論結論}
- 拆完之後的共用位置仍會撞：多個 agent 要更新同一份 index、多個 worker 要更新同一個計數，所以共用的東西要另有一個整合者或單一寫入者 {討論結論}{我的判斷}

## 差異
- 分區是確定性的雜湊，執行者不需要互相溝通；agent 拆工作通常靠主 agent 判斷，拆得好不好取決於規劃 {我的判斷}
- 分區的同一個 key 天生依序；agent 的獨立工作線之間沒有順序，最後要一次整合 {討論結論}{我的判斷}

## 在設計中怎麼用
- 這個 repo 的 dreaming 就是這樣：每份 raw 交給一個 subagent，只寫自己那一份 note（key = raw slug）；wiki 與 `_index.md` 是共用位置，只由主流程一個人寫（[[km-dreaming-design]]）。
- 設計多 agent 流程時：先決定拆分的 key，列出拆完之後仍共用的位置，再指定誰是那些位置的唯一寫入者。

## 相關
- [[agent-orchestration-patterns]]、[[partition-by-key]]：兩端的細節
- [[single-writer]]：共同的原則
- [[km-dreaming-design]]：本 repo 的拆分方式
- [[dreaming]]：LAB 併購任務的例子

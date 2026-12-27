---
id: partition-by-key
title: 依 key 分區（Partition by key）
type: pattern
summary: 用 hash(key) % N 把同一個 key 永遠交給同一個 worker，讓衝突在源頭消失；分區 hash 決定「誰來做」，版本 hash 判斷「資料變了沒」，分區之後仍要保留 CAS 並保護跨 key 的共用位置
domains: [system-design]
sources: [raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md#為什麼需要它（why）, raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md#它是什麼（what）, raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md#三種做法對照, raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md#Hash 整理：兩種用途, raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md#決定與規則, raw/system-design/pessimistic-lock-vs-occ-cas-comparison.md#4]
evidence: [討論結論, 我的判斷, 示意]
related: [pessimistic-lock, single-writer, worker-pool-claim, versioned-write, agent-orchestration-patterns-x-partition-by-key, time-ordered-id]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 依 key 分區（Partition by key）

> 用 hash(key) % N 把同一個 key 永遠交給同一個 worker，讓衝突在源頭消失；分區 hash 決定「誰來做」，版本 hash 判斷「資料變了沒」，分區之後仍要保留 CAS 並保護跨 key 的共用位置

## 重點
- 三種避開 race condition 的做法：悲觀鎖讓後到者等、樂觀鎖讓後到者重做、partition by key 讓兩個 worker 拿不到同一份資料 {討論結論}
- 重做很貴（LLM 呼叫、付款）或衝突很多時，等待與重做都痛；分區讓衝突不發生，是做到 [[single-writer]] 的一種方法 {討論結論}
- Hash 有兩種用途：分區 hash（處理前算 `hash(key)`，回答「誰來做」）與版本 hash（寫入時算內容的 hash，回答「資料變了沒」，屬於 CAS）；分區 hash 不能發現資料被改過 {討論結論}{我的判斷}
- 分區之外仍保留 CAS：換版時新舊 pod 可能短暫都認為自己擁有同一個分區 {討論結論}
- 分區 key 要和要保護的資源同一種 key；不同 key 寫同一個共用位置（全部訂單的計數）仍會撞，要對共用位置做 CAS 或讓它只有一個寫入者 {討論結論}

## 細節
| | 悲觀鎖 | 樂觀鎖 | Partition by key |
| --- | --- | --- | --- |
| 衝突何時處理 | 開始前，等待 | 寫入時，重做 | 開始前，讓衝突不發生 |
| 後到者代價 | 等 | 白做一次 | 沒有，但同分區要排隊 |
| 設施 | 鎖 + lease | 版本憑證 + 條件寫入 | 分區規則，通常要分區訊息系統 |
| 同一 key 的順序 | 不保證先後 | 版本檢查擋舊的 | 天生依序 |

- 例：3 個 worker，訂單 1001 的 E1、E2 都算出 `hash(1001) % 3 = 2`，進同一個佇列依序處理；訂單 1002 可能進別的 worker 並行 {示意}
- 代價：head-of-line blocking（同分區前面卡住後面全等）、負載可能不均、改 N 要重新分區；以產品類別分區時某個 pod 當機，那類工作就沒人處理 {討論結論}
- 樂觀鎖不是「寫完再復原」：被拒時資料沒被改，只要丟掉結果、重讀、再做一次 {我的判斷}

## 在設計中怎麼用
- 同一個 key 事件多、順序重要、量大、已有 Kafka 類系統 → partition by key {討論結論}
- 單與單互相獨立、事件少、處理時間差很大、只有 Postgres → worker pool + CAS（[[worker-pool-claim]]）{討論結論}
- 衝突少、重做便宜 → 樂觀鎖；重做貴 → 悲觀鎖或 single writer queue（[[pessimistic-lock]]）{討論結論}

## 未解與衝突
- 未定：改 worker 數量時怎麼降低重新分區的成本；不同 key 寫同一個共用位置怎麼處理 {討論結論}

## 相關
- [[pessimistic-lock]]：另外兩種做法與選擇規則
- [[single-writer]]：分區是做到單一寫入者的方法
- [[worker-pool-claim]]：不分區時的搶單做法
- [[versioned-write]]：版本 hash 與條件寫入
- [[agent-orchestration-patterns-x-partition-by-key]]：跨領域：多 agent 依 key 拆工作
- [[time-ordered-id]]：單一 B Tree 要集中、跨機器要分散

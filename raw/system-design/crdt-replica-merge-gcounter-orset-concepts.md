---
source_project: system design & code style
source_file: claude/crdt-replica-merge-gcounter-orset-concepts.md
title: CRDT：各副本自己寫，之後合併
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: crdt-replica-merge-gcounter-orset-concepts
aliases: [CRDT, Conflict-free Replicated Data Type, 無衝突複製資料型別, G-Counter, OR-Set, Observed-Remove Set, Strong Eventual Consistency, 副本合併, 最終一致]
date: 2026-12-24
sources: ["CRDT 概念介紹對話, 2026-12-24"]
related: [[case-study-flash-sale-space-based-pattern]], [[partition-by-key-hash-routing-vs-locks-comparison]], [[lost-update-lock-vs-version-check-single-pod-pattern]]
---

# CRDT：各副本自己寫，之後合併

## 一句話版本
CRDT 讓副本不用先確認就能寫入。收到同一批更新後，各副本狀態相同。

## 為什麼需要它（why）
- 兩台 server 各有一份資料，都能寫入，有時連不到對方。
- 按讚數從 0 開始。A 收 3 個，B 收 2 個。正確總數是 5。
- 「後寫的蓋掉先寫的」會得到 3 或 2。有些讚不見了。
- lock 和 version check 需要一個地方決定誰先誰後。斷線時沒有這個地方。

## 它是什麼（what）
| 名詞 | 白話 |
|---|---|
| CRDT | 副本可以各自修改，合併規則事先定好，不需要人解衝突 |
| replica | 同一份資料的其中一份 |
| Commutative | 合併順序不影響結果 |
| Associative | 分批合併不影響結果 |
| Idempotent | 同一份資料合併多次，結果不變 |
| Strong Eventual Consistency | 收到同一批更新的副本，狀態一定相同 |
| G-Counter | 只能增加的計數器 |
| OR-Set | 可新增和刪除的集合。刪除只刪掉當下看得到的那幾次新增 |
| tag | 每次新增拿到的唯一編號 |
| Tombstone | 被刪掉的 tag 的紀錄 |

它像 Git 的 merge。不同點：Git 可能出現 conflict 要人解，CRDT 不會。

## 怎麼運作（how）

### G-Counter
- Step 1：各改各的格子。A 是 `{A:3, B:0}`，B 是 `{A:0, B:2}`。
- Step 2：交換資料，每一格取最大值，得到 `{A:3, B:2}`。
- Step 3：讀取時加總，得到 5。

只取最大值，無法表達減少或刪除。

### OR-Set
起點：A 和 B 都有 `牛奶#1`。
- Step 1：A 刪牛奶，記墓碑 `#1`。B 同時又加牛奶，產生 `牛奶#2`。
- Step 2：新增紀錄取聯集 `{#1, #2}`。墓碑取聯集 `{#1}`。
- Step 3：扣掉有墓碑的 tag，剩 `牛奶#2`。

同時新增和刪除時，新增會贏（add-wins）。B 沒有再加時，牛奶不會復活。

### 和 MapReduce 的關係
- merge 像 Reducer：順序和分組都不影響結果。
- merge 還要求 idempotent。加總型 Reducer 做不到：`3 + 2 + 2 = 7`。MapReduce 靠框架讓每筆資料只算一次。
- G-Counter 的「讀取時加總」最像 Reducer。沒有明顯的 Map 步驟。

## 什麼時候能用
判斷：可以晚一點才一致，而且期間不會拿舊數字做不可撤回的決定。

| 資料 | 能用嗎 |
|---|---|
| 瀏覽次數、按讚數 | 能（G-Counter） |
| 收藏清單、購物車 | 能（OR-Set） |
| 扣庫存、限購 1 件 | 不能 |

## 決定與規則
- `[建議]` 特賣題的扣庫存不用 CRDT。由 Redis 的 Lua script 單一判定。pod 的顯示庫存直接用 Redis 新值覆蓋。
- `[建議]` 只用兩個 pod 記憶體時，扣庫存仍要唯一決定者。例：依商品做 partition by key。pod 當機時資料要能復原。

## 容易搞錯 / 失敗診斷
- 刪掉的東西又回來 → 合併只取聯集，分不出「刪了」和「還沒收到」 → 用 OR-Set 的墓碑。
- 以為最後一致就不會超賣 → 兩個 pod 各看到剩 1 件，各賣 1 件 → 賣出前要問單一決定者。
- 以為最後一致代表很快一致 → 沒有時間保證，長時間斷線時舊數字會持續很久。更新要最後都送到才會一致。

## 待決與下一步
- `[待決]` 墓碑什麼時候可以清掉（Garbage Collection）。太早清，離線很久的副本會讓刪掉的資料復活。
- `[待決]` Bounded Counter：把庫存配額分給各 pod。要處理一邊賣完另一邊有剩，以及 pod 當機時收回配額。
- 下一步：Bounded Counter。

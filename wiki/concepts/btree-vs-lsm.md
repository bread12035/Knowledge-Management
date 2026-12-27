---
id: btree-vs-lsm
title: B Tree 與 LSM Tree（B-tree vs LSM-tree）
type: concept
summary: B Tree 原地更新、偏重讀（點查與範圍查詢快、延遲穩定，代價是隨機寫）；LSM Tree 全部順序寫、偏重寫（吞吐高，代價是讀要查多檔與背景 compaction）；沒有明確寫入瓶頸就先用 PostgreSQL
domains: [system-design]
sources: [raw/system-design/btree-vs-lsm-tree-db-selection.md#1, raw/system-design/btree-vs-lsm-tree-db-selection.md#2, raw/system-design/btree-vs-lsm-tree-db-selection.md#3, raw/system-design/btree-vs-lsm-tree-db-selection.md#4, raw/system-design/btree-vs-lsm-tree-db-selection.md#5, raw/system-design/btree-vs-lsm-tree-db-selection.md#6, raw/system-design/btree-vs-lsm-tree-db-selection.md#7, raw/system-design/db-study-lsm-memtable-wal-write-path-concepts.md#怎麼運作（how）, raw/system-design/db-study-lsm-memtable-wal-write-path-concepts.md#容易搞錯]
evidence: [討論結論, 示意]
related: [postgres-hub, cache-invalidation, gg-recycling-decisions, write-ahead-log, time-ordered-id, vector-index-ann]
status: active
created: 2026-12-13
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# B Tree 與 LSM Tree（B-tree vs LSM-tree）

> B Tree 原地更新、偏重讀（點查與範圍查詢快、延遲穩定，代價是隨機寫）；LSM Tree 全部順序寫、偏重寫（吞吐高，代價是讀要查多檔與背景 compaction）；沒有明確寫入瓶頸就先用 PostgreSQL

## 重點
- 硬碟順序寫快、隨機寫慢；disk index 要讓「用 key 找」與「存入新資料」都快，B Tree 與 LSM Tree 是取捨不同的兩種答案 {討論結論}
- B+ Tree：多層排序樹，每個節點是一個 page，點查約讀 2 到 3 個 page；資料在 leaf、leaf 相連所以範圍掃描快；原地修改，page 滿了就分裂 {討論結論}{示意}
- LSM：寫入先追加 WAL → 寫進記憶體排序的 memtable → 滿了整批寫成不可修改的 SSTable；讀取先查 memtable，再由新到舊查 SSTable {討論結論}
- 每個 SSTable 有記憶體中的 Bloom Filter（說「一定沒有」就跳過，可能誤判但不漏判）與 sparse index（每約 4 KB block 記第一個 key）{討論結論}
- 選 DB 先看工作負載（讀寫比例、查詢型態、transaction 與一致性需求、寫入量與規模），再看底層結構；傾向不是絕對，要用壓測驗證 {討論結論}

## 細節
- Compaction 把多個 SSTable 合併、每個 key 只留最新版並清掉刪除；刪除是寫 tombstone，只有合併已包含所有較舊檔時才能丟 {討論結論}
- Size-tiered（Cassandra 預設）：大小相近湊滿就合併，寫入成本低、讀較慢、合併要暫存空間；Leveled：每層 key 範圍不重疊，讀快、資料反覆重寫所以寫入成本高 {討論結論}
- 寫入路徑：每筆寫入先順序追加 WAL、再進 memtable；memtable 滿了整批順序寫成 SSTable、刪掉舊 WAL、換新 memtable。兩種硬碟寫入都是順序寫，所以寫入快；WAL 防的是記憶體資料在當機時消失，不是防硬碟寫入失敗（[[write-ahead-log]]）{討論結論}

| | B Tree | LSM Tree |
| --- | --- | --- |
| 寫入 | 原地修改、隨機寫 | 追加、順序寫、吞吐高 |
| 點查 | 2 到 3 次 page 讀取 | 查多檔，靠 Bloom Filter |
| 範圍查詢 | leaf 相連，很快 | 要跨多個 SSTable 合併 |
| 延遲 | 穩定 | compaction 可能抖動 |
| 調參 | 低 | 高（compaction、Bloom Filter） |

- 實例：一般業務、交易、join、強一致 → B Tree 系（PostgreSQL、MySQL InnoDB）；大量寫入、事件、log、時序、key 存取 → LSM 系（Cassandra、HBase、ScyllaDB、RocksDB）；嵌入式狀態儲存 → RocksDB（Flink、Kafka Streams 內部）；MongoDB WiredTiger 預設 B Tree {討論結論}

## 在設計中怎麼用
- 預設 PostgreSQL；遇到明確寫入瓶頸再評估 LSM 系統，先避開 LSM 的調參成本（[[postgres-hub]]）{討論結論}
- `CREATE INDEX` 預設建 B Tree：該欄查詢變快，但每次 INSERT / UPDATE 多更新一棵樹 {討論結論}
- 排障：LSM 系統寫入突然變慢或讀延遲抖動，常是背景 compaction；磁碟用量遠大於資料量，是舊版本還沒清掉 {討論結論}

## 相關
- [[postgres-hub]]：預設一個 Postgres
- [[cache-invalidation]]：Bloom filter 的另一個用途（擋穿透）
- [[gg-recycling-decisions]]：案例的 DB 選型
- [[write-ahead-log]]：LSM 寫入先進 WAL
- [[time-ordered-id]]：B Tree 主鍵用時間有序 ID
- [[vector-index-ann]]：B Tree 不能做向量近鄰查詢

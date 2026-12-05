---
source_project: system design & code style
source_file: claude/btree-vs-lsm-tree-db-selection.md
title: B Tree vs LSM Tree：底層結構與 DB 選擇
first_exported: 2026-12-06
updated: 2026-12-06
---
# B Tree vs LSM Tree：底層結構與 DB 選擇

## 一句話結論

- B Tree 偏重讀：讀快、範圍查詢快、原地更新。代價是寫入是隨機寫。
- LSM Tree 偏重寫：全部順序寫，寫入吞吐高。代價是讀要查多個檔案，背景有 compaction 成本。
- 選 DB 時，先看工作負載（讀寫比例、查詢型態、延遲要求），再看底層結構。沒有特殊理由時，先用 B Tree 系的 PostgreSQL。

---

## 1. 要解決的問題（Why）

資料存在硬碟（disk）。硬碟順序寫很快，隨機寫很慢。

Disk index 要同時做到兩件事：
- 讀：用 key 很快找到資料。
- 寫：很快存入新資料。

B Tree 和 LSM Tree 是兩種取捨不同的答案。

---

## 2. B Tree

**結構**：多層排序樹。每個節點（node）是一個 page。實務上多數 DB 用的是 B+ Tree：資料在 leaf，leaf 之間有連結，方便範圍掃描。

**讀**（找 key = 42）
- Step 1：讀 root page `[30 | 60]`，42 在中間，走中間子節點。
- Step 2：讀子節點 `[35 | 42 | 50]`，找到 42。
- 結果：約讀 2～3 個 page。

**寫**
- Step 1：找到 key 所在的 page。
- Step 2：原地修改（in-place update）。
- Step 3：page 滿了就分裂（split）。

**特性**：讀快、範圍查詢快、延遲穩定。寫入要跳到硬碟不同位置，是隨機寫。

---

## 3. LSM Tree（Log-Structured Merge-Tree）

**寫**：`put(42, "A")`
- Step 1：追加到 WAL（Write-Ahead Log）。順序寫，當機時救資料。
- Step 2：寫進 memtable。記憶體中排序的表。
- Step 3：memtable 滿了，整批寫成 SSTable（Sorted String Table，不可修改的排序檔）。
- Step 4：背景 compaction 合併多個 SSTable。

**讀**：memtable → 由新到舊查每個 SSTable，第一個找到的就是最新值。

**為什麼讀不會太慢**
- Bloom Filter：每個 SSTable 一個，放記憶體。回答「一定沒有」或「可能有」。「一定沒有」就跳過該檔案。可能誤判（false positive），但不會漏判。
- Sparse index：SSTable 內的 index block 只記每個 data block（約 4 KB）的第一個 key 與 offset。二分搜尋後只讀一個 block。SSTable 寫好後 index 不再修改。

**"Tree" 在哪裡**：LSM 沒有 B Tree 那種 parent → child 指標。名字來自三處：原論文的記憶體小樹 C0 與硬碟大樹 C1 合併；memtable 常用 skip list 或 red-black tree；硬碟檔案分層（L0、L1、L2…），每層約為上一層的 10 倍。

---

## 4. Compaction

**Why**：檔案越來越多，讀要查很多檔。舊版本與已刪除資料佔空間。

**What**：背景把多個 SSTable 合併成較少、較大的 SSTable，只留每個 key 的最新版本，並清掉已刪除資料。

**Tombstone（墓碑）**：SSTable 不能修改，所以刪除是寫入一筆「此 key 已刪除」的標記。

**例子**（由新到舊）
- SST3：`a=5`、`c=tombstone`
- SST2：`a=3`、`b=2`
- SST1：`a=1`、`c=9`、`d=4`
- 合併：同時往前讀，每次取最小 key；同 key 只留最新；`c` 的最新版是 tombstone，且這次合併已含所有舊檔，所以丟掉。
- 結果：`a=5`、`b=2`、`d=4`。

**兩種策略**

| | Size-tiered | Leveled |
|---|---|---|
| 做法 | 大小相近的檔案湊滿數量就合併 | L1 以下每層 key 範圍不重疊；某層滿了，與下一層重疊範圍的檔案合併 |
| 寫入成本 | 低 | 高（資料被反覆重寫） |
| 讀取 | 較慢（同 key 可能散在多檔） | 快（每層最多查 1 個檔） |
| 空間 | 合併時需額外暫存空間 | 較穩定 |
| 代表 | Cassandra 預設 | RocksDB、LevelDB 預設 |

一句話：Size-tiered 偏少寫，Leveled 偏快讀。

---

## 5. B Tree vs LSM Tree 對照

| 面向 | B Tree | LSM Tree |
|---|---|---|
| 寫入方式 | 原地修改，隨機寫 | 追加，順序寫 |
| 寫入吞吐 | 中 | 高 |
| 點查詢（point lookup） | 快，2～3 次 page 讀取 | 較慢，要查多個檔案（Bloom Filter 補救） |
| 範圍查詢（range query） | 很快，leaf 相連 | 可以，但要跨多個 SSTable 合併 |
| 更新頻繁 | 適合 | 每次更新都是新版本，靠 compaction 清舊版 |
| 延遲穩定性 | 穩定 | compaction 可能造成延遲抖動、寫入變慢 |
| 空間 | page 可能有空隙（碎片） | 暫時有舊版本；不可變檔案易壓縮 |
| 調參複雜度 | 低 | 高（compaction 策略、Bloom Filter 等） |

注意：這是傾向，不是絕對。PostgreSQL 也能承受高寫入；LSM 加上 cache 與 Bloom Filter 後讀也可以很快。實際要用壓測驗證。

---

## 6. DB 怎麼選

**Step 1：問五個問題**
1. 讀寫比例？讀多還是寫多？
2. 查詢型態？只用 key 查、範圍查詢、join、還是聚合？
3. 要不要交易（transaction）與強一致？
4. 寫入量與資料規模？單機能不能撐住？
5. 要穩定的低延遲，還是高吞吐？

**Step 2：對應**

| 情境 | 傾向 | 代表 DB |
|---|---|---|
| 一般業務、交易、要 join 與複雜查詢、強一致 | B Tree | PostgreSQL、MySQL (InnoDB) |
| 大量寫入、事件、log、時序、以 key 存取為主 | LSM Tree | Cassandra、HBase、ScyllaDB、RocksDB |
| 嵌入式 key-value 存儲、狀態儲存 | LSM Tree | RocksDB、LevelDB（Flink、Kafka Streams 內部使用） |
| 不確定、沒有特殊需求 | 先選 B Tree 系 | PostgreSQL |

另有 MongoDB（WiredTiger 預設為 B Tree）。選型時看實際版本與設定。

**Step 3：預設原則**

沒有明確的高寫入瓶頸時，先用 PostgreSQL。遇到寫入瓶頸，再評估 LSM 系統。這樣可以先避開 LSM 的調參成本。

---

## 7. 日常會碰到的地方

- **建 index**：PostgreSQL 的 `CREATE INDEX` 預設是 B Tree。例：`CREATE INDEX ON orders(user_id);`。讀：用 user_id 查詢變快。寫：每次 INSERT 或 UPDATE 多更新一棵樹，寫入變慢。
- **LSM 系統的現象**：寫入突然變慢或讀取延遲抖動，常是 compaction 在背景執行。磁碟用量遠大於資料量，是舊版本還沒被清掉。
- **調參**：懂原理才知道該調 compaction 策略還是 Bloom Filter。

---

## 8. 待學（下一步）

- Write amplification、read amplification、space amplification（三種放大）：衡量 compaction 取捨的標準語言。

---
raw: raw/system-design/btree-vs-lsm-tree-db-selection.md
raw_sha256: 6bcb891358d3980debe3015e4ec2c42e4709fd968186305b255883eba3f417ca
source: system-design
title: B Tree vs LSM Tree：底層結構與 DB 選擇
generated: 2026-12-13
---
# B Tree vs LSM Tree：底層結構與 DB 選擇（note）

## 一句話
B Tree 原地更新、偏重讀（點查與範圍查詢快、延遲穩定，代價是隨機寫）；LSM Tree 全部順序寫、偏重寫（吞吐高，代價是讀要查多檔與背景 compaction）；選 DB 先看工作負載，沒有明確寫入瓶頸就先用 B Tree 系的 PostgreSQL。

## 主張
證據標記對照：原文是 system design project 的學習筆記，沒有證據標記，一律標 {討論結論}；「預設先用 PostgreSQL」是原文的預設原則，原文未寫明是使用者決定，故不標 {使用者決定}。key = 42、`[30 | 60]`、SST1–SST3 合併例子是教學示意。

### 一句話結論
- B Tree 偏重讀：讀快、範圍查詢快、原地更新，代價是寫入為隨機寫 {討論結論} (一句話結論)
- LSM Tree 偏重寫：全部順序寫、寫入吞吐高，代價是讀要查多個檔案且背景有 compaction 成本 {討論結論} (一句話結論)
- 選 DB 時先看工作負載（讀寫比例、查詢型態、延遲要求），再看底層結構 {討論結論} (一句話結論)

### §1 要解決的問題
- 硬碟順序寫快、隨機寫慢；disk index 要同時讓「用 key 找資料」與「存入新資料」都快，B Tree 與 LSM Tree 是取捨不同的兩種答案 {討論結論} (§1)

### §2 B Tree
- B Tree 是多層排序樹，每個節點是一個 page；多數 DB 實際用 B+ Tree，資料在 leaf、leaf 之間相連以支援範圍掃描 {討論結論} (§2)
- 點查詢約讀 2～3 個 page 即可找到 key {示意} (§2)
- 寫入是找到 key 所在 page、原地修改（in-place update），page 滿了就分裂（split） {討論結論} (§2)
- B Tree 讀快、範圍查詢快、延遲穩定；寫入要跳到硬碟不同位置，是隨機寫 {討論結論} (§2)

### §3 LSM Tree
- LSM 寫入四步：先追加到 WAL（順序寫，當機時救資料）→ 寫進記憶體中排序的 memtable → memtable 滿了整批寫成不可修改的 SSTable → 背景 compaction 合併多個 SSTable {討論結論} (§3)
- LSM 讀取順序是 memtable，再由新到舊查每個 SSTable，第一個找到的就是最新值 {討論結論} (§3)
- 每個 SSTable 有一個放在記憶體的 Bloom Filter，回答「一定沒有」就跳過該檔；可能誤判（false positive）但不會漏判 {討論結論} (§3)
- SSTable 內的 sparse index 只記每個 data block（約 4 KB）的第一個 key 與 offset，二分搜尋後只讀一個 block；SSTable 寫好後 index 不再修改 {討論結論} (§3)
- LSM 沒有 parent → child 指標；名稱中的 "Tree" 來自原論文 C0/C1 兩棵樹合併、memtable 常用 skip list 或 red-black tree、以及硬碟檔案分層（L0、L1、L2…，每層約為上一層 10 倍） {討論結論} (§3)

### §4 Compaction
- Compaction 的理由：檔案變多會讓讀要查很多檔，舊版本與已刪除資料也佔空間 {討論結論} (§4)
- Compaction 在背景把多個 SSTable 合併成較少、較大的檔，每個 key 只留最新版本並清掉已刪除資料 {討論結論} (§4)
- SSTable 不能修改，所以刪除是寫入一筆 tombstone（「此 key 已刪除」標記） {討論結論} (§4)
- Tombstone 只有在合併已包含所有較舊檔案時才能丟掉；例：SST3 `a=5, c=tombstone`、SST2 `a=3, b=2`、SST1 `a=1, c=9, d=4` 合併結果為 `a=5, b=2, d=4` {示意} (§4)
- Size-tiered：大小相近的檔案湊滿數量就合併；寫入成本低、讀較慢（同 key 散在多檔）、合併時需額外暫存空間；Cassandra 預設 {討論結論} (§4)
- Leveled：L1 以下每層 key 範圍不重疊，某層滿了就與下一層重疊範圍的檔案合併；資料被反覆重寫所以寫入成本高、讀快（每層最多查 1 檔）、空間較穩定；RocksDB、LevelDB 預設 {討論結論} (§4)
- Size-tiered 偏少寫，Leveled 偏快讀 {討論結論} (§4)

### §5 對照
- 寫入：B Tree 原地修改、隨機寫、吞吐中；LSM 追加、順序寫、吞吐高 {討論結論} (§5)
- 點查詢：B Tree 2～3 次 page 讀取；LSM 要查多個檔案，靠 Bloom Filter 補救 {討論結論} (§5)
- 範圍查詢：B Tree 因 leaf 相連很快；LSM 可以做但要跨多個 SSTable 合併 {討論結論} (§5)
- 頻繁更新：B Tree 適合；LSM 每次更新都是新版本，靠 compaction 清舊版 {討論結論} (§5)
- 延遲：B Tree 穩定；LSM 的 compaction 可能造成延遲抖動、寫入變慢 {討論結論} (§5)
- 空間：B Tree 的 page 可能有空隙（碎片）；LSM 暫時保有舊版本，但不可變檔案易壓縮 {討論結論} (§5)
- 調參複雜度：B Tree 低；LSM 高（compaction 策略、Bloom Filter 等） {討論結論} (§5)
- 上述是傾向不是絕對：PostgreSQL 也能承受高寫入，LSM 加 cache 與 Bloom Filter 讀也能很快，實際要用壓測驗證 {討論結論} (§5)

### §6 DB 怎麼選
- 選型先問五個問題：讀寫比例、查詢型態（key 查、範圍、join、聚合）、是否需要 transaction 與強一致、寫入量與資料規模（單機撐不撐得住）、要穩定低延遲還是高吞吐 {討論結論} (§6 Step 1)
- 一般業務、交易、要 join 與複雜查詢、強一致 → B Tree 系（PostgreSQL、MySQL InnoDB） {討論結論} (§6 Step 2)
- 大量寫入、事件、log、時序、以 key 存取為主 → LSM 系（Cassandra、HBase、ScyllaDB、RocksDB） {討論結論} (§6 Step 2)
- 嵌入式 key-value 存儲與狀態儲存 → RocksDB、LevelDB；Flink、Kafka Streams 內部使用 {討論結論} (§6 Step 2)
- MongoDB 的 WiredTiger 預設為 B Tree；選型時要看實際版本與設定 {討論結論} (§6 Step 2)
- 預設原則：沒有明確高寫入瓶頸時先用 PostgreSQL，遇到寫入瓶頸再評估 LSM 系統，先避開 LSM 的調參成本 {討論結論} (§6 Step 3)

### §7 日常會碰到的地方
- PostgreSQL `CREATE INDEX` 預設建 B Tree（例：`CREATE INDEX ON orders(user_id);`）：該欄查詢變快，但每次 INSERT 或 UPDATE 多更新一棵樹，寫入變慢 {討論結論} (§7)
- LSM 系統寫入突然變慢或讀取延遲抖動，常是背景 compaction 在執行 {討論結論} (§7)
- LSM 系統磁碟用量遠大於資料量，是舊版本還沒被 compaction 清掉 {討論結論} (§7)
- 懂原理才能判斷該調 compaction 策略還是 Bloom Filter {討論結論} (§7)

### §8 待學
- 未學：write / read / space amplification 三種放大，是衡量 compaction 取捨的標準語言 {討論結論} (§8)

## 變更
- （首次產生）

## 候選連結
- wiki：postgres-hub（預設先用 PostgreSQL、規模小時不另養服務）、cache-invalidation（Bloom filter 擋「一定沒有」的查詢，同一機制）、event-log-current-state（只追加寫入、tombstone、由明細合併出最新值）、medallion-architecture（不可變、分層、背景整理）、transactional-outbox（WAL 先寫再做的同類思路）、knowledge-retrieval-design（sparse index 先找 block 再讀，與先看小層再往下鑽相似）
- system-design 概念：write-ahead log、append-only 不可變檔案、索引寫入代價（read vs write amplification）
- ai-new-tech 概念：agent memory 的 transcript（只追加）→ notes/wiki（背景整理）對應 memtable/SSTable → compaction；dreaming（離線背景合併、去重、清舊版）對應 compaction；llm-wiki 膨脹（guide 4 的 1.77 倍）對應 space amplification；injected-context 的「小、常駐記憶體、指向下層」對應 Bloom Filter 與 sparse index

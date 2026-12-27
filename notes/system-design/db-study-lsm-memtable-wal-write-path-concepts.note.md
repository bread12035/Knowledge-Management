---
raw: raw/system-design/db-study-lsm-memtable-wal-write-path-concepts.md
raw_sha256: fd234d07089c4876699958036b2749529dd0632c266c2de618eff99c1f1ce377
source: system-design
title: db study - LSM 的寫入流程：Memtable + WAL + SSTable
generated: 2026-12-27
---
# db study - LSM 的寫入流程：Memtable + WAL + SSTable（note）

## 一句話
LSM 先把寫入放進記憶體中依 key 排序的 memtable，同時在硬碟上只追加的 WAL 留一份；memtable 滿了再整批順序寫成不可修改的 SSTable、刪掉舊 WAL，兩種硬碟寫入都是順序寫，所以寫入快，WAL 防的是記憶體資料在當機時消失。

## 主張
證據標記對照：原文是學習對話整理，正文沒有逐條證據標記，一律標 {討論結論}；原文自己的 `[未查證]` 標記（「本文內容來自既有知識，沒有上網查」）適用全文，故全文不升級為外部來源，維持 {討論結論}；memtable 最多 2 個 key 的 Step 1–3 例子與「白板」類比是教學示意，標 {示意}。原文明寫「這次討論沒有使用者做出的設計決定」，故不標 {使用者決定}。

### 為什麼需要它（why）
- 硬碟隨機寫慢、順序寫快，所以 LSM 不直接改硬碟上的資料，而是先在記憶體累積一批，再一次順序寫到硬碟 {討論結論} (why)
- 這樣做的風險是記憶體在當機時清空，還沒寫到硬碟的資料會消失；WAL 就是為了解這個風險 {討論結論} (why)

### 它是什麼（what）
- Memtable 是記憶體中依 key 排好序的表，新寫入先放這裡 {討論結論} (what)
- Memtable 類比為一塊白板，原文寫的不同點是「白板斷電後內容會消失」（字面如此，用意是強調 memtable 斷電即清空） {示意} (what)
- WAL（Write-Ahead Log，預寫日誌）是硬碟上只追加的檔案，每筆寫入先記在這裡，用途是當機後重建 memtable {討論結論} (what)
- SSTable（Sorted String Table）是硬碟上排好序、不可修改的檔案；memtable 滿了就整批寫成一個 SSTable {討論結論} (what)
- LSM Tree（Log-Structured Merge-Tree）是把 memtable、WAL、SSTable 組合起來的整體設計 {討論結論} (what)

### 怎麼運作（how）
- 例子（memtable 上限 2 個 key）：`put(b, 2)` → WAL `b=2`、memtable `{b=2}`；`put(a, 1)` → WAL `b=2`、`a=1`、memtable `{a=1, b=2}`（依 key 排序）；memtable 滿了 → 整批寫成 SSTable-1、刪除舊 WAL、換一個新的空 memtable {示意} (how)
- memtable 寫成 SSTable 之前當機：記憶體清空但 WAL 還在，重啟後照 WAL 重播，memtable 還原 {討論結論} (how)
- memtable 寫成 SSTable 之後當機：資料已在 SSTable，不需要舊 WAL {討論結論} (how)
- WAL 寫入發生在每筆寫入、量小、順序追加；SSTable 寫入發生在 memtable 滿時、量大、整批順序寫 {討論結論} (how 兩種硬碟寫入)
- 兩種硬碟寫入都是順序寫，這是 LSM 寫入快的原因 {討論結論} (how)

### 容易搞錯
- WAL 不是防止硬碟寫入失敗；WAL 防的是記憶體裡的資料在當機時消失 {討論結論} (容易搞錯)
- 「一次寫入硬碟」在 LSM 裡對應 memtable 整批寫成 SSTable；「checkpoint 清掉已寫入的部分」對應寫成 SSTable 後刪除舊 WAL {討論結論} (容易搞錯 對應關係)
- 本文內容來自既有知識、未上網查證 {討論結論} (容易搞錯 `[未查證]`)

### 待決與下一步
- 下一步要學讀取流程（read path）：資料分散在 memtable 與多個 SSTable 時，怎麼找到最新的值 {討論結論} (待決與下一步)
- compaction、Bloom Filter、Checkpoint 的完整機制這次沒有討論；compaction 與 Bloom Filter 見 btree-vs-lsm-tree-db-selection {討論結論} (待決與下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：btree-vs-lsm（LSM 偏重寫、全部順序寫，本篇是其寫入路徑細節）、write-ahead-log（WAL 先寫再改、當機重播；本篇是 WAL 在 LSM 中的用法，WAL 重建 memtable 而非 data page）、event-log-current-state（只追加日誌可重播出現在狀態）、medallion-architecture（下游可從上游重建）、cache-invalidation（Bloom filter 在 read path 的另一種用法）、postgres-hub（沒有明確寫入瓶頸先用 PostgreSQL）
- system-design raw：btree-vs-lsm-tree-db-selection、wal-write-ahead-log-vs-ssot-comparison
- ai-new-tech 概念：agent memory 的 transcript 層（原樣只追加、可重建上層，對應 WAL 重播出 memtable）、dreaming（背景整批整理，類似 memtable flush 與 compaction 把小寫入整理成不可變的大檔）、agent-memory-x-medallion-architecture（下層原樣保留、上層可重算）

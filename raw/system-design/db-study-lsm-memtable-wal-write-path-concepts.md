---
source_project: system design & code style
source_file: claude/db study - lsm-memtable-wal-write-path-concepts.md
title: db study - LSM 的寫入流程：Memtable + WAL + SSTable
first_exported: 2026-12-20
updated: 2026-12-20
---
---
name: db study - lsm-memtable-wal-write-path-concepts
aliases: [lsm-memtable-wal-write-path-concepts, memtable, WAL, LSM write path, LSM 寫入流程, Log-Structured Merge-Tree, SSTable flush, memtable flush]
date: 2026-12-16
updated: [2026-12-16 檔名與標題加上 "db study - " 前綴]
sources: [memtable、WAL 與 LSM 設計概念 學習對話, 2026-12-16]
related: [[btree-vs-lsm-tree-db-selection]] [[wal-write-ahead-log-vs-ssot-comparison]]
---

# db study - LSM 的寫入流程：Memtable + WAL + SSTable

## 一句話版本

LSM 先把寫入放進記憶體的 memtable，並在 WAL 留一份備份。Memtable 滿了，再整批順序寫成硬碟上的 SSTable。

## 為什麼需要它（why）

- 硬碟的隨機寫很慢，順序寫很快。
- 所以 LSM 不直接改硬碟上的資料。它先在記憶體累積一批，再一次順序寫到硬碟。
- 風險：記憶體在當機時會清空。還沒寫到硬碟的資料會消失。
- WAL 就是解這個風險的。

## 它是什麼（what）

- **Memtable**：記憶體中、依 key 排好序的表。新寫入先放這裡。它像一塊白板。不同點：白板斷電後內容會消失。
- **WAL（Write-Ahead Log，預寫日誌）**：硬碟上只追加的檔案。每筆寫入先記在這裡。用途是當機後重建 memtable。
- **SSTable（Sorted String Table）**：硬碟上排好序、不可修改的檔案。Memtable 滿了就整批寫成一個 SSTable。
- **LSM Tree（Log-Structured Merge-Tree）**：把 memtable、WAL、SSTable 組合起來的整體設計。

## 怎麼運作（how）

例子：memtable 最多放 2 個 key。

| Step | 動作 | WAL（硬碟） | Memtable（記憶體） |
|---|---|---|---|
| 1 | `put(b, 2)` | `b=2` | `{b=2}` |
| 2 | `put(a, 1)` | `b=2`、`a=1` | `{a=1, b=2}`（依 key 排序） |
| 3 | Memtable 滿了，整批寫成 SSTable-1 | 舊 WAL 刪除 | 新的空 memtable |

當機時：

- Step 2 之後、Step 3 之前當機：記憶體清空，WAL 還在。重啟後照 WAL 重播，memtable 變回 `{a=1, b=2}`。
- Step 3 之後當機：資料已在 SSTable-1，不需要舊 WAL。

兩種硬碟寫入：

| | WAL | SSTable |
|---|---|---|
| 時機 | 每筆寫入 | Memtable 滿時 |
| 量 | 小 | 大 |
| 方式 | 順序追加 | 整批順序寫 |

兩種都是順序寫，所以寫入快。

## 決定與規則

這次討論沒有使用者做出的設計決定。

## 容易搞錯

- **誤解**：WAL 是防止硬碟寫入失敗。
  **更正**：WAL 防的是記憶體裡的資料在當機時消失。
- **對應關係**：使用者說的「一次寫入硬碟」，在 LSM 裡是 Step 3（memtable 整批寫成 SSTable）。使用者說的「checkpoint 清掉已寫入的部分」，對應 Step 3 刪除舊 WAL。
- `[未查證]` 本文內容來自既有知識，沒有上網查。

## 待決與下一步

- 下一步：讀取流程（read path）。資料分散在 memtable 和多個 SSTable 時，怎麼找到最新的值。
- 其他細節（compaction、Bloom Filter、Checkpoint 的完整機制）這次沒有討論。前兩者見 [[btree-vs-lsm-tree-db-selection]]。

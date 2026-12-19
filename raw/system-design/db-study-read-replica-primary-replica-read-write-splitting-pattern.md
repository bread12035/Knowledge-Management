---
source_project: system design & code style
source_file: claude/db study - read-replica-primary-replica-read-write-splitting-pattern.md
title: db study - Read Replica：主從複寫與讀寫分流
first_exported: 2026-12-20
updated: 2026-12-20
---
---
name: db study - read-replica-primary-replica-read-write-splitting-pattern
aliases: [read-replica-primary-replica-read-write-splitting-pattern, Read Replica, 讀取副本, Primary-Replica, 主從複寫, Leader-Follower, 讀寫分流, Read/Write Splitting, DB 副本]
date: 2026-12-16
updated: [2026-12-16 檔名與標題加上 "db study - " 前綴]
sources: [讀寫分流與 Read Replica 學習對話, 2026-12-16]
related: [[wal-write-ahead-log-vs-ssot-comparison]] [[system-design-component-cheatsheet]] [[db study - lsm-memtable-wal-write-path-concepts]]
---

# db study - Read Replica：主從複寫與讀寫分流

## 一句話版本

寫入只給一台 DB（primary）。讀取分給多台複本（replica）。這樣讀的壓力被分散，寫入仍然只有一個負責者。

## 為什麼需要它（why）

- 一個 DB 同時處理讀和寫。讀的請求變多時，CPU 和硬碟被查詢佔滿。寫入也跟著變慢。
- 多數系統是讀多寫少。
- 讀不會改資料，所以讀可以由別台機器處理。
- 寫要集中在一個地方。多台機器同時改，會改出不同的資料。

## 它是什麼（what）

- **Primary-Replica replication（主從複寫）**：primary 負責所有寫入。replica 持續從 primary 複製資料。
- **Read Replica（讀取副本）**：只負責讀取的 replica。
- **Read/Write Splitting（讀寫分流）**：程式把寫入送到 primary，把讀取送到 replica。

類比：總館和分館。新書只能進總館。分館有總館的複本，讀者在分館借書。不同點：分館的複本有時還沒更新到最新。

## 怎麼運作（how）

例子：訂單系統，1 個 primary、2 個 replica。

| Step | 動作 | 在哪裡 |
|---|---|---|
| 1 | 程式送 `INSERT order #1001` | 送到 primary |
| 2 | Primary 寫進自己的資料，並把這筆改動記在 WAL | Primary |
| 3 | Primary 把 WAL 傳給 replica 1 和 2，它們重播 WAL | Replica |
| 4 | 程式送 `SELECT order #1001` | 送到 replica（兩台輪流） |

WAL 在這裡的角色：replica 靠重播 primary 的 WAL 保持同步。WAL 本身見 [[wal-write-ahead-log-vs-ssot-comparison]]。

誰負責分流：

- 程式自己選。例如建兩個 DB 連線，一個寫、一個讀。專案的 cheatsheet 列的 Python 做法是 SQLAlchemy 用讀寫兩個 engine（見 [[system-design-component-cheatsheet]]）。
- 或由 proxy 判斷。`SELECT` 轉給 replica，其他轉給 primary。`[未查證]`

## 決定與規則

這次討論沒有使用者做出的設計決定。

## 容易搞錯

- 「加 replica 可以讓寫入變快」
  - 原因：寫入仍然只在 primary。
  - 修法：瓶頸是寫入時，replica 沒有用。要用別的方法。
- 「Replica 的資料和 primary 一樣新」
  - 原因：資料是複製過去的，會有一段延遲。
  - 修法：見下一步。
- `[未查證]` 本文內容來自既有知識，沒有上網查。

## 待決與下一步

- 下一步：Replication lag（複寫延遲）。剛寫完立刻去讀，卻讀不到剛寫的資料，該怎麼辦。
- `[待決]` Replica 掛掉怎麼辦、primary 掛掉怎麼切換（failover），這次沒有討論。

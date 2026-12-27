---
id: read-replica
title: 讀寫分流與 read replica（Read replica）
type: pattern
summary: 寫入只交給一台 primary，讀取分給多台 replica；replica 靠重播 primary 的 WAL 同步，所以有複寫延遲，而且加 replica 不會讓寫入變快
domains: [system-design]
sources: [raw/system-design/db-study-read-replica-primary-replica-read-write-splitting-pattern.md#為什麼需要它（why）, raw/system-design/db-study-read-replica-primary-replica-read-write-splitting-pattern.md#它是什麼（what）, raw/system-design/db-study-read-replica-primary-replica-read-write-splitting-pattern.md#怎麼運作（how）, raw/system-design/db-study-read-replica-primary-replica-read-write-splitting-pattern.md#容易搞錯, raw/system-design/db-study-read-replica-primary-replica-read-write-splitting-pattern.md#待決與下一步]
evidence: [討論結論, 我的判斷, 示意]
related: [write-ahead-log, single-writer, postgres-hub, cache-invalidation]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 讀寫分流與 read replica（Read replica）

> 寫入只交給一台 primary，讀取分給多台 replica；replica 靠重播 primary 的 WAL 同步，所以有複寫延遲，而且加 replica 不會讓寫入變快

## 重點
- 多數系統讀多寫少；讀的請求佔滿 CPU 與硬碟時寫入也會變慢，而讀不改資料，可以交給別台 {討論結論}
- 寫必須集中在一個地方；多台同時改會改出不同的資料，所以 primary 是唯一寫入者（[[single-writer]]）{討論結論}
- Replica 靠重播 primary 傳來的 WAL 保持同步（[[write-ahead-log]]）{討論結論}
- 陷阱一：加 replica 不會讓寫入變快，寫入瓶頸要用別的方法 {討論結論}
- 陷阱二：replica 不和 primary 一樣新，剛寫完立刻讀可能讀不到（replication lag）{討論結論}

## 細節
- 流程：`INSERT` 到 primary → primary 寫入並記 WAL → 傳給 replica 重播 → `SELECT` 輪流送到各 replica {示意}
- 分流方式：程式自己選（兩個連線；Python 用 SQLAlchemy 的讀寫兩個 engine），或由 proxy 依 `SELECT` 轉送（未查證）{討論結論}{我的判斷}
- 類比：新書只進總館，讀者在分館借複本；分館的複本有時還沒更新 {討論結論}

## 在設計中怎麼用
- 什麼情況用：讀的負載是瓶頸、且讀可以接受短暫舊資料（報表、列表頁）。
- 怎麼用：「寫完要立刻看到」的讀取（例如寫後的確認頁、CAS 前的讀）仍送 primary；其他讀送 replica。
- 代價：要處理 replication lag 與 failover；規模小時先用一個 Postgres（[[postgres-hub]]）。

## 未解與衝突
- 還沒討論：replication lag 的處理方式、replica 或 primary 掛掉時怎麼切換（failover）{討論結論}

## 相關
- [[write-ahead-log]]：replica 重播的就是 WAL
- [[single-writer]]：primary 是唯一寫入者
- [[postgres-hub]]：小規模先不分流
- [[cache-invalidation]]：同樣是衍生複本會落後於 source

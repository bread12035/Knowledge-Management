---
raw: raw/system-design/db-study-read-replica-primary-replica-read-write-splitting-pattern.md
raw_sha256: 503430e1677836ac9e256408c23b12c257a78e77c6c25d60d7ca037dcd847253
source: system-design
title: db study - Read Replica：主從複寫與讀寫分流
generated: 2026-12-27
---
# db study - Read Replica：主從複寫與讀寫分流（note）

## 一句話
寫入只交給一台 primary，讀取分給多台 replica；讀的壓力被分散，寫入仍只有一個負責者，代價是 replica 的資料會有複寫延遲，而且加 replica 不會讓寫入變快。

## 主張
證據標記對照：原文是 2026-12-16 讀寫分流與 Read Replica 學習對話的筆記。沒有標記的內容標 {討論結論}；`[未查證]` 標 {我的判斷}；`[待決]` 寫成「未定」並標 {討論結論}；訂單系統 1 primary + 2 replica、order #1001 是教學示意，標 {示意}。原文另註明全文內容來自既有知識、沒有上網查，故沒有任何一條升級為外部來源。原文寫明「這次討論沒有使用者做出的設計決定」，故不標 {使用者決定}。

### 為什麼需要它（why）
- 一個 DB 同時處理讀和寫時，讀的請求變多會讓 CPU 和硬碟被查詢佔滿，寫入也跟著變慢 {討論結論} (why)
- 多數系統是讀多寫少 {討論結論} (why)
- 讀不會改資料，所以可以交給別台機器處理 {討論結論} (why)
- 寫必須集中在一個地方；多台機器同時改，會改出不同的資料 {討論結論} (why)

### 它是什麼（what）
- Primary-Replica replication（主從複寫，又稱 Leader-Follower）：primary 負責所有寫入，replica 持續從 primary 複製資料 {討論結論} (what)
- Read Replica（讀取副本）是只負責讀取的 replica {討論結論} (what)
- Read/Write Splitting（讀寫分流）是程式把寫入送到 primary、把讀取送到 replica {討論結論} (what)
- 類比「總館與分館」：新書只能進總館，讀者在分館借複本；差別是分館的複本有時還沒更新到最新 {討論結論} (what)

### 怎麼運作（how）
- 流程：程式送 `INSERT` 到 primary → primary 寫入自己的資料並把改動記在 WAL → primary 把 WAL 傳給 replica，replica 重播 WAL → 程式送 `SELECT` 到 replica（多台輪流） {示意} (how)
- Replica 靠重播 primary 的 WAL 保持同步；WAL 本身的說明在 wal-write-ahead-log-vs-ssot-comparison {討論結論} (how)
- 分流方式一：程式自己選，例如建兩個 DB 連線（一個寫、一個讀）；專案 cheatsheet 列的 Python 做法是 SQLAlchemy 用讀寫兩個 engine {討論結論} (how)
- 分流方式二：由 proxy 判斷，`SELECT` 轉給 replica、其他轉給 primary；原文標未查證 {我的判斷} (how)

### 容易搞錯
- 陷阱：「加 replica 可以讓寫入變快」不成立，寫入仍然只在 primary；瓶頸是寫入時 replica 沒有用，要改用別的方法 {討論結論} (容易搞錯)
- 陷阱：「Replica 的資料和 primary 一樣新」不成立，資料是複製過去的，會有一段延遲 {討論結論} (容易搞錯)

### 待決與下一步
- 下一步：Replication lag（複寫延遲），即剛寫完立刻去讀卻讀不到剛寫的資料時該怎麼辦 {討論結論} (待決與下一步)
- 未定：replica 掛掉怎麼辦、primary 掛掉怎麼切換（failover），這次沒有討論 {討論結論} (待決與下一步)

## 變更
- （首次產生）

## 候選連結
- write-ahead-log：replica 靠重播 primary 的 WAL 同步（原文直接引用 wal-write-ahead-log-vs-ssot-comparison）
- single-writer：寫入集中在 primary，是單一寫入者原則在 DB 層的例子
- single-source-of-truth：primary 是唯一可寫來源，replica 是單向產生的複本
- cache-invalidation：replica 與 cache 都是放在讀取端附近、會落後於 source 的衍生複本
- injected-context-x-cache-invalidation：同一個「衍生複本會過期」的原理
- btree-vs-lsm：原文 related 列了 LSM memtable / WAL 寫入路徑
- postgres-hub：規模小時是否需要 replica 的取捨
- build-vs-buy：proxy 分流 vs 程式自己選 engine
- system-design-component-cheatsheet（原文引用的 raw，尚無對應 wiki slug）：SQLAlchemy 讀寫兩個 engine
- ai-new-tech 概念：injected-context（常駐層是從下層衍生、可能過期的讀取複本）、single-writer 在 agent memory 的用法（consumer 唯一寫入 wiki，多個讀者讀取）、dreaming（背景同步／校正衍生層，類似 replica 追上 primary）

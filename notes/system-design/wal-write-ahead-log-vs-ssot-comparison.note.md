---
raw: raw/system-design/wal-write-ahead-log-vs-ssot-comparison.md
raw_sha256: 3a6433993c299a6dc422a191f6b73c6d5b0460e6a0e69b45f626677a3f500521
source: system-design
title: WAL(Write-Ahead Log)概念、使用場景,以及與 SSOT 的比較
generated: 2026-12-20
---
# WAL(Write-Ahead Log)概念、使用場景,以及與 SSOT 的比較（note）

## 一句話
WAL 是只追加的日誌，規則是「先寫 WAL 才改 data page」，讓 commit 只需一次順序寫入、當機後可重播；它回答「當機後怎麼不掉資料」，SSOT 回答「兩份資料不一致時聽誰的」，兩者層次不同、可並存，共同點是方向單一、下游可重建。

## 主張
證據標記對照：原文是學習 DB 設計慣例時的討論筆記，沒有證據標記，一律標 {討論結論}；帳戶 A 餘額 100 → 80 是教學示意。原文未寫明任何使用者決定，故不標 {使用者決定}。

### 前言 背景
- SSOT 的完整設計（Postgres 編輯 + GCS 發布、Release / Pointer 流程）在另一篇 single-source-of-truth-postgres-gcs-release-pattern，本篇只摘要 SSOT、專注 WAL 與比較 {討論結論} (前言)
- WAL 在 LSM Tree 中的位置見 btree-vs-lsm-tree-db-selection；備份與 PITR 工具見 system-design-component-cheatsheet {討論結論} (前言)

### Part 1 WAL：Why
- 資料庫要同時做到寫入快，以及已回覆「成功」的資料在當機後不消失 {討論結論} (Part 1 Why)
- 改硬碟上的 data page 是隨機寫、很慢，所以 DB 先在記憶體改、晚點再寫回；記憶體改了硬碟還沒寫時當機，改動就會消失 {討論結論} (Part 1 Why)

### Part 1 WAL：What
- WAL（Write-Ahead Log，預寫日誌）是只往後追加的檔案，唯一規則是先把「要改什麼」寫進 WAL，才能改 data page {討論結論} (Part 1 What)
- 類比「先寫草稿紙再抄進正式帳本」；差別是 WAL 為順序寫入、很快，當機後可照它把帳補完 {討論結論} (Part 1 What)

### Part 1 WAL：How
- 流程 Step 1–5：記錄追加到 WAL buffer（記憶體）→ 在記憶體改 data page → `COMMIT` 時把 WAL `fsync` 到硬碟 → 回覆客戶成功 → 背景程序之後才把 data page 寫回資料檔 {討論結論} (Part 1 How)
- Step 3（WAL `fsync`）之後當機：硬碟上 data page 仍是舊值，重啟後讀 WAL 重播，得到新值 {討論結論} (Part 1 How)
- Step 3 之前當機：WAL 沒有這筆記錄，交易視為沒發生 {討論結論} (Part 1 How)
- commit 只需要一次順序寫入，data page 可以慢慢寫 {討論結論} (Part 1 How)

### Part 2 使用場景
- Crash recovery：重播 WAL，補回還沒寫進資料檔的改動 {討論結論} (Part 2)
- Replication：Standby 接收 primary 的 WAL 並重播，使兩邊資料一致 {討論結論} (Part 2)
- PITR（Point-in-Time Recovery）：一份備份加連續的 WAL 可還原到任一時間點；pgBackRest、WAL-G 做這件事 {討論結論} (Part 2)
- CDC（Change Data Capture）：從 WAL 讀出資料變更送給其他系統；Debezium 用這個方式 {討論結論} (Part 2)
- LSM Tree 資料庫：寫入先進 WAL 再進 memtable，當機時靠 WAL 救回 memtable 裡的資料 {討論結論} (Part 2)

### Part 3 SSOT 摘要
- SSOT：同一份資料只有一個地方可以改，其他地方都是從這裡產生的複本，不一致時以 SSOT 為準 {討論結論} (Part 3)
- prompt 發布設計中 Postgres 是 SSOT，人只能經 FastAPI 在這裡編輯；GCS 是由 `config_gen` 單向產生的 Release，人不能直接改；Service 只讀 GCS、不連 Postgres {討論結論} (Part 3)

### Part 4 WAL 與 SSOT 比較
- WAL 回答「當機後怎麼不掉資料」，SSOT 回答「兩份資料不一致時聽誰的」；兩者不是對手，可同時存在 {討論結論} (Part 4 核心差異)
- 層次：WAL 是儲存引擎內部機制，SSOT 是跨系統的設計規則 {討論結論} (Part 4 差異表)
- 寫入者：WAL 由 DB 引擎自動寫；SSOT 由人經 FastAPI 寫進 Postgres {討論結論} (Part 4 差異表)
- 下游：WAL 的下游是資料檔（可由 WAL 重播），SSOT 的下游是 GCS Release（可由 Postgres 重新產生） {討論結論} (Part 4 差異表)
- 保存：WAL 短，checkpoint 之後可回收，除非另外做 archive；SSOT 長，是長期的唯一來源 {討論結論} (Part 4 差異表)
- 共同點是方向只有一個：WAL → 資料檔、Postgres → `config_gen` → GCS；下游壞了或錯了就重播或重新產生，兩者下游都可以重建 {討論結論} (Part 4 共同點)
- 在 DB 內部，WAL 在當機復原時扮演「這次改了什麼」的 SSOT；在 prompt 發布設計裡 Postgres 是 SSOT，而 Postgres 自己靠 WAL 保證已 commit 的資料不會掉 {討論結論} (Part 4 兩者的關係)
- WAL 不是 audit log：WAL 給 DB 復原與複寫用、會被回收（除非 archive）、由 DB 引擎寫；audit log 給人查歷史、只能追加且長期保存、由 trigger 寫入的表 {討論結論} (Part 4 容易混淆)

### 下一步學習
- 未討論：Checkpoint——WAL 為什麼不會無限變大，以及當機後從哪裡開始重播 {討論結論} (下一步學習)

## 變更
- （首次產生）

## 候選連結
- wiki：single-source-of-truth（Part 3 摘要與 Part 4 比較的另一方）、btree-vs-lsm（LSM 的 WAL → memtable）、trigger-audit-log（Part 4「WAL 不是 audit log」的對照）、event-log-current-state（只追加日誌可重播出現在狀態）、medallion-architecture（同樣是單向流動、下游可從上游重算，且已有與 SSOT 的比較）、single-writer（WAL 只由 DB 引擎寫、SSOT 只有一處可編輯）、transactional-outbox 與 pubsub-delivery（CDC 從 WAL 讀變更送給其他系統，是 outbox relay 的另一種做法）、postgres-hub、reliable-event-processing（topic）
- system-design raw：single-source-of-truth-postgres-gcs-release-pattern（SSOT 完整設計）、btree-vs-lsm-tree-db-selection、system-design-component-cheatsheet（備份與 PITR 工具）、case-study-3c-recycling-service-audit-log（audit log 由 trigger 寫入）
- ai-new-tech 概念：agent memory 的 transcript 層（原樣只追加、可據以重建上層，對應 WAL 可重播出資料檔）、agent-memory-x-medallion-architecture（下層原樣保留、上層可重算）、injected-context-x-cache-invalidation（衍生複本要能從 source 整批重建）、single-writer（guide 6.2）

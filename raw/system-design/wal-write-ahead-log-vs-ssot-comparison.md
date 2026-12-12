---
source_project: system design & code style
source_file: claude/wal-write-ahead-log-vs-ssot-comparison.md
title: WAL(Write-Ahead Log)概念、使用場景,以及與 SSOT 的比較
first_exported: 2026-12-13
updated: 2026-12-13
---
# WAL(Write-Ahead Log)概念、使用場景,以及與 SSOT 的比較

> 背景:學習 DB 設計慣例時,討論 WAL 是什麼、用在哪裡,以及它和 Single Source of Truth(SSOT)的差別。
> SSOT 的完整設計(Postgres 編輯 + GCS 發布、Release / Pointer 流程)見 `claude/single-source-of-truth-postgres-gcs-release-pattern.md`。本文只摘要 SSOT,並專注在 WAL 與兩者的比較。
> WAL 在 LSM Tree 中的位置見 `claude/btree-vs-lsm-tree-db-selection.md`。備份與 PITR 工具見 `claude/system-design-component-cheatsheet.md`。

---

## Part 1:WAL

### 要解決的問題(Why)

資料庫要同時做到兩件事:

- 寫入要快。
- 當機後,已經回覆「成功」的資料不能消失。

資料真正存放的地方是硬碟上的 data page(資料頁)。改 data page 是隨機寫,很慢。所以資料庫先在記憶體裡改,晚一點再寫回硬碟。

風險:記憶體裡改了,硬碟還沒寫,這時當機,改動就消失了。

### 核心概念(What)

**Write-Ahead Log(WAL,預寫日誌)** 是一個只往後追加的檔案。規則只有一條:

**先把「我要改什麼」寫進 WAL,才能改 data page。**

類比:像「先寫草稿紙,再抄進正式帳本」。
不同點:草稿紙是順序寫入,很快。當機後,可以照著草稿紙把帳補完。

### 流程(How)

小例子:帳戶 A 的餘額從 100 改成 80。

| Step | 發生什麼 | 在哪裡 |
|---|---|---|
| 1 | 把記錄 `A: 100 → 80` 追加到 WAL | WAL buffer(記憶體) |
| 2 | 在記憶體裡改 data page | 記憶體 |
| 3 | `COMMIT`:把 WAL 強制寫到硬碟(`fsync`) | WAL 檔(硬碟) |
| 4 | 回覆客戶「成功」 | — |
| 5 | 之後,背景程序再把 data page 寫回硬碟 | 資料檔(硬碟) |

當機時:

- Step 3 之後當機:硬碟上的 data page 還是 100。重啟後,資料庫讀 WAL,看到 `A: 100 → 80`,重播一次,餘額變 80。
- Step 3 之前當機:WAL 沒有這筆記錄,這筆交易視為沒發生。

重點:commit 只需要一次順序寫入。data page 可以慢慢寫。

---

## Part 2:使用場景

| 場景 | WAL 的角色 |
|---|---|
| Crash recovery(當機復原) | 重播 WAL,補回還沒寫進資料檔的改動 |
| Replication(複寫) | Standby(備援 DB)接收 primary 的 WAL 並重播,兩邊資料一致 |
| PITR(Point-in-Time Recovery,時間點還原) | 一份備份加上連續的 WAL,可以還原到任一時間點。pgBackRest、WAL-G 做這件事 |
| CDC(Change Data Capture,變更資料擷取) | 從 WAL 讀出資料變更,送給其他系統。Debezium 用這個方式 |
| LSM Tree 資料庫 | 寫入先進 WAL,再進 memtable。當機時靠 WAL 救回 memtable 裡的資料 |

---

## Part 3:SSOT(摘要)

同一份資料,只有一個地方可以改。其他地方都是從這裡產生的複本。兩邊不一致時,以 SSOT 為準。

在 prompt 發布設計中:

- Postgres = SSOT。人只能在這裡編輯(經 FastAPI)。
- GCS = 由 `config_gen` 單向產生的 Release。人不能直接改。
- Service 只讀 GCS,不連 Postgres。

---

## Part 4:WAL 與 SSOT 比較

### 核心差異

- WAL 回答:**當機後,怎麼不掉資料?**
- SSOT 回答:**兩份資料不一致時,聽誰的?**

兩者不是對手,可以同時存在。

### 差異表

| | WAL | SSOT |
|---|---|---|
| 回答的問題 | 當機後,怎麼不掉資料? | 兩份資料不一致時,聽誰的? |
| 層次 | 儲存引擎內部的機制 | 跨系統的設計規則 |
| 誰寫入 | DB 引擎,自動 | 人,經 FastAPI 進 Postgres |
| 下游是什麼 | 資料檔(可由 WAL 重播出來) | GCS Release(可由 Postgres 重新產生) |
| 保存多久 | 短。checkpoint 之後可回收,除非另外做 archive | 長。是長期的唯一來源 |

### 共同點:方向只有一個

- WAL:WAL → 資料檔。資料檔壞了,重播 WAL。
- SSOT:Postgres → `config_gen` → GCS。GCS 錯了,重新產生。

兩者的下游都可以重建。

### 兩者的關係

在 DB 內部,WAL 在當機復原時扮演「這次改了什麼」的 SSOT。
在你的 prompt 發布設計裡,Postgres 是 SSOT。Postgres 自己靠 WAL 保證「已 commit 的資料不會掉」。

### 容易混淆:WAL 不是 audit log

| | WAL | Audit log |
|---|---|---|
| 給誰用 | 給 DB 復原、複寫用 | 給人查歷史 |
| 保存 | 會被回收(除非 archive) | 只能追加,長期保存 |
| 誰寫 | DB 引擎 | trigger 寫入的表(見 `claude/case-study-3c-recycling-service-audit-log.md`) |

---

## 下一步學習

**Checkpoint(檢查點)**:WAL 為什麼不會無限變大,以及當機後從哪裡開始重播。

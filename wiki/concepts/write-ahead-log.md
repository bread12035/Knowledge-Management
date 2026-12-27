---
id: write-ahead-log
title: Write-ahead log 與 SSOT（WAL）
type: concept
summary: WAL 是只追加的日誌，規則是先寫 WAL 才改 data page，讓 commit 只需一次順序寫、當機後可重播；它回答「當機後怎麼不掉資料」，SSOT 回答「不一致時聽誰的」，兩者層次不同、共同點是方向單一、下游可重建
domains: [system-design]
sources: [raw/system-design/wal-write-ahead-log-vs-ssot-comparison.md#Part 1:WAL, raw/system-design/wal-write-ahead-log-vs-ssot-comparison.md#Part 2:使用場景, raw/system-design/wal-write-ahead-log-vs-ssot-comparison.md#Part 4:WAL 與 SSOT 比較]
evidence: [討論結論]
related: [single-source-of-truth, btree-vs-lsm, trigger-audit-log, event-log-current-state, medallion-architecture, read-replica]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# Write-ahead log 與 SSOT（WAL）

> WAL 是只追加的日誌，規則是先寫 WAL 才改 data page，讓 commit 只需一次順序寫、當機後可重播；它回答「當機後怎麼不掉資料」，SSOT 回答「不一致時聽誰的」，兩者層次不同、共同點是方向單一、下游可重建

## 重點
- 改硬碟上的 data page 是隨機寫、很慢，所以 DB 先在記憶體改、晚點再寫回；記憶體改了硬碟還沒寫時當機就會掉資料 {討論結論}
- WAL 唯一規則：先把「要改什麼」追加進 WAL，才能改 data page；`COMMIT` 時把 WAL `fsync` 到硬碟就算成功 {討論結論}
- `fsync` 之後當機：data page 還是舊值，重啟後重播 WAL 得到新值；`fsync` 之前當機：WAL 沒這筆，交易視為沒發生 {討論結論}
- 同一份 WAL 還用在 replication（standby 重播）、PITR（備份 + 連續 WAL 還原到任一時間點，pgBackRest、WAL-G）、CDC（Debezium 從 WAL 讀變更）、LSM 的 memtable 救援 {討論結論}
- WAL 不是 audit log：WAL 給 DB 復原與複寫、checkpoint 後可回收（除非 archive）、由引擎寫；audit log 給人查、長期保存（[[trigger-audit-log]]）{討論結論}

## 細節
| | WAL | SSOT |
| --- | --- | --- |
| 回答 | 當機後怎麼不掉資料 | 不一致時聽誰的 |
| 層次 | 儲存引擎內部機制 | 跨系統的設計規則 |
| 寫入者 | DB 引擎自動寫 | 人經 FastAPI 寫進 Postgres |
| 下游 | 資料檔（可由 WAL 重播） | GCS Release（可由 Postgres 重新產生） |
| 保存 | 短，checkpoint 後回收 | 長期唯一來源 |

- 共同點：方向只有一個（WAL → 資料檔；Postgres → `config_gen` → GCS），下游錯了就重播或重產 {討論結論}
- 在 DB 內部，WAL 在當機復原時扮演「這次改了什麼」的 SSOT {討論結論}

## 在設計中怎麼用
- 自己的系統要「先記下意圖、再執行」時，可以照 WAL 的形狀：先追加、再套用、重啟時重播（和 [[event-log-current-state]] 同一個想法）{我的判斷}
- 下一步：checkpoint——WAL 為什麼不會無限變大、當機後從哪裡開始重播 {討論結論}

## 相關
- [[single-source-of-truth]]：另一個層次的「聽誰的」
- [[btree-vs-lsm]]：LSM 寫入先進 WAL
- [[trigger-audit-log]]：WAL 不是 audit log
- [[event-log-current-state]]：只追加、可重算
- [[medallion-architecture]]：同樣是單向、下游可重建
- [[read-replica]]：replica 重播 primary 的 WAL

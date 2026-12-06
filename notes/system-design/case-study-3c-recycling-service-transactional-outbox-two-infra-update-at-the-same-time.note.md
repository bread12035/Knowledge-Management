---
raw: raw/system-design/case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time.md
raw_sha256: 296a135f20f9a4a75021783bc6aab5c2649493a80fe0c70d8eff630fcfa0c781
source: system-design
title: Case study：3C recycling service（GG）— Transactional outbox：兩個系統不能同時成功或同時失敗
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— Transactional outbox：兩個系統不能同時成功或同時失敗（note）

## 一句話
一個動作要同時更新 DB 與 queue 時會有 dual write 問題；transactional outbox 把狀態更新與「要發的事件」寫進同一個 transaction，再由 relay 以「先發送、後更新 `sent_at`」的順序送出，得到 at-least-once，接收端負責去重；GG 中 Inspection → Payment 用 worker pool 直接讀 DB 狀態，所以那一段不需要 outbox。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記，一律標 {討論結論}；#1001、SQL 範例值是教學示意。

### 前言（修正紀錄）
- 本文是「event vs api」那篇所列事件不丟三個前提中的第二個（寫入狀態與發出事件要是同一個動作） {討論結論} (前言、§6)
- 修正紀錄：outbox 欄位由 `sent` 改成 `sent_at`；relay 可以有多個；欄位細節以「database schema design」那篇為準 {討論結論} (前言)

### §1 Why：dual write 問題
- 一個動作要寫兩個不同系統（DB 與 queue）時，兩者無法保證同時成功或同時失敗，這叫 dual write {討論結論} (§1)
- 先寫 DB 再發事件：commit 後當機，單停在 `INSPECTED` 但 Payment 永遠不知道，單卡住且沒有人報錯 {討論結論} (§1)
- 先發事件再寫 DB 也不行：事件發出了，狀態卻沒寫入 {討論結論} (§1)

### §2 What：Transactional outbox
- Transactional outbox：不直接發事件，而是把要發的事件寫進 DB 的 outbox 表，與狀態更新放在同一個 transaction，之後由 relay 負責送出 {討論結論} (§2)
- relay 可能已送出事件但還沒標記已送就當機，下次會再送一次，所以事件可能重複 {討論結論} (§2)

### §3 How
- 同一個 transaction 內：先用 CAS `UPDATE orders SET status='INSPECTED' WHERE id=… AND status='RECEIVED'`，影響 1 列才 `INSERT INTO outbox(event_id, type, order_id, payload)`；影響 0 列就 ROLLBACK、不寫事件 {討論結論} (§3)
- `event_id` 用 `gen_random_uuid()` 在寫入 outbox 時產生 {討論結論} (§3)
- commit 後兩筆資料同時存在或同時不存在；在 commit 前當機，單仍是 `RECEIVED`、沒有事件，狀態一致，重做即可 {討論結論} (§3)
- Relay 定期讀 outbox 中 `sent_at` 為空的列發到 queue，發送成功後再更新該列 `sent_at` {討論結論} (§3)
- 在「發送」與「更新 `sent_at`」之間當機，relay 重啟後會重發，造成重複事件，所以接收端必須是 idempotent consumer {討論結論} (§3)
- 順序必須是先發送再更新 `sent_at`：反過來在兩步之間當機，事件會永遠丟失且無法補救；重複可以去重，丟失不行 {討論結論} (§3)
- 這個取捨就是 at-least-once（至少送達一次） {討論結論} (§3)

### §4 要配的細節
- 只在狀態真的改變（CAS 影響 1 列）時才寫事件；影響 0 列代表別人已做過，再寫會產生多餘事件 {討論結論} (§4)
- `event_id` 只在寫入 outbox 時產生一次，relay 重送沿用同一個 `event_id`，接收端靠它去重 {討論結論} (§4)
- 只有 relay 能直接發布事件；其他模組直接發布會繞過 outbox，可用 Semgrep 規則檢查 {討論結論} (§4)
- Relay 只能更新 `sent_at`：用欄位層級權限，讓 relay 改不了 `payload` 與 `event_id` {討論結論} (§4)
- 可以有多個 relay，用 `FOR UPDATE SKIP LOCKED` 讓它們不搶同一列 {討論結論} (§4)

### §5 對 GG 的簡化
- GG 的 Inspection → Payment 交接設計成 worker pool：Payment 的 worker 直接到 DB 找 `INSPECTED` 的單 {討論結論} (§5)
- 消費者直接讀 DB 時，DB 狀態本身就是事件，不必另外發訊息，因此沒有 dual write、不需要 outbox {討論結論} (§5)
- 需要 outbox 的是另外要發訊息到 queue 的交接點，例如通知客戶、會計出價 {討論結論} (§5)

### §6 事件不丟的三個前提
- 前提一「佇列要持久（重啟後事件還在）」：待討論 {討論結論} (§6)
- 前提二「寫入狀態與發出事件是同一個動作」：由 transactional outbox 解決（本篇） {討論結論} (§6)
- 前提三「事件可能重複送達，接收端要能處理重複」：已在 event vs api 那篇討論 {討論結論} (§6)

### §7 待討論
- 持久佇列怎麼選，尚未決定 {討論結論} (§7)
- 構想：由狀態轉換表的 `emits_event` 決定每個轉換要發哪個事件，由 trigger 自動寫 outbox，避免程式忘記寫 {討論結論} (§7)
- `outbox` 的資料保留期限尚未決定 {討論結論} (§7)

## 變更
- （首次產生）

## 候選連結
- wiki：transactional-outbox（本文是其具體案例與細節來源）、reliable-event-processing（topic）、idempotent-consumer（接收端用 `event_id` 去重）、lease-reaper（`FOR UPDATE SKIP LOCKED` 多 relay／worker pool 領工作）、seat-hold（CAS 條件寫入決定唯一贏家）、completion-marker（`sent_at` 作為明確完成信號）、single-writer（只有 relay 能發布事件）、event-log-current-state（「DB 狀態本身就是事件」）、postgres-hub（DB 同時當 queue）、pubsub-delivery（持久佇列與 at-least-once 重送）、worker-monitor-split、golden-regression-gate（Semgrep 規則擋繞過 outbox 的發布）
- system-design raw：event vs api 那篇（事件不丟三前提、idempotent consumer）、database schema design（outbox 欄位細節）、同系列 3C recycling service case study
- ai-new-tech 概念：single-writer 與 optimistic-concurrency（agent 記憶寫入衝突）、km-dreaming-design 的 analyzer worker pool（同樣用 DB/狀態領工作而非另發訊息）、dreaming 的 `dream/state.json` 處理狀態（處理後才 mark，失敗可重跑，對應 at-least-once 與冪等）

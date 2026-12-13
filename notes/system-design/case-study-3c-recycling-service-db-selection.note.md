---
raw: raw/system-design/case-study-3c-recycling-service-db-selection.md
raw_sha256: 2042844f9fc14727babdfc91e488de9bcc0df917c43cc3268a70d5862a9cb3d7
source: system-design
title: Case study：3C recycling service（GG）— DB selection
generated: 2026-12-13
---
# Case study：3C recycling service（GG）— DB selection（note）

## 一句話
選 DB 先列出設計依賴的五種保證（CAS、多筆同一 transaction、唯一鍵、領單佇列、跨表查詢）再比較；GG 的核心保證是「狀態、audit、outbox 一起成功或一起失敗」，所以主資料全放同一個 Postgres，彈性欄位用 `jsonb`，MongoDB 做得到但不划算，單一 JSON 做不到。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記，一律標 {討論結論}。§4 標題為「決定」，但原文未寫明是使用者決定，故不升級為 {使用者決定}。

### 前言
- 本篇主題是訂單狀態要存在 SQL（Postgres）、MongoDB 還是 JSON；接續「sequential vs worker pool」「event vs api」「audit log」幾篇 {討論結論} (前言)

### §1 Why：先看設計依賴哪些保證
- 選 DB 前先列出設計需要 DB 提供哪些保證，比比較 DB 的功能清單更準 {討論結論} (§1)
- GG 的設計用到五種保證 {討論結論} (§1)

### §2 比較
- 對單筆資料做條件式更新（CAS，用於搶單與狀態轉換）：Postgres 用 `UPDATE ... WHERE status=`，MongoDB 用 `findOneAndUpdate`（單一文件 atomic），單一 JSON 做不到，兩個 worker 同時寫時後寫的蓋掉先寫的 {討論結論} (§2)
- 多筆資料放進同一個 transaction（狀態、audit log、outbox 一起寫）：Postgres 原生支援；MongoDB 支援多文件 transaction，但要在 replica set 上，有限制與效能成本；單一 JSON 做不到 {討論結論} (§2)
- 唯一鍵限制（`processed_events` 去重、`payment_key`）：Postgres 支援，MongoDB 用 unique index，單一 JSON 做不到 {討論結論} (§2)
- 領單佇列（worker pool 找 `INSPECTED` 的單）：Postgres 用 `FOR UPDATE SKIP LOCKED`；MongoDB 用 `findOneAndUpdate` 可行但沒有 `SKIP LOCKED`；單一 JSON 做不到 {討論結論} (§2)
- 會計對帳與跨表查詢（訂單、付款、audit 一起查）：Postgres 用 JOIN 與 SQL 報表；MongoDB 用 aggregation，可行但較繁；單一 JSON 做不到 {討論結論} (§2)

### §3 各選項的結論
- MongoDB 可以做，單一文件更新是 atomic，CAS 沒問題；不建議的原因不是做不到 {討論結論} (§3)
- 在 MongoDB 要讓狀態、audit、outbox 一起成功或失敗，只能靠多文件 transaction，或把 audit 與 outbox 塞進訂單文件 {討論結論} (§3)
- 把 audit 塞進訂單文件，會失去「獨立表、只給 `INSERT` 權限」的保護 {討論結論} (§3)
- 會計對帳需要跨表查詢和報表，是 SQL 的強項 {討論結論} (§3)
- GG 的量不大，用不上 MongoDB 的水平擴展優勢 {討論結論} (§3)
- 單一 JSON（檔案或一個物件）無法讓兩個 worker 安全地同時寫 {討論結論} (§3)
- GCS `ifGenerationMatch` 可對單一物件做條件寫入，但只保證一個物件；GG 需要多筆資料一起成功，所以不夠 {討論結論} (§3)
- JSON 當資料格式沒問題：Postgres 有 `jsonb` 欄位，可放不同機型的不同規格，以及 audit log 的 `detail` {討論結論} (§3)

### §4 決定
- 主資料用 Postgres：`orders`、`order_audit`、`outbox`、`processed_events` 放在同一個 DB {討論結論} (§4)
- 彈性欄位（機型規格）用 `jsonb` {討論結論} (§4)
- 這符合專案慣例：一個 Postgres 當單一樞紐，不另外養其他 DB {討論結論} (§4)

### §5 什麼情況下結論會改變
- 資料結構極度不固定、而且不需要跨紀錄 transaction 時，結論會改變 {討論結論} (§5)
- 寫入量大到單一 Postgres 撐不住、需要分片時，結論會改變 {討論結論} (§5)
- GG 目前兩種情況都不是 {討論結論} (§5)

### §6 待討論
- 未定：`orders`、`order_audit`、`outbox`、`processed_events` 各有哪些欄位與約束 {討論結論} (§6)

## 變更
- （首次產生）

## 候選連結
- wiki：postgres-hub（一個 Postgres 當單一樞紐的決定）、gg-recycling-case-study（topic）、gg-recycling-decisions（GG 已定選擇，可加入 DB 選擇）、seat-hold 與 worker-pool-claim（CAS 搶單）、lease-reaper（`FOR UPDATE SKIP LOCKED` 領單）、transactional-outbox（狀態與 outbox 同一 transaction）、trigger-audit-log（audit 獨立表、只能 INSERT）、idempotent-consumer（`processed_events`、`payment_key` 唯一鍵去重）、versioned-write（GCS `ifGenerationMatch` 只保證單一物件）、pessimistic-lock、state-machine-ownership、reliable-event-processing（topic）
- system-design raw：case-study-3c-recycling-service-sequential-vs-worker-pool、case-study-3c-recycling-service-event-vs-api、case-study-3c-recycling-service-audit-log（前幾篇）、case-study-3c-recycling-service-database-schema-design（§6 待討論的後續）、postgres-hub-hybrid-search-peer-spaced-repetition-pattern
- ai-new-tech 概念：從需求的保證出發選工具而非比功能清單（類似 evaluation 先定主指標與護欄）、agent memory 用檔案或單一 JSON 存狀態時的並行寫入問題（optimistic-concurrency、single-writer）、deterministic-over-llm（結構化欄位用 SQL 查）

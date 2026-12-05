---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-db-selection.md
title: Case study：3C recycling service（GG）— DB selection
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— DB selection

> 學習筆記。主題：訂單狀態要存在哪種資料庫：SQL（Postgres）、MongoDB，還是 JSON。
> 來源：2026-12-03 系統設計討論。接續「sequential vs worker pool」「event vs api」「audit log」幾篇。

## 1. Why：先看設計依賴哪些保證

選 DB 前，先列出設計需要 DB 提供什麼。這比比較 DB 的功能清單更準。

我們的設計用到五種保證。

## 2. 比較

| 設計需要 | 用在哪裡 | Postgres | MongoDB | 單一 JSON（檔案或物件） |
|---|---|---|---|---|
| 對一筆資料做條件式更新（CAS） | 搶單、狀態轉換 | ✓ `UPDATE ... WHERE status=` | ✓ `findOneAndUpdate`，單一文件是 atomic | ✗ 兩個 worker 同時寫，後寫的蓋掉先寫的 |
| 多筆資料放進同一個 transaction | 狀態、audit log、outbox 一起寫 | ✓ 原生支援 | △ 支援多文件 transaction，但要在 replica set 上，有限制與效能成本 | ✗ |
| 唯一鍵限制 | `processed_events` 去重、`payment_key` | ✓ | ✓ unique index | ✗ |
| 領單佇列 | worker pool 找 `INSPECTED` 的單 | ✓ `FOR UPDATE SKIP LOCKED` | △ 用 `findOneAndUpdate` 領單可行，但沒有 `SKIP LOCKED` | ✗ |
| 會計對帳、跨表查詢 | 訂單、付款、audit 一起查 | ✓ JOIN、SQL 報表 | △ 用 aggregation，可行但較繁 | ✗ |

## 3. 各選項的結論

**MongoDB 可以做。** 它的單一文件更新是 atomic，CAS 沒問題。不建議它的原因不是「做不到」，而是：

- 最核心的保證，是「狀態、audit、outbox 三件事一起成功或一起失敗」。在 Postgres 這是原生功能。在 MongoDB 要靠多文件 transaction，或把 audit 和 outbox 塞進訂單文件。塞進去的話，audit 就失去「獨立表、只給 `INSERT` 權限」的保護。
- 會計要對帳，需要跨表查詢和報表。這是 SQL 的強項。
- GG 的量不大。MongoDB 的水平擴展優勢，用不上。

**單一 JSON 不行。** 檔案或一個 JSON 物件，沒有辦法讓兩個 worker 安全地同時寫。GCS 的 `ifGenerationMatch` 可以對單一物件做條件寫入，但只保證一個物件。我們需要的是多筆資料一起成功。

**JSON 當格式沒問題。** Postgres 有 `jsonb` 欄位。不同機型的規格不一樣，這些彈性欄位可以放進 `jsonb`。audit log 的 `detail` 也可以。

## 4. 決定

- 主資料用 Postgres：`orders`、`order_audit`、`outbox`、`processed_events` 都放在同一個 DB。
- 彈性的欄位（機型規格）用 `jsonb`。
- 這也符合專案慣例：一個 Postgres 當單一樞紐，不另外養其他 DB。

## 5. 什麼情況下結論會改變

- 資料結構極度不固定，而且不需要跨紀錄的 transaction。
- 寫入量大到單一 Postgres 撐不住，需要分片。

GG 目前都不是。

## 6. 待討論

- 資料表設計：`orders`、`order_audit`、`outbox`、`processed_events` 各有哪些欄位、哪些約束。

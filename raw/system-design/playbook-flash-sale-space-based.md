---
source_project: system design & code style
source_file: playbook/flash-sale-space-based.md
title: Playbook：電商整點限量特賣（space-based）
first_exported: 2026-12-27
updated: 2026-12-27
---
# Playbook：電商整點限量特賣（space-based）

建立日期：2026-12-24。題目數字是練習用假設。

## 背景
- 整點開賣，流量集中。
- 100 種商品，每種 500 件。
- 尖峰每秒 50,000 次讀取、2,000 次下單。
- DB 約每秒 5,000 次讀取。只加服務機器沒有用。

## 需求
- 不可超賣。
- 一人每種限買 1 件。
- 庫存顯示可晚 2 秒。
- 成功的訂單不可遺失。
- 特賣中可改價、加庫存。

## 設計目的
| 要防的問題 | 做法 |
|---|---|
| 讀取壓垮 DB | 資料放記憶體（Redis，可再加 pod 記憶體） |
| 超賣 | Lua script 把檢查和扣庫存包成 atomic operation |
| 付款中鎖住整批庫存 | 只預扣 1 件 |
| 不付款的人占住庫存 | reaper 回收逾期預扣 |
| Redis 故障遺失訂單 | 付款結果先寫 Postgres，再用 outbox 更新 Redis |
| 付款和逾期回收同時發生 | 只在 Postgres 判定。先寫入的贏 |

## 骨架流程
- Step 1：開賣前，資料從 Postgres 載到 Redis。
- Step 2：下單時，Redis 檢查限購和庫存，扣 1 件。
- Step 3：客戶付款。結果寫 Postgres 和 outbox。
- Step 4：relay 更新 Redis。只有逾期才加回庫存。

例子：`stock:A = 1`，3 人同時下單。1 人成功，2 人失敗。

## 知識點（關鍵字）
- 架構：space-based architecture、processing unit、data grid、data writer
- 快取與並行：Redis、Lua script、atomic operation、Pub/Sub、TTL、樂觀鎖
- 可靠性：reaper、outbox、relay、idempotent、Saga 式補償、dual write
- 復原：Redis 當機時暫停接單，用 Postgres 重建庫存和限購名單

## 可重用的判斷
- 讀取量遠大於 DB 上限時，才考慮把讀寫移到記憶體。
- 「誰贏」只在一個地方判定。
- TTL 只會刪資料。它不會把庫存加回去。

## 尚未解決
- Redis 故障時，付款中的人要退款，還是等期限過完。
- 晚到的付款怎麼記錄。
- 特賣中加庫存怎麼避免和下單衝突。
- Postgres 寫入量需要壓測。
- Redis replica 和 failover。

## 來源筆記
`claude/case-study-flash-sale-space-based-pattern.md`

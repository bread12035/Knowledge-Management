---
source_project: system design & code style
source_file: claude/case-study-flash-sale-space-based-pattern.md
title: Case study：電商整點限量特賣（space-based 練習）
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: case-study-flash-sale-space-based-pattern
aliases: [space-based architecture, 空間式架構, 限量特賣, flash sale, data grid, processing unit, 超賣]
date: 2026-12-23
sources: ["Space-based 系統設計練習：電商整點限量特賣, 2026-12-23"]
related: [[order-payment-deadline-hold-ttl-reaper-pattern]], [[saga-vs-transaction-compensation-comparison]], [[cache-invalidation-stampede-penetration-layers-pattern]], [[outbox-separate-table-vs-business-table-flag-comparison]]
---

# Case study：電商整點限量特賣（space-based 練習）

## 一句話版本
讀取和搶購在記憶體處理。訂單結果以 Postgres 為準。

## 題目（練習用假設）
- 100 種商品，每種 500 件。
- 尖峰每秒 50,000 次讀取、2,000 次下單。DB 約每秒 5,000 次讀取。
- 需求：不可超賣。一人每種限買 1 件。庫存顯示可晚 2 秒。成功訂單不可遺失。特賣中可改價、加庫存。

## 為什麼需要 space-based
讀取量遠大於 DB 上限。只加服務機器沒有用，因為全部打同一個 DB。

## 名詞
- space-based architecture：處理請求時盡量不直接讀寫 DB，資料放在記憶體。
- Processing Unit：處理請求的服務（pod）。
- Data Grid：讓各服務共用或同步記憶體資料。本題用 Redis，是常見的簡化做法。
- Data Writer / relay：在背景把變更傳到另一個儲存處。
- atomic operation：中間不會被插隊的一組動作。
- Lua script：送到 Redis 裡執行的小程式，執行時不被其他指令插隊。
- reaper：定期找出逾期預扣並回收的背景程式。

## 怎麼運作

### 1. 讀取
- Load Balancer 把請求分給 3 個 pod。讀取路徑不需要 partition。
- 開賣前：Postgres → Redis → pod 記憶體。
- 同步：Redis Pub/Sub 通知，加定期重抓當保險。pod 之間不互相呼叫。
- DB read replica 不在這條路徑上。

| | pods → Redis（共享 cache） | pods → pod 記憶體 → Redis |
|---|---|---|
| 速度 | 約 1 ms `[未查證]` | 更快 |
| 舊資料 | pod 端沒有 | 有，要同步 |

### 2. 下單
- Step 1：Redis 用一個 Lua script 檢查限購、檢查庫存、扣 1 件、記下預扣。
- Step 2：成功者去付款。不長時間鎖住整個庫存。
- Step 3：逾期未付，reaper 加回庫存。只靠 TTL 不會加回庫存。

例：`stock:A = 1`，3 人同時下單 → 1 人成功，2 人失敗。pod 顯示舊的「剩 1」也沒關係，成交由 Redis 決定。

這是 Saga 的做法（失敗時做反向動作），但不需要 Saga 框架。

### 3. 寫回（選 A）
- 一個 Postgres transaction 寫「訂單結果」和 outbox。`order_id` 唯一。
- reaper 要回收時，也在 Postgres 寫「過期」。同一訂單只有第一筆寫得進去。
- relay 依 outbox 更新 Redis。只有「過期」才加回庫存，且只加一次（relay 要 idempotent：同一筆做兩次，結果和一次相同）。

### 4. Redis 當機
- 暫停接新訂單。繼續接收付款結果。
- `stock:A` = 500 − 已付款數。例：300 筆已付款 → 200（還要處理付款中的人）。
- 限購名單也從已付款訂單重建。

## 決定與規則
- `[決定]` 寫回選 A：付款結果先寫 Postgres。理由：Redis 故障時不遺失。量撐不住再改 B（清單放 Redis Stream，Data Writer 寫 Postgres）。
- `[決定]` reaper 用樂觀鎖。付款系統優先於 reaper。
- `[決定]` Redis 當機時暫停接單，復原後用 Postgres 重建。
- `[建議]` 規則是「只能從待付款往下改，先到的贏」。付款優先可用寬限時間做到，不能無條件覆蓋。
- `[建議]` 預扣時在 Postgres 留「待付款」紀錄。這會讓下單路徑多寫一次 Postgres。

## 容易搞錯 / 失敗診斷
- 鎖住庫存直到付款完成 → 其他人全部排隊失敗 → 改成預扣 1 件。
- 讀、判斷、寫分三步 → 超賣 → 包成一個 atomic operation。
- 先改 Redis 再寫 Postgres outbox → 中間當機就遺失（dual write） → 清單和改狀態要在同一個系統、同一個動作。
- reaper 看 Redis，付款寫 Postgres → 同一件賣兩次 → 只在一個地方判定輸贏。
- Redis 當機時把付款中的人直接當失敗 → 錢可能已扣 → 要退款，或等付款期限過完再重開。（使用者原本認為是下單失敗、需重新下單。）

## 待決與下一步
- `[待決]` 付款中的人：全部取消並退款，還是等期限過完再重開？
- `[待決]` 晚到的付款：再嘗試預扣，沒庫存就退款（建議）。在 A 的唯一限制下要怎麼記錄，未討論。
- `[待決]` 讀取用 pods → Redis，還是加 pod 記憶體。需壓測。
- `[未查證]` A 約每秒 830 個 transaction（50,000 件在 1 分鐘付完的估算）撐不撐得住，需壓測。
- 未討論：特賣中營運加庫存時，如何避免和下單衝突。
- 下一步：Redis replica + failover。

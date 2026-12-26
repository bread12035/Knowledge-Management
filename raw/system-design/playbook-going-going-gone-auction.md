---
source_project: system design & code style
source_file: playbook/going-going-gone-auction.md
title: Playbook：Going, Going, Gone 直播拍賣
first_exported: 2026-12-27
updated: 2026-12-27
---
# Playbook：Going, Going, Gone 直播拍賣

建立日期：2026-12-24。練習題。細節是討論整理的推斷，不是實際規格。

## 背景
- 出價者看直播，即時出價。
- 拍賣官開啟、關閉、流標。
- 成交後付款、出貨。
- 公司已有元件：NATS（需 JetStream）、Postgres。

## 需求
以下依設計內容整理。
- 最高價要正確。同一筆出價只算一次。
- 出價不能因當機而遺失。
- 直播間顯示最新最高價，不被舊通知蓋掉。
- 同一商品不能同時在兩個 session。
- 沒收款就不出貨。
- 出貨失敗要能退款。
- 得標者逾期不付款，商品要收回。

## 設計目的
| 要防的問題 | 做法 |
|---|---|
| 無效出價進到 DB | 後端服務先擋掉 |
| 同時出價互相覆蓋 | 條件 UPDATE（CAS） |
| 佇列重送造成重複 | 用 `bid_id` 去重 |
| 當機遺失出價 | commit 後才 ack |
| 通知亂序 | `version` 比上次大才推送 |
| 改了狀態但沒發事件 | outbox 加 relay |
| 出貨失敗 | Saga 式退款。退款是新的業務動作 |
| 得標者占住商品 | reaper 把逾期訂單改成 EXPIRED |

## 骨架流程
- Step 1：出價者送出出價，後端服務檢查後發佈到 NATS JetStream。
- Step 2：Bid worker 在一個 transaction 寫出價、更新最高價，再 ack。
- Step 3：Report worker 讀最新狀態，推送到直播間。
- Step 4：成交時，同一個 transaction 寫 SOLD、訂單、outbox。
- Step 5：付款成功後才通知出貨系統。

例子：小華對商品 p9 出價 120。直播間顯示最高價 120，version 加 1。

## 知識點（關鍵字）
- 佇列：NATS JetStream、ack、redelivery、competing workers
- 並行：CAS、lost update、version check、idempotency
- 事件：outbox、relay、LISTEN/NOTIFY、定期掃描補漏
- 流程：狀態機、Saga、compensation、reaper、TTL deadline
- 分層：靜態規則與動態規則分開驗證

## 可重用的判斷
- 便宜的檢查放前面。最終正確性由 DB 保證。
- 通知只是提示。要有掃描補漏。

## 尚未解決
- outbox 用獨立表，還是訂單表加欄位。
- 付款期限多長。晚到的付款收不收。
- 逾期後流標，還是給第二高價。
- 第三方支付是否支援退款和 idempotency key（未查證）。
- 身分權限、audit、監控、影像延遲公平性。

## 來源筆記
`claude/system design case study - going-going-gone-auction-system-flow-pattern.md`。流程圖在 Whiteboard「Going, Going, Gone 拍賣系統流程圖」。

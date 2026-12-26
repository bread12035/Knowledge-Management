---
source_project: system design & code style
source_file: claude/order-payment-deadline-hold-ttl-reaper-pattern.md
title: 逾期未付款：Hold + TTL + Reaper
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: order-payment-deadline-hold-ttl-reaper-pattern
aliases: [Reaper 設計, 逾期未付款取消, Hold + TTL + Reaper, 付款期限, deadline reaper, order 逾期自動取消]
date: 2026-12-21
sources: [Going, Going, Gone 拍賣系統設計練習, 2026-12-21]
related: [[seat-hold-cas-timingwheel-outbox-ticketing-pattern]], [[case-study-3c-recycling-service-sequential-vs-worker-pool]], [[outbox-separate-table-vs-business-table-flag-comparison]], [[pessimistic-lock-vs-occ-cas-comparison]]
---

# 逾期未付款：Hold + TTL + Reaper

> 狀態：這份 note 的設計是 Claude 提出的。使用者還沒討論過。除了標明的，全部是 `[建議]`。

## 一句話版本

- 成交後，order 先「占住」，直到付款期限（`pay_by`）。
- 期限到了還沒付款，Reaper（回收器）把 order 改成 `EXPIRED`。
- 付款和 Reaper 都用條件更新。資料庫決定誰先到，不會出現一半付款、一半取消。

## 為什麼需要它（why）

- 得標者可能一直不付款。
- 沒有期限，order 會永遠停在 `PENDING_PAYMENT`。商品被占住，也沒有人知道。
- 付款和取消可能同時發生。如果沒有保護，會出現「錢收了，order 卻取消了」。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Hold | 暫時占住。成交後，order 先占住商品，等付款 |
| TTL（Time To Live） | 存活時間。這裡是 `pay_by`：付款期限 |
| Reaper | 定時掃描「過期的」，把它們收尾的 worker |
| 條件更新（CAS） | `UPDATE ... WHERE status = ...`。條件不成立就影響 0 列 |

兩種 Reaper 不一樣：

| | Lease Reaper | Deadline Reaper（本篇） |
|---|---|---|
| 為什麼需要 | worker 領單後當機 | 買家不付款 |
| 過期的是什麼 | `lease_until` | `pay_by` |
| 過期後 | 放回 `claimed_from`，重做 | 改成 `EXPIRED`（終態） |

Lease Reaper 見 [[case-study-3c-recycling-service-sequential-vs-worker-pool]]。

## 怎麼運作（how）

Order 建立時，寫入 `pay_by`。

Reaper 找候選：

```sql
SELECT id FROM orders
WHERE status = 'PENDING_PAYMENT' AND pay_by < now()
ORDER BY pay_by LIMIT 100 FOR UPDATE SKIP LOCKED;
```

Reaper 對每一張 order，一個 transaction：

```sql
UPDATE orders SET status = 'EXPIRED'
WHERE id = :o AND status = 'PENDING_PAYMENT' AND pay_by < now();
-- 影響 1 列才繼續
INSERT INTO outbox(event_id, type, order_id)
VALUES (gen_random_uuid(), 'OrderExpired', :o);
```

付款成功時：

```sql
UPDATE orders SET status = 'PAID'
WHERE id = :o AND status = 'PENDING_PAYMENT';
```

小例子：`o1`，`pay_by` 是 t=100（時間單位是示意）。

| 情況 | 結果 |
|---|---|
| t=60 付款成功 | 條件更新成功，`PAID`。t=101 Reaper 掃到：條件不成立，影響 0 列，什麼都不做 |
| 一直不付款，t=101 Reaper 執行 | `EXPIRED`，寫入 `OrderExpired`。付款系統收到後，取消 `p1` |
| t=105 才收到付款回呼 | Order 已是 `EXPIRED`，條件不成立，影響 0 列。錢收了，要走退款 |
| t=100 付款與 Reaper 同時 | 兩個條件更新，資料庫只讓一個成功 |

Reaper 可以重複執行。條件更新讓它安全。

## 決定與規則

- `[建議]` Reaper 的狀態更新與 `OrderExpired` event，放同一個 transaction（outbox，見 [[outbox-separate-table-vs-business-table-flag-comparison]]）。
- `[建議]` 付款和 Reaper 都用條件更新。誰先到都不會出錯。（來源：[[seat-hold-cas-timingwheel-outbox-ticketing-pattern]]。）
- `[建議]` 逾期後才到的付款，走退款（補償）。
- `[建議]` 用部分索引：`pay_by`，條件 `status = 'PENDING_PAYMENT'`。Reaper 只掃還沒付款的。
- `[建議]` 規模小時，定時掃描就夠。到了百萬級再換 Timing Wheel。
- `[未查證]` 第三方支付能不能讓已發出的付款連結失效。

## 容易搞錯 / 失敗診斷

- 症狀：錢收了，order 卻是 `EXPIRED`。原因：付款回呼比 Reaper 晚。修法：條件不成立時，觸發退款，不要默默丟掉。
- 症狀：Reaper 把剛付款的 order 蓋掉。原因：Reaper 沒帶 `status = 'PENDING_PAYMENT'`。修法：更新一定帶狀態條件。
- 症狀：同一張 order 被取消兩次。原因：兩個 Reaper 同時掃到。修法：`SKIP LOCKED`，加條件更新。

## 待決與下一步

- `[待決]` `pay_by` 要多久。
- `[待決]` 在 `pay_by` 之後、Reaper 還沒跑之前到的付款，要接受還是拒絕。
- `[待決]` 逾期後是流標，還是改給第二高價的出價者。
- `[待決]` 不付款的出價者，要不要記錄，或限制參加。
- 下一步：把拍賣系統還沒設計的部分補齊（直播間與 session 生命週期、出價者身份驗證、退款流程）。

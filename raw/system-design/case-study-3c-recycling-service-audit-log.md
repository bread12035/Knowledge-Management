---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-audit-log.md
title: Case study：3C recycling service（GG）— Audit log
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— Audit log

> 學習筆記。主題：怎麼讓每一次狀態轉換都可稽查，而且不會「狀態變了但沒有紀錄」。
> 來源：2026-12-03 系統設計討論。接續「workflow to module & state」那篇的待討論項目。
> 修正紀錄：寫入方式從「程式寫入」改成「DB trigger 寫入」，多了 `writer` 欄位。欄位與 SQL 細節見「database schema design」。

## 1. Why

付款和處置都要「可稽查」。稽查的人會問：這張單，**誰**、**何時**、從哪個狀態改到哪個狀態、**為什麼**？

但 `orders.status` 只留最新的值，歷史會消失。

例如 #1001 現在是 `PAID`。出價從 NT$7,500 改成 NT$7,000，是誰改的？什麼時候改的？查不到。

## 2. What

**Audit log**（稽核紀錄）是一張只能追加（append-only）的表。每次狀態轉換，寫一列。

類比：銀行存摺的明細。餘額是目前狀態，每一列明細是一次變動。
不同之處：存摺由銀行產生。我們要自己確保「每次狀態改變，剛好寫一列」，而且這些列不能被修改或刪除。

每一列記這幾個欄位：

| 欄位 | 意思 |
|---|---|
| `order_id` | 哪張單 |
| `from_status`、`to_status` | 從哪個狀態到哪個狀態 |
| `writer` | DB 的服務身份（`current_user`），程式無法偽造 |
| `actor` | 驗過 token 的真人或服務，由程式傳入 |
| `detail` | 為什麼，例如出價金額、`payment_key`、「lease 過期」 |
| `at` | 什麼時候 |

`writer` 與 `actor` 兩個一起記，稽查時才能對照。`writer` 可信，`actor` 靠程式誠實。

## 3. How：由 DB trigger 寫入

原本的做法是程式在同一個 transaction 裡寫 audit log。這靠程式「記得寫」。有三種情況會漏掉：某個模組忘了寫、維護腳本繞過模組、有人不小心刪掉那一行。

現在的做法：**trigger**（DB 在狀態改變後自動執行的程式）自己寫。規則是：不管是誰、用什麼方式改狀態，一定有紀錄。

DB 只知道連線的服務身份，不知道背後的真人。所以程式在 transaction 開始時，把真人的身份傳進去：

```sql
SELECT set_config('app.actor', 'customer:C1', true);
```

最後的 `true` 表示變數只在這個 transaction 內有效，結束就消失。連線池會重複使用連線，如果變數留在連線上，下一個請求會被記成上一個人。

- Step 1：程式開始 transaction，設定 `app.actor` 和 `app.detail`。
- Step 2：程式執行 CAS：`UPDATE orders ... WHERE status = <舊狀態>`。
- Step 3：更新前的 trigger 查轉換表，檢查轉換合不合法。
- Step 4：更新後的 trigger 寫入 `order_audit`。
- Step 5：`COMMIT`。狀態和紀錄，一起成功或一起失敗。

## 4. 小例子：#1001 付款途中當機（只看付款那一段）

| 時間 | from | to | writer | actor | detail |
|---|---|---|---|---|---|
| 10:40:00 | `INSPECTED` | `PAYING` | `payment_worker` | `service:payment-worker` | `payment_key=pay-1001-x`，第 1 次 |
| 10:41:01 | `PAYING` | `INSPECTED` | `payment_reaper` | `service:payment-reaper` | lease 過期 |
| 10:41:02 | `INSPECTED` | `PAYING` | `payment_worker` | `service:payment-worker` | 同一個 `payment_key`，第 2 次 |
| 10:41:04 | `PAYING` | `PAID` | `payment_worker` | `service:payment-worker` | 付款系統回覆「已處理」 |

稽查的人看這四列，就能重建整件事：A 當機，reaper 回收，B 接手，用同一個 key，只扣一次。

**其他情況：**

| 情況 | 結果 |
|---|---|
| 客戶 Wang 接受 #1001，CAS 影響 1 列 | 自動寫一列，`actor=customer:C1` |
| Wang 重複點了一次，CAS 影響 0 列 | 沒有更新，trigger 不觸發，沒有多餘的紀錄 |
| 維護腳本沒設定 `actor`，直接改狀態 | 拒絕。`actor` 是空的，trigger 丟出錯誤 |
| 維護腳本設定 `actor=admin:ming`，`detail=修正錯誤的狀態` | 通過，紀錄寫著是誰、為什麼 |

## 5. 規則

- **只能追加。** 服務身份對 `order_audit` 沒有 `INSERT`、`UPDATE`、`DELETE`。只有 trigger 函式能寫。稽查人員只有 `SELECT`。
- **和狀態更新在同一個 transaction。** trigger 保證，不靠程式。
- **只在狀態真的變了才寫。** CAS 影響 0 列時，trigger 不觸發，所以失敗的嘗試不進這張表。
- **缺少 `actor` 就拒絕。** 沒有匿名的修改。

## 6. Audit log 與 outbox 的差別

| 項目 | Audit log | Outbox |
|---|---|---|
| 給誰用 | 給人查歷史 | 給系統送出待辦 |
| 寫入時機 | 每次狀態轉換 | 需要通知別人的狀態轉換 |
| 之後會不會被改 | 不會，只能追加 | 會，Relay 送出後更新 `sent_at` |

兩者都要和狀態更新放在同一個 transaction。

## 7. 待討論

- 被拒絕的嘗試（CAS 影響 0 列）要不要記錄在別處，例如應用程式的 log。
- `order_audit` 的保留期限。

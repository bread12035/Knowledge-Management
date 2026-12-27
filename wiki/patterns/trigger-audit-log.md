---
id: trigger-audit-log
title: 由 DB trigger 寫的稽查紀錄（Trigger-based audit log）
type: pattern
summary: 每次狀態轉換由 DB trigger 在同一個 transaction 追加一列到 append-only 表，同時記 DB 身份 writer 與程式傳入的 actor；缺 actor 就拒絕，讓「狀態變了卻沒紀錄」在結構上不可能
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-audit-log.md#1, raw/system-design/case-study-3c-recycling-service-audit-log.md#2, raw/system-design/case-study-3c-recycling-service-audit-log.md#3, raw/system-design/case-study-3c-recycling-service-audit-log.md#4, raw/system-design/case-study-3c-recycling-service-audit-log.md#5, raw/system-design/case-study-3c-recycling-service-audit-log.md#6]
evidence: [討論結論, 示意]
related: [event-log-current-state, transactional-outbox, state-machine-ownership, state-transition-authz, gg-recycling-case-study, write-ahead-log]
status: active
created: 2026-12-06
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 由 DB trigger 寫的稽查紀錄（Trigger-based audit log）

> 每次狀態轉換由 DB trigger 在同一個 transaction 追加一列到 append-only 表，同時記 DB 身份 writer 與程式傳入的 actor；缺 actor 就拒絕，讓「狀態變了卻沒紀錄」在結構上不可能

## 重點
- `orders.status` 只留最新值，歷史會消失；audit log 是只能追加的表，每次轉換一列，像存摺明細 {討論結論}
- 由程式寫 audit 靠「記得寫」，會在三種情況漏：某模組忘了、維護腳本繞過模組、有人誤刪那一行；改由 trigger 寫，誰用什麼方式改狀態都一定有紀錄 {討論結論}
- 同時記 `writer`（DB 的 `current_user`，程式無法偽造）與 `actor`（驗過 token 的真人或服務，由程式傳入）{討論結論}
- 程式用 `SELECT set_config('app.actor', 'customer:C1', true)` 傳入 actor；第三個參數 `true` 讓它只在本 transaction 有效，否則連線池重用時下一個請求會被記成上一個人 {討論結論}
- 缺 `actor` 就拒絕（沒有匿名修改）；CAS 影響 0 列時 trigger 不觸發，失敗的嘗試不進這張表 {討論結論}

## 細節
- 欄位：`order_id`、`from_status`、`to_status`、`writer`、`actor`、`detail`（例：出價金額、`payment_key`、「lease 過期」）、`at` {討論結論}
- 流程：開 transaction 並設 `app.actor`、`app.detail` → CAS `UPDATE orders ... WHERE status=<舊狀態>` → BEFORE UPDATE trigger 查轉換表 → 寫 audit 一列 → commit，狀態與紀錄一起成功或失敗 {討論結論}
- 只能追加：服務身份對 `order_audit` 沒有 `INSERT`、`UPDATE`、`DELETE`，只有 trigger 函式能寫；稽查人員只有 `SELECT` {討論結論}
- 維護腳本沒設 actor 直接改狀態會被拒；設 `actor=admin:ming` 與 `detail` 才能通過 {示意}

**和 outbox 的差別** {討論結論}：
| | Audit log | Outbox |
| --- | --- | --- |
| 給誰 | 人查歷史 | 系統送出待辦 |
| 何時寫 | 每次轉換 | 只在要通知別人時 |
| 寫入後 | 不會被改 | 送出後更新 `sent_at` |

兩者都要和狀態更新同一個 transaction。

## 在設計中怎麼用
- 什麼情況用：付款、處置這類要可稽查的流程；要回答「誰、何時、從哪到哪、為什麼」。
- 怎麼用：audit 表權限只給 trigger 函式；程式每個 transaction 開頭設 actor；`detail` 記變化（例：出價 NT$7,500 → NT$7,000）。
- 和 [[event-log-current-state]] 是同一個想法：明細可以算出現況，現況不能還原明細 {我的判斷}
- 代價：邏輯分散到 DB；被拒絕的嘗試是否記在別處、保留期限未定 {討論結論}

## 相關
- [[event-log-current-state]]：只追加的事實表
- [[transactional-outbox]]：同一個 transaction 的另一種表
- [[state-machine-ownership]]：trigger 同時檢查轉換表
- [[state-transition-authz]]：actor 是驗過的身份
- [[gg-recycling-case-study]]：案例脈絡
- [[write-ahead-log]]：WAL 不是 audit log

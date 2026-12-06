---
raw: raw/system-design/case-study-3c-recycling-service-audit-log.md
raw_sha256: 8b1ffae586e50d990986cb4b7fa9a848fb817a6e6a6cc6791efefa5682b17150
source: system-design
title: Case study：3C recycling service（GG）— Audit log
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— Audit log（note）

## 一句話
訂單每次狀態轉換都由 DB trigger 在同一個 transaction 寫一列到只能追加的 `order_audit`，同時記 DB 服務身份 `writer` 與程式傳入的 `actor`；缺 `actor` 就拒絕，CAS 沒更新就不寫，讓「狀態變了卻沒紀錄」在結構上不可能發生。

## 主張
證據標記對照：原文是 2026-12-03 系統設計討論的學習筆記，沒有證據標記，一律標 {討論結論}；#1001、NT$ 金額、`customer:C1`、`admin:ming`、時間戳等例子值是教學示意。原文修正紀錄寫明寫入方式從「程式寫入」改為「DB trigger 寫入」並新增 `writer` 欄位；原文未標為使用者決定，故不標 {使用者決定}。

### 前言 修正紀錄
- Audit log 的寫入方式已從「程式在 transaction 內寫入」修正為「DB trigger 寫入」，並因此新增 `writer` 欄位；欄位與 SQL 細節在「database schema design」那篇 {討論結論} (前言)
- 本篇接續「workflow to module & state」的待討論項目 {討論結論} (前言)

### §1 Why
- 付款與處置都要可稽查：誰、何時、從哪個狀態到哪個狀態、為什麼 {討論結論} (§1)
- `orders.status` 只留最新值，歷史會消失；例如出價從 NT$7,500 改成 NT$7,000，事後查不到誰、何時改的 {討論結論} (§1)

### §2 What
- Audit log 是只能追加（append-only）的表，每次狀態轉換寫一列；類比存摺明細，餘額是目前狀態、每列明細是一次變動 {討論結論} (§2)
- 與存摺不同，系統要自己保證「每次狀態改變剛好寫一列」且列不能被修改或刪除 {討論結論} (§2)
- 欄位：`order_id`、`from_status`、`to_status`、`writer`、`actor`、`detail`、`at` {討論結論} (§2)
- `writer` 是 DB 的服務身份（`current_user`），程式無法偽造；`actor` 是驗過 token 的真人或服務，由程式傳入 {討論結論} (§2)
- `detail` 記原因，例如出價金額、`payment_key`、「lease 過期」 {討論結論} (§2)
- `writer` 與 `actor` 要一起記以便稽查對照：`writer` 可信，`actor` 靠程式誠實 {討論結論} (§2)

### §3 How：由 DB trigger 寫入
- 由程式在 transaction 內寫 audit log 靠程式「記得寫」，會在三種情況漏掉：某模組忘了寫、維護腳本繞過模組、有人誤刪那一行 {討論結論} (§3)
- 改由 trigger 寫入後，不論誰、用什麼方式改狀態，一定有紀錄 {討論結論} (§3)
- DB 只知道連線的服務身份、不知道背後的真人，所以程式在 transaction 開始時用 `SELECT set_config('app.actor', 'customer:C1', true);` 傳入真人身份 {討論結論} (§3)
- `set_config` 第三個參數 `true` 讓變數只在本 transaction 有效；若留在連線上，連線池重用連線時下一個請求會被記成上一個人 {討論結論} (§3)
- 流程 Step 1–5：開 transaction 並設 `app.actor`、`app.detail` → 執行 CAS `UPDATE orders ... WHERE status = <舊狀態>` → BEFORE UPDATE trigger 查轉換表檢查轉換是否合法 → AFTER UPDATE trigger 寫入 `order_audit` → `COMMIT` {討論結論} (§3 Step 1–5)
- 狀態與紀錄在同一個 transaction，一起成功或一起失敗 {討論結論} (§3 Step 5)

### §4 例子：#1001 付款途中當機
- #1001 的四列紀錄（`INSPECTED→PAYING` by `payment_worker` 第 1 次、`PAYING→INSPECTED` by `payment_reaper` lease 過期、`INSPECTED→PAYING` 同一個 `payment_key` 第 2 次、`PAYING→PAID`）足以讓稽查者重建：A 當機、reaper 回收、B 接手、用同一個 key、只扣一次 {討論結論} (§4)
- 客戶接受訂單且 CAS 影響 1 列時，自動寫一列，`actor=customer:C1` {討論結論} (§4)
- 重複點擊時 CAS 影響 0 列，沒有更新、trigger 不觸發，不會產生多餘紀錄 {討論結論} (§4)
- 維護腳本沒設 `actor` 直接改狀態會被拒絕：`actor` 為空時 trigger 丟出錯誤 {討論結論} (§4)
- 維護腳本設定 `actor=admin:ming` 與 `detail` 後可以通過，紀錄寫明是誰、為什麼 {討論結論} (§4)

### §5 規則
- 只能追加：服務身份對 `order_audit` 沒有 `INSERT`、`UPDATE`、`DELETE`，只有 trigger 函式能寫，稽查人員只有 `SELECT` {討論結論} (§5)
- 與狀態更新在同一個 transaction，由 trigger 保證而不靠程式 {討論結論} (§5)
- 只在狀態真的變了才寫；CAS 影響 0 列時 trigger 不觸發，失敗的嘗試不進這張表 {討論結論} (§5)
- 缺少 `actor` 就拒絕，沒有匿名修改 {討論結論} (§5)

### §6 Audit log 與 outbox 的差別
- Audit log 給人查歷史，每次狀態轉換都寫，寫入後不會被改 {討論結論} (§6)
- Outbox 給系統送出待辦，只在需要通知別人的狀態轉換寫，Relay 送出後會更新 `sent_at` {討論結論} (§6)
- 兩者都要和狀態更新放在同一個 transaction {討論結論} (§6)

### §7 待討論
- 未定：被拒絕的嘗試（CAS 影響 0 列）是否要記在別處，例如應用程式 log {討論結論} (§7)
- 未定：`order_audit` 的保留期限 {討論結論} (§7)

## 變更
- （首次產生）

## 候選連結
- wiki：event-log-current-state（只追加的明細算出現在狀態；存摺類比相同）、transactional-outbox（§6 的對照，同一 transaction 寫入）、seat-hold（CAS 條件寫入決定唯一贏家）、lease-reaper（§4 例子中的 lease 過期與 reaper 回收）、idempotent-consumer（同一個 `payment_key` 只扣一次）、single-writer（只有 trigger 函式能寫 audit 表）、bff-token-handler 與 identity-and-access（交易內 `set_config` 傳入已驗證身份，與 RLS 傳 user id 同一手法）、reliable-event-processing（topic）、postgres-hub
- system-design raw：case-study-3c-recycling-service-database-schema-design（欄位與 SQL 細節）、case-study-3c-recycling-service-workflow-to-module-and-state（前一篇、轉換表）、case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time、case-study-3c-recycling-service-authn-authz（`actor` 來源）
- ai-new-tech 概念：agent memory 的 transcript 層（原樣保留、只追加的最底層，供事後重建）、single-writer（guide 6.2）、agent 行動的可稽查紀錄與 provenance（誰寫的、依據什麼）

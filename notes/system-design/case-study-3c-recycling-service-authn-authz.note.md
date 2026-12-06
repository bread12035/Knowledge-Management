---
raw: raw/system-design/case-study-3c-recycling-service-authn-authz.md
raw_sha256: cbbd08db77fb9bb427b3903af50b5694d25b146e830f25041da2de5f24ee92aa
source: system-design
title: Case study：3C recycling service（GG）— AuthN 與 AuthZ：權限要跟狀態一起看
generated: 2026-12-06
---
# Case study：3C recycling service（GG）— AuthN 與 AuthZ：權限要跟狀態一起看（note）

## 一句話
GG 的授權不是「角色 → 功能」，而是「角色 + 範圍 + 目前狀態 → 狀態轉換」：權限表就是狀態機轉換表多加「誰能做」與「範圍」兩欄，每次轉換在每一層都檢查；自動化 worker 用各自最小權限的 service account，事件只帶事實不帶權限。

## 主張
證據標記對照：原文是學習筆記（來源：2026-12-03 系統設計討論），沒有證據標記，一律標 {討論結論}。原文說「沿用既有決定：每一層都做 AuthN 與 AuthZ」，該決定在另一份原文 `authn-authz-every-layer-verifies-decision` 記為使用者決定（2026-12-02）；本文只是引用，故此處仍標 {討論結論}。客戶 Wang（C1）、Lee（C2）、單 #1001、C9 是教學例子。權限表與服務身份表原文標為「草稿」。

### 前言
- 本文只定義 GG 要檢查什麼；「每一層都做 AuthN 與 AuthZ」沿用既有決定 `authn-authz-every-layer-verifies-decision` {討論結論} (前言)

### §1 核心觀念：權限要跟狀態一起看
- 權限是「角色 + 範圍 + 目前狀態 → 狀態轉換」，不是「角色 → 功能」清單 {討論結論} (§1)
- 同一人同一動作在不同狀態結果不同：客戶對自己的單呼叫 `accept`，狀態 `OFFERED` 時通過，`DRAFT`（還沒出價）或 `PAID`（已過這一步）時拒絕 {討論結論} (§1)
- 一次授權檢查回答三件事：角色能不能寫這個狀態、這張單是不是你的（範圍）、目前狀態是不是這個轉換允許的來源狀態 {討論結論} (§1)
- 「目前狀態」檢查就是 CAS 的 `WHERE status = <舊狀態>` {討論結論} (§1)
- 狀態機的轉換表和權限表是同一張表的兩個面向；看權限要看轉換表，不看功能選單 {討論結論} (§1)

### §2 Why
- 狀態所有權只管「哪個模組能寫哪個狀態」，但請求來自人，只擋模組不夠，每個人也要有明確權限 {討論結論} (§2)
- 要擋的例子：客戶不能接受別人的出價、倉庫人員不能把單改成 `PAID`、會計不能把單標成 `INSPECTED` {討論結論} (§2)

### §3 What：權限綁在狀態轉換上
- 在既有的狀態轉換表上，每個轉換再加兩欄：誰能做（角色）與能做哪些單（範圍） {討論結論} (§3)
- 與門禁卡的差別：門禁卡只在門口刷一次，GG 每次轉換都檢查，而且每一層都檢查 {討論結論} (§3)
- 權限表草稿：建立 `DRAFT` 與寫 `ACCEPTED` 只限客戶且只能是自己的單；`QUOTED` 由 Valuation 模組（系統）寫；`OFFERED` 由會計對待出價的單寫 {討論結論} (§3)
- 權限表草稿：`RECEIVED`、`INSPECTED` 由倉庫人員寫；`PAYING`、`PAID`、`PAY_FAILED` 由 Payment worker（系統）寫；`RESOLD`、`RECYCLED` 由 Disposition worker（系統）寫 {討論結論} (§3)
- 讀取訂單：客戶只能讀自己的單，會計與倉庫人員可讀全部；`order_audit` 只給稽查人員唯讀讀取全部 {討論結論} (§3)

### §4 How：一次轉換的檢查流程
- Step 1 AuthN：驗 token 的簽章、`iss`、`aud`、`exp` {討論結論} (§4)
- Step 2 角色檢查（粗）：例如 `ACCEPTED` 只有客戶角色能寫 {討論結論} (§4)
- Step 3 範圍檢查（細）：單的 `customer_id` 要等於 token 裡的使用者 {討論結論} (§4)
- Step 4 狀態檢查加寫入：CAS（例 `OFFERED` → `ACCEPTED`）與 audit log 寫在同一個 transaction {討論結論} (§4)
- audit 的 `actor` 寫 token 驗過的身份（例 `actor=customer:C1`），不寫請求裡自己填的名字 {討論結論} (§4)
- 最後一層由 DB 的 RLS 再擋一次，即使前面漏寫檢查也看不到別人的單 {討論結論} (§4)
- 失敗回 403：別的客戶接受出價在 Step 3（範圍）失敗；倉庫人員寫 `PAID`、會計寫 `INSPECTED` 在 Step 2（角色）失敗 {討論結論} (§4)

### §5 與既有決定的關係
- Gateway 或 API 入口：驗 token（AuthN），並粗檢角色是否有這個轉換的 scope {討論結論} (§5)
- 模組（業務邏輯）：檢查範圍條件與目前狀態是否允許這個轉換（CAS） {討論結論} (§5)
- DB：RLS 逐列過濾，並用獨立的服務帳號連線 {討論結論} (§5)
- 沒有任何一層直接相信上一層 {討論結論} (§5)

### §6 服務身份
- 自動化 worker 不能借用使用者的 token：付款可能在客戶接受數小時後才發生，token 早已過期；客戶權限只有「接受出價」沒有「付款」；也違反「不原封不動轉發使用者 token」原則 {討論結論} (§6)
- worker 用自己的 service account：給程式用的身份，有自己的憑證與角色，不代表任何人，權限給最小（least privilege） {討論結論} (§6)
- 服務用自己的 `client_id` 與 `client_secret` 向 Keycloak 登入取得 service token，這是 client credentials flow，不需要使用者參與 {討論結論} (§6)
- 服務身份表草稿：`valuation-service` 只寫 `QUOTED`；`disposition-worker` 只寫 `RESOLD`、`RECYCLED` {討論結論} (§6)
- 服務身份表草稿：`payment-worker` 只能 `INSPECTED` → `PAYING` 與 `PAYING` → `PAID`/`PAY_FAILED`；`payment-reaper` 只能 `PAYING` → `INSPECTED` 與 `PAYING` → `PAY_FAILED`，不能寫 `PAID` {討論結論} (§6)
- 服務身份表草稿：`relay` 只寫 outbox 的 `sent` 欄位；`notification-service` 寫 `processed_events` 並讀訂單；兩者都不能寫 `orders` {討論結論} (§6)
- reaper 與 worker 分成兩個身份，reaper 就算出錯也不可能把單標成 `PAID` {討論結論} (§6)
- Payment worker 流程：啟動時用自己的憑證登入拿 service token（`sub=payment-worker`，有效 1 小時，過期前換新）→ CAS 領單 `INSPECTED` → `PAYING` 並檢查權限 → 用自己的憑證與 `payment_key` 呼叫付款系統 → CAS `PAYING` → `PAID`，audit `actor=service:payment-worker` {討論結論} (§6)
- 責任鏈留在同一張單的 audit：`OFFERED` 的 actor 是會計、`ACCEPTED` 的 actor 是客戶、`PAID` 的 actor 是 payment-worker，可回答「誰批准了這筆付款」 {討論結論} (§6)

### §7 事件不帶權限
- 身份與權限不隨訊息傳遞；事件只帶事實，每個接收者用自己的身份行動 {討論結論} (§7)
- `payment-worker` 嘗試寫 `ACCEPTED` 會得到 403，因為它沒有這個權限 {討論結論} (§7)
- 收到偽造事件（例「客戶 C9 已接受 #1001」）時，Notification 不信事件內容，自己去 DB 讀該單的真實狀態與客戶再決定是否寄信 {討論結論} (§7)
- 規則：事件是提示，不是真相，真相以 DB 為準；與「狀態即事件」的想法一致 {討論結論} (§7)

### §8 待討論
- DB 層怎麼守住轉換表與服務帳號權限（role、RLS、只允許合法轉換）留到資料表設計時討論 {討論結論} (§8)
- 稽查人員角色是否需要及其範圍尚未決定 {討論結論} (§8)
- 例外流程新增的狀態要同步加進權限表 {討論結論} (§8)
- 權限名稱與 scope 如何對應到每個 API 留到模組設計時討論 {討論結論} (§8)

## 變更
- （首次產生）

## 候選連結
- wiki：identity-and-access（topic）、gateway-authn-service-authz（入口粗檢 + 每層再檢；該頁 CONFLICT 已由「每一層都檢查」決定關閉）、bff-token-handler（多層 AuthZ、DB RLS）、mcp-server-auth（不轉發使用者 token、檢查 `aud`）、oauth-oidc（client credentials flow、Keycloak）、seat-hold 與 optimistic-concurrency（CAS `WHERE status = <舊狀態>`）、lease-reaper（payment-worker 與 payment-reaper 分身份）、transactional-outbox（relay 只寫 `sent`）、idempotent-consumer（`processed_events`）、single-writer（狀態所有權：每個狀態只有一個寫入者）、single-source-of-truth（真相以 DB 為準）、event-log-current-state（audit 責任鏈）、worker-monitor-split
- system-design raw：authn-authz-every-layer-verifies-decision（沿用的使用者決定）、case-study-3c-recycling-service-workflow-to-module-and-state（狀態轉換表與狀態所有權）、case-study-3c-recycling-service-audit-log、case-study-3c-recycling-service-database-schema-design（§8 的 DB 層守轉換表）、case-study-3c-recycling-service-exception-handling（例外狀態要進權限表）、case-study-3c-recycling-service-event-vs-api（事件是提示）、bff-keycloak-authn-trust-links-pattern、mcp-authn-architecture-and-server-build-pattern
- ai-new-tech 概念：agent 權限最小化與爆炸半徑（dreaming-x-web-content-acquisition）、MCP tool 層級的 scope 權限、不可信輸入當資料不當指示（事件內容不可信、自己回 DB 查證）、agent 用自己的服務身份而非使用者 token

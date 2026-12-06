---
id: state-transition-authz
title: 權限綁在狀態轉換上（State transition authz）
type: pattern
summary: 授權是「角色 + 範圍 + 目前狀態 → 狀態轉換」，權限表就是轉換表多兩欄；自動 worker 用各自最小權限的 service account，事件只帶事實不帶權限
domains: [system-design]
sources: [raw/system-design/case-study-3c-recycling-service-authn-authz.md#1, raw/system-design/case-study-3c-recycling-service-authn-authz.md#3, raw/system-design/case-study-3c-recycling-service-authn-authz.md#4, raw/system-design/case-study-3c-recycling-service-authn-authz.md#5, raw/system-design/case-study-3c-recycling-service-authn-authz.md#6, raw/system-design/case-study-3c-recycling-service-authn-authz.md#7]
evidence: [討論結論]
related: [every-layer-authn-authz, state-machine-ownership, trigger-audit-log, identity-and-access, gg-recycling-case-study]
status: active
created: 2026-12-06
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# 權限綁在狀態轉換上（State transition authz）

> 授權是「角色 + 範圍 + 目前狀態 → 狀態轉換」，權限表就是轉換表多兩欄；自動 worker 用各自最小權限的 service account，事件只帶事實不帶權限

## 重點
- 權限不是「角色 → 功能」清單：同一人同一動作在不同狀態結果不同（客戶對自己的單 `accept`，`OFFERED` 時通過，`DRAFT` 或 `PAID` 時拒絕）{討論結論}
- 一次檢查回答三件事：角色能不能寫這個狀態、這張單是不是你的（範圍）、目前狀態是不是合法來源（就是 CAS 的 `WHERE status = <舊狀態>`）{討論結論}
- 狀態所有權只擋模組；請求來自人，每個人也要有明確權限（客戶不能接受別人的出價、倉庫人員不能寫 `PAID`）{討論結論}
- 自動化 worker 不借用使用者 token（付款可能在數小時後、客戶沒有付款權限）：用自己的 service account，經 client credentials flow 取 token，權限最小 {討論結論}
- 事件是提示、不是真相：事件不帶權限，接收者用自己的身份行動，收到事件後自己去 DB 讀真實狀態再決定 {討論結論}

## 細節
**一次轉換的檢查**（沿用 [[every-layer-authn-authz]]）{討論結論}：
1. AuthN：驗 token 簽章、`iss`、`aud`、`exp`
2. 角色（粗）：例如 `ACCEPTED` 只有客戶能寫
3. 範圍（細）：單的 `customer_id` 等於 token 的使用者
4. 狀態 + 寫入：CAS 與 audit log 同一個 transaction；audit 的 `actor` 寫 token 驗過的身份，不寫請求自填的名字
5. DB 的 RLS 再擋一次

- 服務身份草稿：`payment-worker` 只能 `INSPECTED` → `PAYING`、`PAYING` → `PAID`/`PAY_FAILED`；`payment-reaper` 只能放回或標失敗，不可能標 `PAID`；`relay` 只寫 outbox 的送出欄位；`notification-service` 不能寫 `orders` {討論結論}
- 責任鏈留在同一張單的 audit：`OFFERED` 的 actor 是會計、`ACCEPTED` 是客戶、`PAID` 是 payment-worker，可回答「誰批准了這筆付款」{討論結論}

## 在設計中怎麼用
- 什麼情況用：有狀態機的業務流程，人與自動 worker 都會推進狀態。
- 怎麼用：在轉換表每列加「誰能做」與「範圍」；每個自動元件一個 service account，只給它需要的轉換；把 reaper 與 worker 分成兩個身份；例外流程的新狀態同步加進權限表。
- 代價：權限表隨狀態增加變大；DB 層的 role、RLS、合法轉換如何落實留到資料表設計 {討論結論}

## 未解與衝突
- 稽查人員角色是否需要與其範圍未定；DB 層怎麼守住轉換表與服務帳號權限待討論 {討論結論}

## 相關
- [[every-layer-authn-authz]]：每層都檢查的使用者決定
- [[state-machine-ownership]]：轉換表的來源
- [[trigger-audit-log]]：actor 與 writer
- [[identity-and-access]]：主題總覽
- [[gg-recycling-case-study]]：案例脈絡

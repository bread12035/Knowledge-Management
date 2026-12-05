---
source_project: system design & code style
source_file: claude/authn-authz-every-layer-verifies-decision.md
title: 決定：每一層都做 AuthN 與 AuthZ 檢查（採用 MCP 設計）
first_exported: 2026-12-06
updated: 2026-12-06
---
# 決定：每一層都做 AuthN 與 AuthZ 檢查（採用 MCP 設計）

> 決定日期：2026-12-02。決定者：使用者。
> 這份文件記錄一個設計決定，用來關閉 `gateway-authn-service-authz` 頁的 CONFLICT。
> 背景文件：`mcp-authn-architecture-and-server-build-pattern.md`、`bff-keycloak-authn-trust-links-pattern.md`。

## 1. 原本的衝突

兩種說法並列，沒有說明界線：

- 說法 A（Gateway 集中驗證）：驗證收斂到 Gateway，後面的 worker 與 monitor 可以假設身份為真，不用每一層重驗。
- 說法 B（MCP 設計）：每一層都不盲目相信上一層。MCP server 驗 token，換發下游 token；backend 自己再驗簽章、`aud` 與權限；DB 再用 RLS 擋一層。

## 2. 決定

採用說法 B。

規則：每一步都做 AuthN 檢查，也做 AuthZ 檢查。沒有任何一層直接相信上一層的驗證結果。

說法 A 的「後面可以假設身份為真」不再成立。

## 3. 為什麼

- 只有 Gateway 一道門時，Gateway 被繞過，或後端漏寫一個 `WHERE`，就沒有第二道防線。
- 不可信的一方現在包含 LLM。它可能被 prompt injection。
- 每一層自己檢查，一層出錯，下一層還擋得住。

## 4. 「每步都檢查」的意思

- AuthN：每一層驗自己收到的 token（簽章、`iss`、`aud`、`exp`）。不是每一層都重新登入。
- AuthZ：每一層只問自己該問的事，越往後越細：scope（粗）→ 業務規則（細）→ 逐列過濾。
- 驗簽章用 Keycloak 的公鑰，在本機做，不用每次問 Keycloak。只有 token exchange 需要問 Keycloak。

## 5. 每一步檢查什麼（建議做法）

| Step | 連線 | AuthN：驗 token | AuthZ：問什麼 |
|---|---|---|---|
| 1 | Client → MCP server（即 Gateway） | 簽章、`iss`、`aud`＝這個 server、`exp` | token 有沒有這個 tool 的 scope（粗粒度） |
| 2 | MCP server → Backend | 向 Keycloak 換下游 token。Backend 自己驗簽章、`iss`、`aud`＝backend、`exp` | 業務規則：角色、company、可查幾天（細粒度） |
| 3 | Backend → DB | DB 用獨立的服務帳號。Backend 在交易內設定 user id | 逐列過濾（Postgres 用 RLS；Trino 用 row filter，細節待確認） |

保留不變的規則（每個驗證點都適用）：

- `iss` 網址與演算法白名單寫死在 server 端，不信 client 傳來的值。
- Gateway 保持薄：它就是 MCP server，只驗證與轉發，不放快取與業務邏輯。

## 6. 小例子

輸入：Claude 呼叫 `get_logs(company="B")`。使用者的 token 裡 `company=A`。

- Step 1：簽章、`aud` 都對，scope `logs:read` 有。通過。
- Step 2：Backend 驗 token 通過，但 `company` 是 A，要求的是 B。回 403。
- 如果 Backend 漏寫這個檢查，Step 3 的逐列過濾讓結果變成 0 列。

輸出：403，沒有資料外洩。

## 7. 代價

- Keycloak 要設定 audience mapper、scope、token exchange。
- 每個服務都要有自己的驗證程式。公鑰要快取。

## 8. 還沒決定的細節

- queue 後面的 worker 與 monitor 也適用同一條規則（每步都檢查）。身份怎麼隨訊息傳過去（例如訊息帶簽章的身份資訊），是之後的設計細節。
- Trino 的逐列過濾要用哪種 access control，待確認。
- 下一個要學的主題：scope 怎麼對應到每個 tool。

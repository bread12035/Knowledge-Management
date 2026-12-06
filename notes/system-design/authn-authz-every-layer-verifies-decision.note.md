---
raw: raw/system-design/authn-authz-every-layer-verifies-decision.md
raw_sha256: eae6ba48fe3da7dfbfbf3e7978ac904d3a932010fbbe49ea371fbb8d8ccfa088
source: system-design
title: 決定：每一層都做 AuthN 與 AuthZ 檢查（採用 MCP 設計）
generated: 2026-12-06
---
# 決定：每一層都做 AuthN 與 AuthZ 檢查（採用 MCP 設計）（note）

## 一句話
使用者於 2026-12-02 決定採用 MCP 設計：每一層都自己做 AuthN（驗收到的 token）與 AuthZ（只問自己該問的事、越往後越細），沒有任何一層直接相信上一層；這關閉了 `gateway-authn-service-authz` 頁的 CONFLICT，「Gateway 驗過、後面可假設身份為真」不再成立。

## 主張
證據標記對照：原文明寫「決定者：使用者」，決定本身與規則標 {使用者決定}；理由、建議做法表與代價沒有更細標記，標 {討論結論}；§6 的 `company=A/B` 是教學示意，標 {示意}。

### 前言 決定背景
- 決定日期 2026-12-02，決定者是使用者；目的是關閉 `gateway-authn-service-authz` 頁的 CONFLICT {使用者決定} (前言)
- 背景文件是 `mcp-authn-architecture-and-server-build-pattern.md` 與 `bff-keycloak-authn-trust-links-pattern.md` {討論結論} (前言)

### §1 原本的衝突
- 說法 A（Gateway 集中驗證）：驗證收斂到 Gateway，後面的 worker 與 monitor 可假設身份為真、不用每層重驗 {討論結論} (§1)
- 說法 B（MCP 設計）：MCP server 驗 token 並換發下游 token，backend 自己再驗簽章、`aud` 與權限，DB 再用 RLS 擋一層 {討論結論} (§1)
- 衝突的成因是兩種說法並列，沒有說明適用界線 {討論結論} (§1)

### §2 決定
- 採用說法 B（MCP 設計） {使用者決定} (§2)
- 規則：每一步都做 AuthN 檢查，也做 AuthZ 檢查；沒有任何一層直接相信上一層的驗證結果 {使用者決定} (§2)
- 說法 A 的「後面可以假設身份為真」不再成立，被此決定取代 {使用者決定} (§2)

### §3 為什麼
- 只有 Gateway 一道門時，Gateway 被繞過或後端漏寫一個 `WHERE`，就沒有第二道防線 {討論結論} (§3)
- 不可信的一方現在包含 LLM，它可能被 prompt injection {討論結論} (§3)
- 每一層自己檢查，一層出錯時下一層還擋得住 {討論結論} (§3)

### §4 「每步都檢查」的意思
- AuthN 指每一層驗自己收到的 token（簽章、`iss`、`aud`、`exp`），不是每一層重新登入 {使用者決定} (§4)
- AuthZ 指每一層只問自己該問的事，越往後越細：scope（粗）→ 業務規則（細）→ 逐列過濾 {使用者決定} (§4)
- 驗簽章用 Keycloak 公鑰在本機做，不每次問 Keycloak；只有 token exchange 需要呼叫 Keycloak {討論結論} (§4)

### §5 每一步檢查什麼（建議做法）
- Step 1 Client → MCP server（即 Gateway）：AuthN 驗簽章、`iss`、`aud`＝這個 server、`exp`；AuthZ 檢查 token 有沒有該 tool 的 scope（粗粒度） {討論結論} (§5 Step 1)
- Step 2 MCP server → Backend：向 Keycloak 換下游 token，Backend 自己驗簽章、`iss`、`aud`＝backend、`exp`；AuthZ 檢查業務規則（角色、company、可查幾天，細粒度） {討論結論} (§5 Step 2)
- Step 3 Backend → DB：DB 用獨立服務帳號，Backend 在交易內設定 user id；AuthZ 做逐列過濾（Postgres 用 RLS，Trino 用 row filter，細節待確認） {討論結論} (§5 Step 3)
- 每個驗證點都適用：`iss` 網址與演算法白名單寫死在 server 端，不信 client 傳來的值 {討論結論} (§5)
- Gateway 保持薄：它就是 MCP server，只驗證與轉發，不放快取與業務邏輯 {討論結論} (§5)

### §6 小例子
- Claude 呼叫 `get_logs(company="B")`、token 內 `company=A`：Step 1 簽章、`aud`、scope `logs:read` 都過；Step 2 Backend 發現 company 不符回 403；若 Backend 漏寫此檢查，Step 3 逐列過濾讓結果為 0 列；結果是沒有資料外洩 {示意} (§6)

### §7 代價
- Keycloak 要設定 audience mapper、scope、token exchange {討論結論} (§7)
- 每個服務都要有自己的驗證程式，公鑰要快取 {討論結論} (§7)

### §8 還沒決定的細節
- queue 後面的 worker 與 monitor 也適用「每步都檢查」；身份如何隨訊息傳遞（例如訊息帶簽章的身份資訊）尚未設計 {使用者決定} (§8)
- Trino 逐列過濾要用哪種 access control 待確認 {討論結論} (§8)
- 下一個學習主題：scope 怎麼對應到每個 tool {討論結論} (§8)

## 變更
- （首次產生）

## 候選連結
- wiki：gateway-authn-service-authz（本決定關閉其 CONFLICT，取代「後面可假設身份為真」）、mcp-server-auth（每層再檢查、`aud`、token exchange）、bff-token-handler（多層 AuthZ：BFF、後端、DB RLS）、identity-and-access（topic）、oauth-oidc（Keycloak、token、scope）、worker-monitor-split（queue 後的 worker 與 monitor 也要每步檢查）、postgres-hub（Postgres RLS）、web-content-acquisition（不可信輸入）
- system-design raw：mcp-authn-architecture-and-server-build-pattern、bff-keycloak-authn-trust-links-pattern、trino-gateway-oidc-watermark-pattern（Trino row filter、演算法白名單）
- ai-new-tech 概念：MCP authorization（OAuth 2.1 resource server、tool 層級 scope）、prompt injection 與「LLM 是不可信的一方」（dreaming-x-web-content-acquisition：當資料不當指示、縮小爆炸半徑）、deterministic-over-llm（授權由程式強制，不交給 LLM 判斷）

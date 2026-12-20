---
id: every-layer-authn-authz
title: 每一層都驗證與授權（Every layer authn/authz）
type: decision
summary: 2026-12-02 使用者決定：每一層都自己驗收到的 token（AuthN），也只問自己該問的授權問題（AuthZ，越往後越細）；沒有任何一層直接相信上一層的驗證結果
domains: [system-design]
sources: [raw/system-design/authn-authz-every-layer-verifies-decision.md#1, raw/system-design/authn-authz-every-layer-verifies-decision.md#2, raw/system-design/authn-authz-every-layer-verifies-decision.md#3, raw/system-design/authn-authz-every-layer-verifies-decision.md#4, raw/system-design/authn-authz-every-layer-verifies-decision.md#5, raw/system-design/authn-authz-every-layer-verifies-decision.md#7, raw/system-design/authn-authz-every-layer-verifies-decision.md#8]
evidence: [使用者決定, 討論結論, 示意]
related: [gateway-authn-service-authz, mcp-server-auth, bff-token-handler, identity-and-access, state-transition-authz, red-team-eval-x-every-layer-authn-authz]
status: active
created: 2026-12-06
last_dreamed: 2026-12-20
review_count: 1
next_review: 2026-12-27
---
# 每一層都驗證與授權（Every layer authn/authz）

> 2026-12-02 使用者決定：每一層都自己驗收到的 token（AuthN），也只問自己該問的授權問題（AuthZ，越往後越細）；沒有任何一層直接相信上一層的驗證結果

## 重點
- 決定（2026-12-02）：採用 MCP 設計；每一步都做 AuthN 與 AuthZ，沒有任何一層直接相信上一層 {使用者決定}
- 這取代了 [[gateway-authn-service-authz]] 原本的「驗證收斂到 Gateway，後面的 worker 與 monitor 可假設身份為真、不用每層重驗」，關閉該頁的 CONFLICT {使用者決定}
- AuthN 指每一層驗自己收到的 token（簽章、`iss`、`aud`、`exp`），不是每一層重新登入 {使用者決定}
- AuthZ 指每一層只問自己該問的事，越往後越細：scope（粗）→ 業務規則（細）→ 逐列過濾 {使用者決定}
- 理由：只有一道門時，Gateway 被繞過或後端漏寫一個 `WHERE` 就沒有第二道防線；不可信的一方現在包含可能被 prompt injection 的 LLM {討論結論}

## 細節
| 步驟 | AuthN | AuthZ |
| --- | --- | --- |
| Client → MCP server（即 Gateway） | 簽章、`iss`、`aud` = 這個 server、`exp` | token 有沒有該 tool 的 scope（粗） |
| MCP server → Backend | 換下游 token；Backend 自己驗，`aud` = backend | 業務規則：角色、company、可查幾天（細） |
| Backend → DB | DB 用獨立服務帳號，Backend 在交易內設 user id | 逐列過濾（Postgres RLS；Trino row filter 待確認） |

- 每個驗證點：`iss` 與演算法白名單寫死在 server 端，不信 client 傳來的值 {討論結論}
- 驗簽章用 Keycloak 公鑰在本機做；只有 token exchange 要呼叫 Keycloak {討論結論}
- Gateway 保持薄：它就是 MCP server，只驗證與轉發，不放快取與業務邏輯 {討論結論}
- 例子：Claude 呼叫 `get_logs(company="B")`、token 內 `company=A`。Step 1 全過；Step 2 Backend 發現 company 不符回 403；若 Backend 漏寫，Step 3 逐列過濾回 0 列 {示意}

## 在設計中怎麼用
- 引用這頁說明「為什麼後端還要再驗一次」；不必再討論集中驗證或每層驗證。
- 新服務：寫下它收到誰的 token、`aud` 是什麼、它負責哪一層粒度的授權。
- 代價：Keycloak 要設定 audience mapper、scope、token exchange；每個服務都要有驗證程式並快取公鑰 {討論結論}

## 未解與衝突
- 未設計：queue 後面的 worker 與 monitor 也適用「每步都檢查」，但身份怎麼隨訊息傳遞還沒定 {使用者決定}
- 3C 回收案例的做法是「事件只帶事實、不帶權限，worker 用自己的 service account」（[[state-transition-authz]]），可作為候選答案，尚未被確認為這題的決定 {討論結論}{我的判斷}
- Trino 逐列過濾用哪種 access control 待確認；下一步：scope 怎麼對應每個 tool {討論結論}

## 相關
- [[gateway-authn-service-authz]]：被取代的「後面不必重驗」說法所在頁
- [[mcp-server-auth]]：決定採用的設計來源
- [[bff-token-handler]]：Web 版的多層 AuthZ
- [[identity-and-access]]：主題總覽
- [[state-transition-authz]]：在狀態轉換上落實每層檢查的案例
- [[red-team-eval-x-every-layer-authn-authz]]：跨領域：Red Team 驗證權限強制

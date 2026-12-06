---
id: identity-and-access
title: 身分驗證與授權（Identity and access）
type: topic
summary: 從 OAuth/OIDC 概念、Gateway 集中驗證、Web 的 BFF，到 MCP server：祕密留在能保守祕密的一方，經過不可信一方的東西只放被看到也沒用的值，授權由程式強制
domains: [system-design]
sources: [raw/system-design/oauth-oidc-keycloak-sso-concepts.md#1, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#7, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#8, raw/system-design/trino-gateway-oidc-watermark-pattern.md#為什麼採用這些技術, raw/system-design/authn-authz-every-layer-verifies-decision.md#2]
evidence: [討論結論, 使用者決定]
related: [oauth-oidc, gateway-authn-service-authz, bff-token-handler, mcp-server-auth, every-layer-authn-authz, state-transition-authz]
status: active
created: 2026-11-29
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# 身分驗證與授權（Identity and access）

> 從 OAuth/OIDC 概念、Gateway 集中驗證、Web 的 BFF，到 MCP server：祕密留在能保守祕密的一方，經過不可信一方的東西只放被看到也沒用的值，授權由程式強制

## 重點
- 學習分層：第 1 層 [[oauth-oidc]]（概念）→ 第 2 層 [[bff-token-handler]]（Browser–BFF–Keycloak–DB）→ 第 3 層 [[mcp-server-auth]]；下一層是 JWT / JWKS 與 AuthZ 細節 {討論結論}
- 使用者既有決定：Keycloak 發 JWT，Gateway（FastAPI）驗簽與 issuer，realm 與演算法白名單寫死（[[gateway-authn-service-authz]]）{使用者決定}
- 2026-12-02 決定：每一層都自己驗 token、只做自己那層的授權，沒有任何一層直接相信上一層（[[every-layer-authn-authz]]）{使用者決定}
- 祕密只放在能保守祕密的一方；密碼只交給身分服務；不可信的一方（瀏覽器、LLM）只拿參考編號或結果 {討論結論}
- 一個檢查只回答一個問題（`client_secret`、PKCE、簽章、`aud`、`exp` 各管一件）{討論結論}
- 授權多層：入口粗粒度、服務再檢查、DB 用 RLS 做最後一道防線；身分一路帶到 DB {討論結論}

## 細節
| | 不可信的一方 | 保管 token 的一方 | 驗 token 的一方 |
| --- | --- | --- | --- |
| Web（BFF） | 瀏覽器（XSS） | BFF session | BFF、後端 |
| MCP | LLM（prompt injection） | MCP client | MCP server、backend |
| Log 系統 Gateway | 呼叫方自稱的來源 | Client | Gateway |

## 在設計中怎麼用
新服務接身分時，逐項回答：
- 誰是不可信的一方？它手上會有什麼？
- Token 存在哪裡？會不會經過不可信的一方？
- 每個收到 token 的元件，檢查哪些欄位（簽章、`iss`、`aud`、`exp`、scope）？
- 授權在哪幾層做？DB 是否用使用者身分查詢？

## 未解與衝突
- 已解決（2026-12-02）：驗證集中在 Gateway 還是每層都驗，使用者決定每層都驗（[[every-layer-authn-authz]]）。
- 未設計：queue 後的 worker 身份如何隨訊息傳遞；3C 回收案例的候選做法是事件不帶權限、worker 用自己的 service account（[[state-transition-authz]]）。

## 相關
- [[oauth-oidc]]：概念
- [[gateway-authn-service-authz]]：集中驗證
- [[bff-token-handler]]：Web 端
- [[mcp-server-auth]]：MCP 端
- [[every-layer-authn-authz]]：每層都驗的使用者決定
- [[state-transition-authz]]：權限綁在狀態轉換上的案例

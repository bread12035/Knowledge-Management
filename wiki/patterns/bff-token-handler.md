---
id: bff-token-handler
title: BFF 保管 token 與分段信任（BFF token handler）
type: pattern
summary: BFF 當 confidential client 跑 Authorization Code + PKCE，token 與祕密留在後端，瀏覽器只拿 HttpOnly 參考 cookie；每段連線各用一種信任方法，AuthZ 在 BFF、後端、DB RLS 各檢查一次
domains: [system-design]
sources: [raw/system-design/bff-keycloak-authn-trust-links-pattern.md#2, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#3, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#4, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#6, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#7, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#9]
evidence: [討論結論, 示意]
related: [identity-and-access, oauth-oidc, mcp-server-auth, gateway-authn-service-authz, pass-by-reference, every-layer-authn-authz]
status: active
created: 2026-11-29
last_dreamed: 2026-12-13
review_count: 1
next_review: 2026-12-20
---
# BFF 保管 token 與分段信任（BFF token handler）

> BFF 當 confidential client 跑 Authorization Code + PKCE，token 與祕密留在後端，瀏覽器只拿 HttpOnly 參考 cookie；每段連線各用一種信任方法，AuthZ 在 BFF、後端、DB RLS 各檢查一次

## 重點
- OAuth 的 Client 是 BFF（confidential client，持有 `client_secret`），不是瀏覽器；流程是 Authorization Code flow with PKCE {討論結論}
- 經過瀏覽器的東西一律當成會被看到：網址裡只放被看到也沒用的 `state`、`code_challenge`、`code`；`code_verifier`、`client_secret`、token 從不經過瀏覽器 {討論結論}
- Token 存在 BFF 的 session，瀏覽器只拿 HttpOnly 的 `sid` cookie；被 XSS 也偷不到 token，這是 BFF 存在的主要理由 {討論結論}
- 密碼只在瀏覽器與 Keycloak 之間輸入，BFF 不在場 {討論結論}
- 一個檢查只回答一個問題：`client_secret` 證明「我是這個 App」，PKCE 證明「換 token 的就是發起登入的那方」，簽章證明「token 是 Keycloak 發的」，`state` 防止被硬塞別人發起的登入 {討論結論}
- AuthZ 多層：BFF 做粗粒度（角色能打哪些 API），後端再檢查一次，DB 用 RLS 管到每一列；只在 BFF 做不夠 {討論結論}

## 細節
**流程** {討論結論}：
1. BFF 產生 `state` 與 `code_verifier` 存 session，把瀏覽器導向 Keycloak（附 `state`、`code_challenge`）。
2. 使用者在 Keycloak 輸入密碼。
3. Keycloak 導回 `/callback?code=...&state=...`；BFF 確認 `state` 是自己發的。
4. BFF 經後通道送 `code`、`code_verifier`、`client_secret`；Keycloak 驗 `SHA256(code_verifier)` 與 secret 後回 ID / access / refresh token。
5. BFF 用公鑰驗簽章，檢查 `iss`、`aud`、`exp`。
6. Token 留在 session，換發新的 `sid` 給瀏覽器（防 session fixation）。
7. 之後：瀏覽器帶 cookie → BFF 查 session → 用 Bearer header 呼叫後端。

**三段連線的信任** {討論結論}：
| 連線 | 怎麼信任 |
| --- | --- |
| Browser–BFF | `sid` 對應的 session 裡有已驗證身分就放行，沒有就 302 去登入 |
| BFF–Keycloak | 瀏覽器看得到的值不足以換 token，還需要 `code_verifier` 與 `client_secret`；竄改的 token 簽章驗不過 |
| 後端–DB | 後端在交易內設定已驗證的 user id，RLS 依它過濾；前提是只有後端能連 DB（網路隔離、獨立 DB 帳號） |

- 瀏覽器有兩個 cookie：BFF 的 `sid`（Keycloak 不知道）與 Keycloak 自己的登入 cookie（BFF 不知道，用來做 SSO）{討論結論}
- 目標不是讓瀏覽器完全沒有記錄，而是留在瀏覽器的東西被看到也不能冒充使用者 {討論結論}

## 在設計中怎麼用
- 什麼情況用：瀏覽器前端要呼叫需要使用者身分的後端 API。
- 怎麼用：BFF 跑 OAuth、保管 token；瀏覽器只拿 HttpOnly 參考 cookie；後端與 DB 各自再做授權；用使用者自己的身分查 DB（不是共用帳號），RLS 才有意義。
- 和 [[pass-by-reference]] 同一個形狀：不可信的一方只拿 handle（`sid`），真正的東西留在受控的環境 {我的判斷}
- 代價：BFF 要保存 session（有狀態）；DB 層的信任依賴網路隔離。

## 相關
- [[identity-and-access]]：主題總覽
- [[oauth-oidc]]：協定的基本概念
- [[mcp-server-auth]]：同一套原則投射到 MCP
- [[gateway-authn-service-authz]]：AuthN 集中、AuthZ 在服務
- [[pass-by-reference]]：只給 handle 不給內容
- [[every-layer-authn-authz]]：多層授權成為使用者決定

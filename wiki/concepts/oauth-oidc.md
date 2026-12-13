---
id: oauth-oidc
title: OAuth 2.0、OIDC、SSO 與 Keycloak（OAuth / OIDC）
type: concept
summary: OAuth 管授權（能做什麼），OIDC 加在 OAuth 上管登入（你是誰），SSO 是登入一次用多個系統的目標，Keycloak 是照兩者發 token 的 Identity Provider
domains: [system-design]
sources: [raw/system-design/oauth-oidc-keycloak-sso-concepts.md#1, raw/system-design/oauth-oidc-keycloak-sso-concepts.md#2, raw/system-design/oauth-oidc-keycloak-sso-concepts.md#3, raw/system-design/oauth-oidc-keycloak-sso-concepts.md#4, raw/system-design/oauth-oidc-keycloak-sso-concepts.md#5, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#1, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#10, raw/system-design/crypto-auth-concepts-cheatsheet.md#4, raw/system-design/crypto-auth-concepts-cheatsheet.md#5]
evidence: [討論結論, 示意]
related: [identity-and-access, bff-token-handler, gateway-authn-service-authz]
status: active
created: 2026-11-29
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# OAuth 2.0、OIDC、SSO 與 Keycloak（OAuth / OIDC）

> OAuth 管授權（能做什麼），OIDC 加在 OAuth 上管登入（你是誰），SSO 是登入一次用多個系統的目標，Keycloak 是照兩者發 token 的 Identity Provider

## 重點
- 四者在不同層次：OAuth 2.0 是協定（管授權）、OIDC 是 OAuth 上的一層（管登入）、SSO 是目標、Keycloak 是工具 {討論結論}
- OAuth 讓 App A 經使用者同意後拿到一張有範圍限制的 access token，全程看不到使用者在 B 的密碼 {討論結論}
- Access token 只說「可以做什麼」，不說「你是誰」，所以不能單獨拿來做登入 {討論結論}
- OIDC 和 OAuth 流程幾乎相同，只多兩件事：請求加 scope `openid`、回應多一張 ID token（帶 `sub`、`name`、`email`）{討論結論}
- Keycloak 管帳號密碼、照 OAuth/OIDC 發 token、記得使用者已登入（所以第二個 App 不用再輸入密碼，這就是 SSO）；App 只需檢查 token 是不是真的 {討論結論}
- 簽章不是加密：Keycloak 用私鑰簽 token（RS256），驗證者用 JWKS 公鑰驗；token 內容仍可被讀取 {討論結論}

## 細節
- 結構相同：憑證 = 內容（網域 + 公鑰）+ CA 的簽章；JWT = token 內容 + IdP 的簽章；簽章是「值」、憑證是「文件」{討論結論}
- TLS = 憑證（驗身分）+ Diffie-Hellman（換鑰匙，TLS 1.3）+ 對稱式加密（傳資料）；OAuth / OIDC 的請求與 token 都走 TLS {討論結論}
- 公鑰加密與簽章方向相反：加密是公鑰鎖、私鑰開；簽章是私鑰簽、公鑰驗 {討論結論}
- 常見混淆：「OAuth 就是 SSO」錯（規則 vs 目標）；「OAuth 負責登入」錯（登入是 OIDC）；「Keycloak 就是 OAuth」錯（它是照規則實作的服務）{討論結論}
- 只用 hash 不夠防竄改：SHA256 沒有金鑰、誰都能重算；簽章多出只有私鑰持有者做得到的一步 {討論結論}
- 簽章（長期金鑰對、誰有公鑰都能驗）和 PKCE（每次登入隨機產生、先給 `SHA256(code_verifier)` 後給原值）證明的是不同的事：前者證明「誰做的、沒被改」，後者證明「同一方先承諾、後揭露」{討論結論}

## 在設計中怎麼用
- 要「代表使用者呼叫 API」→ OAuth access token；要「知道使用者是誰」→ OIDC ID token。
- 公司內多個 App 共用登入 → 一個 Identity Provider（Keycloak），App 不存密碼。
- 下一層要學 JWT 欄位：`iss`、`aud`、`exp` 各檢查什麼 {討論結論}

## 相關
- [[identity-and-access]]：身分與存取的主題總覽
- [[bff-token-handler]]：Web 端怎麼跑這套流程
- [[gateway-authn-service-authz]]：Gateway 驗 Keycloak 簽的 JWT

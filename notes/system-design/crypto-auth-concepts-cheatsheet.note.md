---
raw: raw/system-design/crypto-auth-concepts-cheatsheet.md
raw_sha256: 7af0145cb3a172823b76238f4f3bbcc880552e9d454b303ffafa0315c8c79278
source: system-design
title: 密碼學與認證概念速查表
generated: 2026-12-13
---
# 密碼學與認證概念速查表（note）

## 一句話
從對稱式加密、公私鑰、hash、數位簽章，到憑證、CA、TLS，再到 AuthN/AuthZ、OAuth、OIDC、SSO、Keycloak、JWT，每個名詞只記「解決的問題」與「一句話作法」，並說明它們如何組合：簽章 = hash + 私鑰，憑證與 JWT 都是「內容 + 簽章」，TLS 用對稱式加密傳資料。

## 主張
證據標記對照：原文是學習筆記總覽，沒有證據標記，一律標 {討論結論}。

### §1 密碼學基礎
- 對稱式加密（如 AES）加密與解密用同一把鑰匙，速度快；缺點是鑰匙要怎麼安全交給對方 {討論結論} (§1)
- 公鑰 / 私鑰是一對鑰匙，解決沒見過面也要安全傳祕密的問題：公鑰可公開、用來鎖，私鑰自己保管、用來開 {討論結論} (§1)
- RSA 是產生鑰匙對的一種演算法，靠「兩個大質數相乘很容易，反推很難」 {討論結論} (§1)
- Diffie-Hellman 讓雙方不傳祕密也得到同一把鑰匙：各自算公開值、交換後各自算出相同的共用鑰匙；TLS 1.3 用它 {討論結論} (§1)
- Hash（如 SHA-256）把任意長度輸入變成固定長度的指紋；改一個字輸出完全不同，且不能反推 {討論結論} (§1)
- 數位簽章證明「誰寫的」和「沒被改過」：對 hash 用私鑰簽，別人用公鑰驗 {討論結論} (§1)

### §2 信任與傳輸
- 憑證回答「這把公鑰屬於誰」：內容是「網域 + 公鑰」，由 CA 用私鑰簽名；憑證 = 內容 + 簽章 {討論結論} (§2)
- CA 是大家都信任的第三方，檢查申請人身分後簽發憑證；瀏覽器內建一份信任的 CA 公鑰名單 {討論結論} (§2)
- TLS / HTTPS 防止網路上的資料被偷看或竄改：handshake 先驗憑證、再約定 session key，之後用對稱式加密傳資料 {討論結論} (§2)

### §3 認證與授權
- AuthN 回答「你是誰」（帳號密碼、ID token 等）；AuthZ 回答「你可以做什麼」（檢查權限、access token 的範圍） {討論結論} (§3)
- OAuth 2.0 解決 App A 要用你在 App B 的資料卻不能拿你的密碼：你同意後，B 發有限制的 access token 給 A；它管授權，不管登入 {討論結論} (§3)
- OIDC 在 OAuth 上多加 scope `openid`、多發一個 ID token，補上 OAuth token 不知道「你是誰」的缺口；它管登入 {討論結論} (§3)
- SSO 是「登入一次，其他系統向同一個 IdP 拿 token，不用再輸入密碼」的目標，不是工具 {討論結論} (§3)
- Keycloak 是 IdP 工具：集中管帳號，照 OAuth + OIDC 規則發 token，取代每個 App 各自存密碼、發 token {討論結論} (§3)
- JWT 是一段帶簽章的 JSON；API 用公鑰驗簽章，確認 token 是 IdP 發的、沒被改 {討論結論} (§3)

### §4 怎麼串起來
- 數位簽章 = Hash + 私鑰簽名 {討論結論} (§4)
- 憑證 = 內容 + CA 的數位簽章；JWT = token 內容 + IdP 的數位簽章，兩者結構相同 {討論結論} (§4)
- TLS = 憑證（驗身分）+ 公鑰或 Diffie-Hellman（換鑰匙）+ 對稱式加密（傳資料） {討論結論} (§4)
- OAuth / OIDC 的請求和 token 都透過 TLS 傳送 {討論結論} (§4)

### §5 常見混淆
- 簽章是「值」，憑證是「文件」：簽章回答「是不是這把私鑰簽的」，憑證回答「這把公鑰屬於誰」 {討論結論} (§5)
- 公鑰加密與簽章方向相反：加密是公鑰鎖、私鑰開；簽章是私鑰簽、公鑰驗 {討論結論} (§5)
- OAuth 管授權，OIDC 管登入，SSO 是目標，Keycloak 是工具 {討論結論} (§5)
- RSA 只是產生鑰匙對的一種演算法；TLS 1.3 換鑰匙已改用 Diffie-Hellman {討論結論} (§5)

### §6 相關文件
- OAuth、OIDC、SSO、Keycloak 的詳細關係另見 `claude/oauth-oidc-keycloak-sso-concepts.md`；本文只是總覽 {討論結論} (§6)

## 變更
- （首次產生）

## 候選連結
- wiki：oauth-oidc（OAuth 管授權、OIDC 管登入、SSO 是目標、Keycloak 是工具，與本文 §3、§5 重疊）、identity-and-access（topic 總覽，本文可當密碼學前置層）、bff-token-handler（簽章 vs 加密、RS256、JWKS 公鑰驗簽）、mcp-server-auth（驗 JWT 簽章與 `aud`）、gateway-authn-service-authz、every-layer-authn-authz（每層自己驗 token）
- system-design raw：oauth-oidc-keycloak-sso-concepts（§6 指向的詳細版）、bff-keycloak-authn-trust-links-pattern（簽章 vs PKCE、SHA256 的兩種用法）
- ai-new-tech 概念：MCP authorization（OAuth 2.1 resource server 驗 JWT）、optimistic-concurrency（以 hash 當內容指紋比對版本）

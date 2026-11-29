---
raw: raw/system-design/oauth-oidc-keycloak-sso-concepts.md
raw_sha256: 923bfd8f0cf8aed6df4539ea6fc6b070456f26158db9852c068674c392fc4ad1
source: system-design
title: OAuth 2.0、OIDC、SSO、Keycloak：四個名詞的關係
generated: 2026-11-29
---
# OAuth 2.0、OIDC、SSO、Keycloak：四個名詞的關係（note）

## 一句話
OAuth 2.0 是管「授權」的規則，OIDC 是加在 OAuth 上管「登入」的規則，SSO 是「登入一次用很多系統」的目標，Keycloak 是照 OAuth + OIDC 發 token、做出 SSO 的 Identity Provider；App 自己只需檢查 token 是不是真的。

## 主張
證據標記對照：原文是學習筆記（第 1 層），沒有證據標記，概念陳述標 {討論結論}；列印 App、旅館房卡、Wang 登入等教學例子與類比標 {示意}。

### §1 一句話版本
- OAuth 2.0、OIDC、SSO、Keycloak 位於不同層次，不是同一件事 {討論結論} (§1)
- OAuth 2.0 是 protocol（事先約好的交換規則），管授權：App A 可以代表使用者做什麼 {討論結論} (§1)
- OIDC（OpenID Connect）是加在 OAuth 上的一層規則，管登入：使用者是誰 {討論結論} (§1)
- SSO（Single Sign-On）是目標而非協定：登入一次就能用很多系統 {討論結論} (§1)
- Keycloak 是 Identity Provider 工具：確認使用者身分並發 token，照 OAuth + OIDC 運作來做出 SSO {討論結論} (§1)
- OAuth 只是規則，本身不發 token；發 token 的是 Identity Provider {討論結論} (§1)

### §2 OAuth 2.0
- OAuth 解決的問題：App A 要用使用者在 App B 的資料時，不必拿到 B 的密碼，而是經使用者同意後由 B 發一張有限制的通行證給 A {討論結論} (§2)
- 典型流程：App 把使用者導到提供者的同意頁 → 使用者同意特定範圍 → 提供者發 access token 給 App → App 帶 token 呼叫 API {示意} (§2 列印 App 讀 Google 相簿)
- OAuth 流程中第三方 App 全程看不到使用者密碼 {討論結論} (§2)
- access token 只表示「可以做什麼」，不包含「你是誰」，因此不能單獨用來做登入 {討論結論} (§2)

### §3 OIDC
- 要做登入就必須知道使用者是誰，而 OAuth 的 access token 沒有這個資訊，所以需要 OIDC {討論結論} (§3)
- OIDC 流程與 OAuth 幾乎相同，只差兩處：請求多加 scope `openid`，回應除 access token 外多發一個 ID token {討論結論} (§3)
- 在 OIDC 中 access token 與 ID token 在同一次流程一起發 {討論結論} (§3)
- ID token 帶使用者身分欄位，例如 `sub`（使用者唯一編號）、`name`、`email` {示意} (§3)
- 對照：access token → 授權（OAuth，可以做什麼）；ID token → 身分（OIDC，你是誰）{討論結論} (§3)

### §4 Keycloak
- 公司內部情境中 Keycloak 扮演 Google 的角色：提供登入頁、發 access token + ID token，App 的 API 對應 Google 相簿 API {討論結論} (§4)
- 登入流程：前端把使用者導到 Keycloak → 使用者在 Keycloak 輸入帳密 → Keycloak 發 ID token 與 access token 給 App → App 帶 access token 呼叫 API，API 檢查 token 決定放行與否 {示意} (§4 Wang 登入例子)
- SSO 的機制：使用者開第二個 App 時，Keycloak 發現他已登入就直接發 token，不需再輸入密碼 {討論結論} (§4)
- Keycloak 負責三件事：管帳號密碼（App 不用自己存密碼）、照 OAuth/OIDC 發 token、記得使用者已登入 {討論結論} (§4)
- 接上 Keycloak 後，App 只需做一件事：檢查 token 是不是真的 {討論結論} (§4)

### §5 常見混淆
- 「OAuth 就是 SSO」是錯的：OAuth 是規則，SSO 是目標 {討論結論} (§5)
- 「OAuth 負責登入」是錯的：OAuth 只管授權，登入是 OIDC {討論結論} (§5)
- 「Keycloak 就是 OAuth」是錯的：Keycloak 是照 OAuth/OIDC 規則實作的服務 {討論結論} (§5)

### §6 下一步
- 本文刻意不展開 JWT；下一層是 JWT 內部結構，以及 App 如何確認 token 由 Keycloak 簽發、未被偽造 {討論結論} (§6)

## 變更
- （首次產生）

## 候選連結
- wiki：gateway-authn-service-authz（Gateway 驗 Keycloak 簽的 JWT = Authentication，後端只做 Authorization；本文的「App 只需檢查 token」與 access token / ID token 之分可補背景）
- wiki：single-source-of-truth（Keycloak 是帳號密碼的唯一存放處，App 不自存密碼）、single-writer
- system-design note：trino-gateway-oidc-watermark-pattern（Keycloak + JWT + FastAPI Gateway 的實際應用）、onprem-to-gcp-traffic-flow-dns-proxy-gateway-mesh-pattern
- ai-new-tech 可能對應：MCP server 的 OAuth 授權（agent 代表使用者呼叫工具＝OAuth 的「代表你做什麼」）；dreaming-x-web-content-acquisition（縮小權限、不把密碼交給 agent）；progressive-disclosure（本文自稱第 1 層、JWT 為下一層的分層學習）

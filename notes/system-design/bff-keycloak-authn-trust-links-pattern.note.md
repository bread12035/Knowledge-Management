---
raw: raw/system-design/bff-keycloak-authn-trust-links-pattern.md
raw_sha256: b7b3272d688595bfeedec281332b3e93a9564b745841d70fd0972c6173440334
source: system-design
title: BFF + Keycloak 的 AuthN 設計：Browser – BFF – Keycloak – DB
generated: 2026-11-29
---
# BFF + Keycloak 的 AuthN 設計：Browser – BFF – Keycloak – DB（note）

## 一句話
BFF 當 OAuth confidential client 跑 Authorization Code + PKCE，把 token 與祕密留在後端、瀏覽器只拿 HttpOnly 參考 cookie；Browser–BFF、BFF–Keycloak、BFF/後端–DB 三段連線各用不同的信任方法，每一層都不盲目相信上一層。

## 主張
證據標記對照：原文是學習筆記，沒有證據標記，一律標 {討論結論}；例子值（`s1`、`v1`、`c1`、`sid=abc`、`u-1024`）是教學示意。

### §1 簽章不是加密
- Keycloak 的私鑰不會離開 Keycloak；BFF 不需要也拿不到私鑰 {討論結論} (§1)
- Hash 是單向的，不能解回原文；Keycloak 對 token 做的是 sign，不是 encrypt {討論結論} (§1)
- RS256：Keycloak 對 token 做 SHA256 再用私鑰簽章，BFF 從 Keycloak 的 JWKS endpoint 取公鑰驗簽章，公鑰不是祕密 {討論結論} (§1)
- SHA256 在流程中出現兩處：RS256 簽章，以及 PKCE 的 `code_challenge = SHA256(code_verifier)` {討論結論} (§1)
- BFF 與 Keycloak 之間真正共享的祕密是 `client_secret`，用來證明「我是這個 App」 {討論結論} (§1)

### §2 角色對照
- 這個流程就是 OAuth 2.0 的 Authorization Code flow with PKCE {討論結論} (§2)
- Resource Owner 是使用者，Client 是 BFF（confidential client，持有 `client_secret`），Authorization Server 是 Keycloak，Resource Server 是後端 API；Client 是 BFF 而不是瀏覽器 {討論結論} (§2)
- `state`、`code`、用 `code` 換 token、PKCE 屬於 OAuth 2.0；`openid` scope 與 ID token 屬於 OIDC；BFF 發給瀏覽器的 cookie 與 session 是 BFF 自己的設計，不屬於 OAuth {討論結論} (§2)

### §3 流程
- Step 1：BFF 產生 `state` 與 `code_verifier` 存在自己的 session，給瀏覽器暫時 cookie，再把瀏覽器導向 Keycloak 並附 `state` 與 `code_challenge` {討論結論} (§3 Step 1)
- 暫時 cookie 讓 BFF 在 callback 時知道該取出哪個使用者的 `state` 與 `code_verifier` {討論結論} (§3 Step 1)
- Step 2：密碼只在瀏覽器與 Keycloak 之間輸入，BFF 不在場，因此不可能洩漏密碼 {討論結論} (§3 Step 2)
- Step 3：Keycloak 導回 `/callback?code=...&state=...`；`code` 一次性、很快過期、單獨沒用；BFF 要確認 `state` 是自己發出的，防止被硬塞非自己發起的登入 {討論結論} (§3 Step 3)
- Step 4：BFF 經後通道（不經瀏覽器）送 `code`、`code_verifier`、`client_secret` 給 Keycloak；Keycloak 檢查 `SHA256(code_verifier)` 等於先前的 `challenge` 且 `client_secret` 正確，才回傳 ID token、access token、refresh token {討論結論} (§3 Step 4)
- Step 5：BFF 用公鑰驗簽章，再檢查 `iss`、`aud`、`exp` {討論結論} (§3 Step 5)
- Step 6：token 存在 BFF 的 session，瀏覽器只拿 HttpOnly 的 `sid` cookie；瀏覽器被 XSS 時偷不到 token，這是 BFF 設計存在的主要理由 {討論結論} (§3 Step 6)
- 登入成功後應換發新的 `sid`，避免 session fixation（攻擊者預先塞給受害者一個已知 session id） {討論結論} (§3 Step 6)
- 之後的請求：瀏覽器帶 cookie → BFF 查 session → BFF 把 access token 放進 Bearer header 呼叫後端 {討論結論} (§3)

### §4 誰看得到什麼
- `code_verifier`、`client_secret`、token 從不經過瀏覽器；`state`、`code_challenge`、`code` 會出現在網址與歷史紀錄 {討論結論} (§4)
- 瀏覽器裡有兩個 cookie：BFF 的 `sid`（Keycloak 不知道）與 Keycloak 自己的登入 cookie（BFF 不知道，用來做 SSO，第二個 App 不用再輸入密碼） {討論結論} (§4)
- 設計目標不是讓瀏覽器完全沒有記錄，而是讓留在瀏覽器的東西被看到也不能拿來冒充使用者 {討論結論} (§4)

### §5 雙方互相確認身分
- Keycloak 用 `client_secret` 確認 BFF 是這個 App，用 PKCE（`code_verifier` 對 `challenge`）確認換貨者就是發起登入的那一方 {討論結論} (§5)
- `code` 是登入成功的憑據，不是確認身分的比對方法 {討論結論} (§5)
- BFF 用簽章加公鑰確認 token 真的是 Keycloak 發的 {討論結論} (§5)

### §6 三段連線
- Browser–BFF：BFF 只問 `sid` 對應的 session 裡有沒有已驗證身分；有就當成該使用者處理，沒有就回 302 開始登入；瀏覽器出示參考編號，身分資料在 BFF 手上 {討論結論} (§6 ①)
- BFF–Keycloak：瀏覽器看得到的 `state`、`challenge`、`code` 不足以換 token，因為還需要從不經過瀏覽器的 `code_verifier` 與 `client_secret` {討論結論} (§6 ②)
- 竄改或自造的 token 用公鑰一驗就失敗，因為簽章來自不離開 Keycloak 的私鑰 {討論結論} (§6 ②)
- BFF/後端–DB：DB 不再問 Keycloak；後端把已驗證的 user id 在交易內設定，RLS 用這個 id 過濾資料列 {討論結論} (§6 ③)
- DB 層的信任建立在「只有後端能連 DB」，必須做網路隔離與獨立 DB 帳號，否則直連 DB 的人能自稱任何使用者 {討論結論} (§6 ③)

### §7 設計原則
- AuthN 原則 1：祕密只放在能保守祕密的一方；token、`client_secret`、`code_verifier` 只在 BFF 與 Keycloak {討論結論} (§7)
- AuthN 原則 2：經過瀏覽器的東西一律當成會被看到，只放被看到也沒用的值（`state`、`challenge`、`code`） {討論結論} (§7)
- AuthN 原則 3：一個檢查只回答一個問題 {討論結論} (§7)
- AuthN 原則 4：雙方互相驗證，不盲目信任 {討論結論} (§7)
- AuthN 原則 5：密碼只交給身分服務 {討論結論} (§7)
- AuthN 原則 6：瀏覽器只拿參考編號、不拿憑證，cookie 設成 HttpOnly {討論結論} (§7)
- AuthN 原則 7：簽章不是加密；私鑰只留在簽章者，驗證者用公鑰 {討論結論} (§7)
- AuthZ 原則 8：多層檢查——BFF 做粗粒度（角色能打哪些 API），後端再檢查一次，DB 用 RLS 管到每一列 {討論結論} (§7)
- AuthZ 原則 9：身分一路帶到 DB，用使用者自己的身分查 DB 而非共用帳號，RLS 才有意義 {討論結論} (§7)
- MCP 原則 10：MCP server 只驗 token、不發 token，它是 OAuth 2.1 resource server {討論結論} (§7)
- MCP 原則 11：token 只屬於一個 server，要檢查 `aud`，不接受給別的服務的 token {討論結論} (§7)
- MCP 原則 12：不把使用者的 token 原封不動轉給下游，下游需要時用 token exchange 換新的 {討論結論} (§7)
- 總結：把祕密留在後端，每個檢查各管一件事，每一層都不盲目相信上一層 {討論結論} (§7)

### §8 投射到 MCP server
- 對應關係：BFF ↔ Host app 裡的 MCP client，後端 API ↔ MCP server，role → API 權限 ↔ scope/role → tool 權限，DB RLS 完全相同；真正的瀏覽器只在登入時打開一次 {討論結論} (§8)
- client 不帶 token 呼叫 MCP server 時，server 回 401，header 指向 Protected Resource Metadata 網址（RFC 9728），client 由此得知 Keycloak 位置 {討論結論} (§8 Step 1–2)
- client 與 Keycloak 跑 Authorization Code + PKCE，並帶 `resource` 參數（RFC 8707）讓 token 只對該 MCP server 有效 {討論結論} (§8 Step 3)
- MCP server 每次 tool call 都驗簽章、`iss`、`aud`、`exp`，檢查 tool 需要的 scope/role，再用使用者身分查 DB（RLS 再擋一層） {討論結論} (§8 Step 4)
- 與 Web 設計的差別：中間沒有 BFF cookie，MCP server 自己就是那道門；要檢查 `aud`；不原封不動轉發使用者 token {討論結論} (§8)

### §9 常見混淆
- 簽章只證明來源與完整性，token 內容本身仍可被讀取 {討論結論} (§9)
- PKCE 的 `code_verifier` 證明「同一方」，不是 BFF 的身分；BFF 的身分靠 `client_secret` {討論結論} (§9)
- AuthZ 只在 BFF 做不夠，後端與 DB 也要各自檢查 {討論結論} (§9)
- 公鑰驗的是用私鑰做出的簽章，不是驗私鑰本身；私鑰從頭到尾不出現 {討論結論} (§9)

### §10 簽章 vs PKCE
- 簽章：Keycloak 把 token 內容 SHA256 成指紋再用私鑰處理成簽章；驗證者自己重算指紋並用公鑰還原簽章比對，證明「誰做的、沒被改」 {討論結論} (§10)
- PKCE：client 先給 `challenge = SHA256(code_verifier)`，換 token 時才給 `code_verifier`，Keycloak 重算比對，證明「同一方先承諾、後揭露」 {討論結論} (§10)
- 簽章用一對長期金鑰、任何有公鑰者都能驗；PKCE 沒有金鑰、每次登入隨機產生用完就丟、只有收到 `challenge` 的 Keycloak 能驗 {討論結論} (§10)
- 只用 hash 不夠防竄改：SHA256 沒有金鑰、任何人都能算，攻擊者改內容後可重算指紋；簽章多出只有私鑰持有者做得到的一步 {討論結論} (§10)
- PKCE 不需要金鑰，因為它靠順序（先給指紋、後給原值）與 SHA256 無法反推 {討論結論} (§10)

### §11 下一步
- 下一層是 JWT 與 JWKS：token 欄位、`iss`/`aud`/`exp` 各檢查什麼、公鑰驗簽實作；本文不展開 {討論結論} (§11)

## 變更
- （首次產生）

## 候選連結
- wiki：gateway-authn-service-authz（Gateway 集中 AuthN、後端只做 AuthZ；本文的多層 AuthZ 與「不信任自稱來源」）、web-content-acquisition（不可信輸入）、pass-by-reference（瀏覽器只拿參考編號 `sid`，憑證留在後端）、single-source-of-truth
- system-design raw：oauth-oidc-keycloak-sso-concepts（第 1 層前置）、mcp-authn-architecture-and-server-build-pattern（MCP 完整版）、trino-gateway-oidc-watermark-pattern（FastAPI Gateway 驗 JWT、realm 與演算法白名單）
- ai-new-tech 概念：MCP authorization（OAuth 2.1 resource server、RFC 9728 Protected Resource Metadata、RFC 8707 resource indicator）、agent 權限最小化與爆炸半徑（dreaming-x-web-content-acquisition）、tool 層級的 scope 權限

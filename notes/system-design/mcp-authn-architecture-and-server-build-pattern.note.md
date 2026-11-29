---
raw: raw/system-design/mcp-authn-architecture-and-server-build-pattern.md
raw_sha256: c82fb07a33ad786eaa8b7b3553bf71eb5e2662a4e44386cfe9b49c82f602088e
source: system-design
title: MCP 的 AuthN 與 server 設計：Claude Code – MCP client – MCP server – Keycloak – backend – DB
generated: 2026-11-29
---
# MCP 的 AuthN 與 server 設計：Claude Code – MCP client – MCP server – Keycloak – backend – DB（note）

## 一句話
把 Web 版 Browser–BFF–Keycloak–DB 的 AuthN 原則投射到 MCP：MCP client 像 BFF 保管 token，MCP server 是 resource server 用 Keycloak 公鑰驗 token，不可信的一方從瀏覽器換成 LLM，所以每一層都重新檢查，身分一路帶到 DB 的 RLS；並給出從現有 backend 做出薄 MCP server 的步驟。

## 主張
證據標記對照：原文沒有逐條標記。原文末列出 MCP Authorization 規格與 MCP Python SDK 授權文件為來源；明寫為「規格要求」或 SDK 行為的條目標 {官方文件}，其餘（角色對照、設計原則、建議做法）標 {討論結論}。原文標明「細節依版本確認」的 Keycloak 設定照原樣保留此限制。

### §1 MCP protocol 管哪一段
- MCP protocol 只管 MCP client ↔ MCP server 這一段，訊息是 JSON-RPC 2.0，傳輸用 stdio 或 Streamable HTTP {官方文件} (§1)
- 常用 MCP 方法：`tools/list`、`tools/call`、`resources/read`、`prompts/get` {官方文件} (§1)
- Host app 內部（UI + LLM ↔ MCP client）、MCP client ↔ Keycloak（OAuth 2.1 / OIDC）、MCP server → backend（函式呼叫或 HTTP API）、backend → DB 都不是 MCP 訊息 {討論結論} (§1)
- MCP 授權是選用的，只存在於 HTTP 傳輸（授權資訊在 HTTP header）；stdio 傳輸不走規格的授權流程，改從環境變數取得憑證 {官方文件} (§1、§9)

### §2 角色對照：Web 設計 → MCP 設計
- Claude Code 是 Host app，把使用者介面（UI + LLM）與持有 token 的 MCP client 放在同一個 app {討論結論} (§2)
- MCP client 對應 BFF：跑 OAuth 流程、保管 token、每個請求加上 token {討論結論} (§2)
- MCP server 對應後端 API（前門），是 resource server：驗 token、查每個 tool 的權限 {討論結論} (§2)
- 真正的網頁瀏覽器只在登入時打開一次，用來輸入密碼與按同意 {討論結論} (§2、§9)
- LLM 是 Web 設計沒有的角色：決定呼叫哪個 tool，但看不到 token {討論結論} (§2)
- Web 把 Browser 與 BFF 分開是因為瀏覽器不可信（XSS）；MCP 的 Host app 裝在使用者電腦上，所以介面與 token 保管可在同一 app {討論結論} (§2)
- MCP 中不可信的一方從瀏覽器換成 LLM（可能被 prompt injection）；原則不變：祕密不給不可信的一方，它做的每件事都由下一層重新檢查 {討論結論} (§2)

### §3–4 架構與每一步
- 登入只做一次：① client 不帶 token 呼叫 server 收到 401 與 metadata 網址；② client 讀 Keycloak 設定並登記身分；③ 使用者經瀏覽器在 Keycloak 輸入密碼、同意，請求帶 PKCE `challenge` 與 `resource`；④ client 用 `code` + verifier 換到只給該 MCP server 的 token {討論結論} (§4)
- MCP server 與 backend 事先向 Keycloak 取公鑰並快取，之後驗簽章不必每次問 Keycloak {討論結論} (§3、§4)
- 每次呼叫：LLM 決定 tool，client 加 Bearer token，token 不進 LLM {討論結論} (§4 步驟 5)
- MCP server 驗簽章、`aud`、`exp`、scope，確認 token 真實、是給自己的、能用這個 tool {討論結論} (§4 步驟 6)
- MCP server 用 token exchange 向 Keycloak 換一個給 backend 的下游 token，不轉發原 token；這是 Web 版 BFF 直接轉發 Bearer 所沒有的一步 {討論結論} (§4 步驟 7)
- backend 收到下游 token 後自己再驗簽章、`aud`、權限，每一層都不盲目相信上一層 {討論結論} (§4 步驟 8)
- backend 在交易內設定 user id，DB 用 RLS 過濾資料列，作為最後一道防線 {討論結論} (§4 步驟 9)
- tool 結果經 client 回到 LLM，LLM 只看到結果、看不到 token {討論結論} (§4 步驟 10)
- MCP server 與 backend 放在同一程式時沒有步驟 7、8：驗一次 token、直接呼叫函式、把 user id 帶進 DB {討論結論} (§4)

### §5 為什麼 MCP server 需要公鑰
- 驗簽章用的公鑰屬於 Keycloak，MCP server 只是拿來用 {討論結論} (§5、§9)
- 規則：誰收到別人送來的 token，誰就要驗 {討論結論} (§5)
- MCP client 的 token 是自己經 HTTPS 後通道向 Keycloak 換來的，通常當不透明憑證，不一定需要驗簽章 {討論結論} (§5、§9)
- MCP server 收到的是任何人都能送的 HTTP 請求，必須驗；所以它對應後端而不是 BFF {討論結論} (§5)
- 公鑰驗證擋住四種攻擊：自編 token（無私鑰，簽章不過）、改 roles 成 admin（簽章對不上）、拿發給別的服務的真 token（`aud` 不符）、拿過期 token（`exp` 失敗） {討論結論} (§5)
- 本機用公鑰驗簽章，不用每個請求問 Keycloak，server 上也不用存祕密 {討論結論} (§5)

### §6 與 Web 設計的三個差別與規格要求
- MCP 沒有 cookie，每個請求都帶 token、都重新驗 {討論結論} (§6)
- 規格要求 token 放在 `Authorization: Bearer` header，不能放在網址 {官方文件} (§6)
- 規格不允許 MCP server 接受或轉發發給別人的 token；需要下游 token 時另外向 Keycloak 換 {官方文件} (§6)
- Keycloak 的 token exchange 要開啟並設定，細節依版本確認 {討論結論} (§6)
- 因為不可信的一方是 LLM，MCP server、backend、DB 的檢查都不能省 {討論結論} (§6)
- MCP server 必須實作 Protected Resource Metadata（RFC 9728），client 靠它找到 Authorization Server {官方文件} (§6)
- client 必須在授權請求與 token 請求都帶 `resource` 參數（RFC 8707），指出 token 給哪個 MCP server {官方文件} (§6)
- server 必須檢查 token 的 `aud` 是自己 {官方文件} (§6)
- 驗證失敗回 401；權限不足回 403 並附 `insufficient_scope` 與所需 scope，讓 client 重新授權 {官方文件} (§6)
- client 登記方式：Client ID Metadata Documents（建議）、預先註冊、Dynamic Client Registration（已列為過時） {官方文件} (§6)
- client 在授權回應時要比對 `iss`（RFC 9207），確認 code 沒被送錯地方 {官方文件} (§6)

### §7 從現有 backend 做出 MCP server
- MCP server 是現有 backend 上一層薄轉接，業務邏輯留在 backend {討論結論} (§7)
- 位置二選一：放在 backend 同一程式（直接呼叫函式、不需 token exchange，建議先用）或另開服務呼叫 backend API（完整版，含 token exchange） {討論結論} (§7 Step 1)
- Python 安裝 `pip install "mcp[cli]"` 並用 FastMCP，這是穩定的 v1 寫法；開發中的 v2 把 `FastMCP` 改名為 `MCPServer` {官方文件} (§7 Step 2)
- 用 `@mcp.tool()` 包 backend 函式，docstring 就是 tool 說明；LLM 靠說明決定是否呼叫，所以要寫做什麼、何時用、參數意思、回傳什麼 {官方文件} (§7 Step 3)
- tool 數量要少、回傳資料要小，不直接開放原始 SQL {討論結論} (§7 Step 3)
- stdio 用於本機單一使用者（host 把 server 當子行程啟動）；多使用者、遠端用 Streamable HTTP：`mcp.run(transport="streamable-http")` {官方文件} (§7 Step 4)
- 授權只有 HTTP 需要；SDK 不規定有效 token 的樣子，要自己實作 `TokenVerifier`：用 Keycloak 公鑰驗簽章、檢查 `iss`、`aud`、`exp`，失敗回傳 `None` {官方文件} (§7 Step 5)
- SDK 依 `AuthSettings`（`issuer_url`、`resource_server_url`、`required_scopes`）自動提供 `/.well-known/oauth-protected-resource/...` metadata 路徑，並在沒有 token 時回 401 與 `WWW-Authenticate` {官方文件} (§7 Step 5、程式骨架)
- 每個 tool 內從驗證過的 token（`get_access_token()`）取出 `sub` 當 user id，檢查該 tool 需要的 scope，再把 id 帶進 backend 與 DB（RLS） {討論結論} (§7 Step 6)
- 先用 MCP Inspector 測 tool 清單與呼叫，再用 `claude mcp add --transport http <名稱> <網址>` 加進 Claude Code {官方文件} (§7 Step 7)
- Keycloak 側要設定（細節依版本確認）：讓 access token 的 `aud` 是 MCP server 網址（常用 audience mapper）、依 tool 類別定義 scope（例 `orders:read`）、讓 MCP client 能登記（例：預先註冊 client 與 redirect URI） {討論結論} (§7)

### §8 設計原則（MCP）
- 授權由 server 強制、不靠 prompt；LLM 說「使用者允許我做」不算數，每個 tool 對應所需 scope 由 server 檢查 {討論結論} (§8-1)
- token 不進 LLM 的對話內容；client 保管 token，LLM 只決定呼叫哪個 tool {討論結論} (§8-2)
- server 不轉發收到的 token，需要下游 token 時向 Keycloak 換新的 {討論結論} (§8-3)
- MCP server 只驗 token，不發 token {討論結論} (§8-4)
- token 只屬於一個 server，靠檢查 `aud` 保證 {討論結論} (§8-5)
- MCP server 做成薄轉接層，邏輯留在 backend {討論結論} (§8-6)
- tool 少而清楚，說明是寫給 LLM 讀的 {討論結論} (§8-7)
- 身分一路帶到 DB，用 RLS 做最後一道防線 {討論結論} (§8-8)

### §9 常見混淆
- 「MCP protocol 包含登入流程」不對：登入是 OAuth / OIDC，MCP 只規定要用它 {討論結論} (§9)
- 「Claude Code 就是瀏覽器」只對一半：它同時是介面與 MCP client，真正的瀏覽器只在登入時打開 {討論結論} (§9)

### §10 範圍與下一步
- 本文是第 3 層學習筆記，接續 Browser–BFF–Keycloak–DB 的第 2 層（`bff-keycloak-authn-trust-links-pattern.md`）；AuthZ（scope 如何對應每個 tool、token exchange 後 backend 依使用者決定權限、RLS 怎麼接）留到下一層 {討論結論} (前言、§10)

## 變更
- （首次產生）

## 候選連結
- wiki：gateway-authn-service-authz（Gateway 集中 AuthN、後端做 AuthZ；本文改為每層都驗）、dreaming-x-web-content-acquisition（LLM 讀不受控文字、當資料不當指示、縮小權限）、deterministic-over-llm（授權由 server 程式強制、不靠 LLM 判斷）、single-source-of-truth（Keycloak 是唯一發 token 者）、pass-by-reference（token 不進 context，只傳結果）
- system-design：trino-gateway-oidc-watermark-pattern（Keycloak JWT、Gateway 驗簽、MCP 消費者）、onprem-to-gcp-traffic-flow-dns-proxy-gateway-mesh-pattern；前一層的 bff-keycloak-authn-trust-links-pattern、oauth-oidc-keycloak-sso-concepts（同批新 note）
- ai-new-tech 對應概念：prompt injection 與不可信輸入（guide 8.8）、agent 的 tool 設計（tool 少、說明寫給 LLM、回傳小）、progressive-disclosure（tool 說明作為 LLM 的入口）、agent-harness-design（權限與爆炸半徑由 harness 而非 prompt 控制）

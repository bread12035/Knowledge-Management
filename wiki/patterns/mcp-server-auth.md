---
id: mcp-server-auth
title: MCP server 的驗證與授權（MCP server auth）
type: pattern
summary: MCP server 是 OAuth resource server：只驗 token 不發 token、檢查 aud、不轉發使用者 token；不可信的一方是 LLM，所以授權由 server 強制、token 不進 LLM、每一層都再檢查
domains: [system-design]
sources: [raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#1, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#2, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#4, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#5, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#6, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#7, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#8, raw/system-design/bff-keycloak-authn-trust-links-pattern.md#8, raw/system-design/authn-authz-every-layer-verifies-decision.md#2]
evidence: [官方文件, 討論結論, 使用者決定]
related: [identity-and-access, bff-token-handler, oauth-oidc, gateway-authn-service-authz, deterministic-over-llm, dreaming-x-web-content-acquisition, every-layer-authn-authz, ontology-guided-query-x-mcp-server-auth, interface-protocols]
status: active
created: 2026-11-29
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# MCP server 的驗證與授權（MCP server auth）

> MCP server 是 OAuth resource server：只驗 token 不發 token、檢查 aud、不轉發使用者 token；不可信的一方是 LLM，所以授權由 server 強制、token 不進 LLM、每一層都再檢查

## 重點
- MCP protocol 只管 client ↔ server（JSON-RPC 2.0，stdio 或 Streamable HTTP）；登入是 OAuth / OIDC，MCP 只規定要用它。授權只在 HTTP 傳輸，stdio 從環境變數取憑證 {官方文件}
- 角色對照：MCP client ≈ BFF（跑 OAuth、保管 token），MCP server ≈ 後端 API（resource server），真正的瀏覽器只在登入時開一次 {討論結論}
- 不可信的一方從瀏覽器換成 LLM（可能被 prompt injection）：LLM 只決定呼叫哪個 tool，看不到 token；授權由 server 檢查 scope，LLM 說「使用者允許」不算數 {討論結論}
- 規則：誰收到別人送來的 token 誰就要驗。MCP server 每次 tool call 都驗簽章、`iss`、`aud`、`exp` 與 tool 需要的 scope {討論結論}
- 規格要求：實作 Protected Resource Metadata（RFC 9728）；client 帶 `resource` 參數（RFC 8707）讓 token 只對這個 server 有效；server 檢查 `aud`；不接受、不轉發發給別人的 token，下游需要時用 token exchange 換新的 {官方文件}
- MCP server 做成現有 backend 上的薄轉接層，業務邏輯留在 backend；tool 少而清楚、回傳資料小、不開放原始 SQL {討論結論}

## 細節
- 公鑰驗證擋四種攻擊：自編 token、改 roles 成 admin、拿發給別的服務的真 token（`aud` 不符）、過期 token（`exp`）{討論結論}
- 驗證失敗回 401（header 指向 metadata 網址）；權限不足回 403 附 `insufficient_scope` 與所需 scope {官方文件}
- Client 登記：Client ID Metadata Documents（建議）、預先註冊、Dynamic Client Registration（已列為過時）；client 要比對授權回應的 `iss`（RFC 9207）{官方文件}
- 放在 backend 同一程式時：驗一次 token、直接呼叫函式、把 user id 帶進 DB，不需要 token exchange；分開部署時 backend 要自己再驗下游 token {討論結論}
- Python：`pip install "mcp[cli]"` 用 FastMCP（v1；開發中的 v2 改名 `MCPServer`）；`@mcp.tool()` 的 docstring 就是給 LLM 讀的說明；HTTP 用 `mcp.run(transport="streamable-http")`；自己實作 `TokenVerifier`，`AuthSettings` 自動提供 `/.well-known/oauth-protected-resource/...` {官方文件}
- 測試：先用 MCP Inspector，再 `claude mcp add --transport http <名稱> <網址>` {官方文件}
- Keycloak 側（細節依版本確認）：audience mapper 讓 `aud` 是 MCP server 網址、依 tool 類別定 scope（例 `orders:read`）、開啟 token exchange {討論結論}

## 在設計中怎麼用
- 什麼情況用：讓 agent 透過 MCP 存取需要使用者身分的資料。
- 怎麼用：
  1. 先把 MCP server 放在 backend 同一程式，只包少數 tool。
  2. 每個 tool 寫明需要的 scope，由 server 檢查。
  3. 從驗證過的 token 取 `sub` 當 user id，一路帶到 DB 的 RLS。
  4. Token 只在 client 與 server 之間，不放進對話內容。
- 代價：Keycloak 要設定 audience、scope、token exchange；分開部署時每一層都要驗。

## 未解與衝突
- 原文的下一步是 AuthZ 細節：scope 怎麼對應每個 tool、token exchange 後 backend 依使用者決定權限、RLS 怎麼接 {討論結論}
- 「每一層都再驗」已在 2026-12-02 由使用者決定採用，取代 [[gateway-authn-service-authz]] 原本的「後面不必重驗」（[[every-layer-authn-authz]]）。

## 相關
- [[identity-and-access]]：主題總覽
- [[bff-token-handler]]：Web 版的同一套原則
- [[oauth-oidc]]：協定基本概念
- [[gateway-authn-service-authz]]：集中驗證的另一種做法
- [[deterministic-over-llm]]：授權由程式決定，不交給 LLM
- [[dreaming-x-web-content-acquisition]]：跨領域：LLM 讀不可信文字時縮小權限
- [[every-layer-authn-authz]]：採用本設計的使用者決定
- [[ontology-guided-query-x-mcp-server-auth]]：跨領域：Palantir 的受限工具
- [[interface-protocols]]：MCP 與 OpenAPI、GraphQL、A2A 的分工

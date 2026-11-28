---
source_project: system design & code style
source_file: claude/mcp-authn-architecture-and-server-build-pattern.md
title: MCP 的 AuthN 與 server 設計：Claude Code – MCP client – MCP server – Keycloak – backend – DB
first_exported: 2026-11-29
updated: 2026-11-29
---
# MCP 的 AuthN 與 server 設計：Claude Code – MCP client – MCP server – Keycloak – backend – DB

> 學習筆記（第 3 層）。接續 `bff-keycloak-authn-trust-links-pattern.md`（第 2 層：Browser – BFF – Keycloak – DB）。
> 這份把同一套原則投射到 MCP，並寫出「從現有 backend 做出 MCP server」的步驟。
> AuthZ（scope 怎麼對應到每個 tool）是下一層，這裡不展開。

## 1. MCP protocol 管哪一段

MCP protocol 只管 **MCP client ↔ MCP server** 這一段。訊息格式是 JSON-RPC 2.0，用 stdio 或 Streamable HTTP 傳送。常用方法有 `tools/list`、`tools/call`、`resources/read`、`prompts/get`。

其他連線都不是 MCP：

| 連線 | 用什麼 |
|---|---|
| UI + LLM ↔ MCP client | Host app 內部，不是 MCP |
| MCP client ↔ MCP server | **MCP**（JSON-RPC） |
| MCP client ↔ Keycloak | OAuth 2.1 / OIDC（MCP 規格規定要這樣登入，但這不是 MCP 訊息） |
| MCP server → backend | 自己決定：函式呼叫或一般 HTTP API |
| backend → DB | DB 自己的協定 |

授權只存在於 HTTP 傳輸上，因為授權資訊放在 HTTP header。MCP 的授權是選用的：HTTP 傳輸的實作建議遵守規格，stdio 傳輸不遵守，改從環境變數取得憑證。

## 2. 角色對照：Web 設計 → MCP 設計

Claude Code 是 Host app。它把「使用者介面」和「持有 token 的程式」放在同一個 app 裡。

| Web 設計 | MCP 設計 | 說明 |
|---|---|---|
| Browser 的介面部分 | Claude Code 的介面（UI + LLM） | 使用者看到、操作的畫面 |
| BFF | MCP client（在 Claude Code 裡） | 跑 OAuth 流程、保管 token、每個請求加上 token |
| 登入頁所在的瀏覽器 | 真正的網頁瀏覽器，只在登入時打開一次 | 輸入密碼、按同意 |
| 後端 API（前門） | MCP server | resource server：驗 token、查每個 tool 的權限 |
| backend | backend | 同 Web |
| DB | DB | 同 Web，用 RLS |
| Keycloak | Keycloak | 不變 |
| （沒有） | LLM | 決定要呼叫哪個 tool；看不到 token |

重點：Web 設計把 Browser 和 BFF 分開，因為瀏覽器不可信（XSS）。MCP 的 Host app 裝在使用者自己的電腦上，介面和 token 保管可以在同一個 app 裡。**不可信的一方從瀏覽器換成了 LLM**（可能被 prompt injection）。原則沒變：祕密不給不可信的一方，不可信的一方做的每件事都由下一層重新檢查。

## 3. 架構圖

```
┌─ Claude Code（Host app）──────────────────┐
│  UI + LLM ──▶ MCP client (e.g. BFF)        │ ──①–④ 登入 (PKCE + resource)──▶ Keycloak
└───────────────────┬────────────────────────┘                                    │
                    │ ⑤ Bearer token（每個請求）                                   │ ⑥⑦ 取公鑰 /
                    ▼                                                              │    token exchange
             MCP server (e.g. API gateway) ◀───────────────────────────────────────┤
                    │ ⑧ 下游 token                                                  │ ⑧ 取公鑰
                    ▼                                                              │
                 backend ◀─────────────────────────────────────────────────────────┘
                    │ ⑨ user id + RLS
                    ▼
                   DB
```

實線是每次請求的路徑。連到 Keycloak 的線只在需要時使用：登入（①–④）、取公鑰（⑥、⑧，取一次後快取）、換下游 token（⑦）。

## 4. 每一步的任務與目的

登入階段（只做一次）：

| 步驟 | 誰 → 誰 | 做什麼 | 目的 | 類比 |
|---|---|---|---|---|
| 1 | MCP client → MCP server | 不帶 token 呼叫，收到 401 和 metadata 網址 | 讓 client 知道要登入、去哪找 Keycloak | (e.g. BFF) 發現沒有 session，開始登入 |
| 2 | MCP client → Keycloak | 讀 Keycloak 的設定，登記 client 身分 | 讓 Keycloak 認得這個 client | (e.g. BFF) 的 `client_id` 設定 |
| 3 | 使用者 ↔ Keycloak（經瀏覽器） | 輸入密碼、按同意；帶 PKCE `challenge` 與 `resource` | 確認人是誰、取得同意、指定 token 給哪個 server | (e.g. Browser) 的 Step 1–3 |
| 4 | MCP client → Keycloak | 用 `code` + `v1` 換 token，對象是 MCP server | 拿到只屬於這個 server 的 token | (e.g. BFF) 的 Step 4 |

每次呼叫：

| 步驟 | 誰 → 誰 | 做什麼 | 目的 | 類比 |
|---|---|---|---|---|
| 0（事前） | MCP server、backend → Keycloak | 取得公鑰並快取 | 之後驗簽章不必每次問 Keycloak | (e.g. BFF) 取公鑰 |
| 5 | LLM → MCP client → MCP server | LLM 決定 tool；client 加上 Bearer token | 帶上身分；token 不進 LLM | (e.g. BFF) 把 cookie 換成 Bearer |
| 6 | MCP server | 驗簽章、`aud`、`exp`、scope | 確認 token 是真的、是給我的、能用這個 tool | (e.g. BFF) 的 Step 5 + 粗粒度 AuthZ |
| 7 | MCP server → Keycloak | token exchange：換一個給 backend 的 token | 不轉發原 token；backend 只收發給自己的 token | Web 版 BFF 直接轉發 Bearer，這是多出的一步 |
| 8 | MCP server → backend | 帶下游 token；backend 自己驗簽章、`aud`、權限 | 每一層都不盲目相信上一層 | (e.g. backend) 再檢查一次 |
| 9 | backend → DB | 交易內設定 user id；RLS 過濾資料列 | 最後一道防線 | (e.g. DB RLS) |
| 10 | 結果 → MCP client → LLM | 回傳 tool 結果 | LLM 只看到結果，看不到 token | — |

如果 MCP server 和 backend 放在同一個程式裡，就沒有步驟 7 和 8：驗一次 token，直接呼叫函式，並把 user id 帶進 DB。

## 5. 為什麼 MCP server 需要公鑰

這把公鑰是 **Keycloak 的**，MCP server 只是拿來使用。

誰收到「別人送來的 token」，誰就要驗：

| | 拿到 token 的路 | 來源可信嗎 | 要驗簽章嗎 |
|---|---|---|---|
| MCP client（做 BFF 的工作） | 直接向 Keycloak 換，走 HTTPS 後通道 | 可信，是它自己剛去拿的 | 不一定需要，通常把 token 當不透明的憑證 |
| MCP server（resource server） | 別人送來的 HTTP 請求 | 不可信，任何人都能送 | 必須驗 |

BFF 的工作是拿 token 和保管 token。驗 token 是 resource server 的工作。所以 MCP server 的角色對應「後端」，不是 BFF。

沒有公鑰驗證時，下面的攻擊都擋不住；有了公鑰驗證就擋得住：

| 攻擊者做的事 | 為什麼擋得住 |
|---|---|
| 自己編一個 token | 沒有私鑰，簽章驗不過 |
| 拿真 token，把 roles 改成 admin | 內容一改，簽章就對不上 |
| 拿發給別的服務的真 token | 簽章對，但 `aud` 不是這個 server |
| 拿過期的真 token | `exp` 檢查失敗 |

用公鑰在本機驗簽章，不需要每個請求都問 Keycloak，server 上也不用存祕密。所以圖裡通往 Keycloak 的取公鑰線是虛線。

## 6. 與 Web 設計的三個差別

- **沒有 cookie。** 每個請求都帶 token，每個請求都重新驗。規格要求 token 放在 `Authorization: Bearer` header，不能放在網址。
- **多了 token exchange。** 規格不允許 MCP server 接受或轉發別人的 token。需要下游 token 時，另外向 Keycloak 換。Keycloak 的 token exchange 要開啟並設定，細節依版本確認。
- **不可信的一方是 LLM。** 所以 MCP server、backend、DB 的檢查都不能省。

規格中的相關要求（摘要）：

- MCP server 必須實作 Protected Resource Metadata（RFC 9728），client 靠它找到 Authorization Server。
- client 必須在授權請求與 token 請求都帶 `resource` 參數（RFC 8707），指出 token 要給哪個 MCP server。
- server 必須檢查 token 是發給自己的（`aud`）。
- 驗證失敗回 401；權限不足回 403，附 `insufficient_scope` 與所需 scope，client 可以重新授權。
- client 登記方式：Client ID Metadata Documents（建議）、預先註冊、Dynamic Client Registration（已列為過時）。
- client 在授權回應時要比對 `iss`（RFC 9207），確認 code 沒被送錯地方。

## 7. 從現有 backend 做出 MCP server

backend 已經有 DB 和程式碼。MCP server 只是上面一層薄薄的轉接，邏輯留在 backend。

Step 1：決定放在哪裡

- 放在 backend 同一個程式裡：直接呼叫現有函式，不需要 token exchange。建議先用這個。
- 另外開服務，再呼叫 backend API：就是第 3 節的完整版本。

Step 2：安裝 SDK

- Python：`pip install "mcp[cli]"`，使用 FastMCP。這是目前穩定的 v1 寫法。
- 開發中的 v2 把 `FastMCP` 改名為 `MCPServer`。

Step 3：把每個 backend 函式包成 tool

- 用 `@mcp.tool()` 裝飾函式，docstring 就是 tool 的說明。
- LLM 靠這段說明決定要不要呼叫。說明要寫：做什麼、什麼時候用、參數的意思、回傳什麼。
- tool 數量要少，回傳資料要小。不要直接開放原始 SQL。

Step 4：選傳輸方式

- stdio：本機、單一使用者，host 把 server 當子行程啟動。
- Streamable HTTP：遠端、多使用者。有多個使用者就用這個：`mcp.run(transport="streamable-http")`。

Step 5：加上授權（只有 HTTP 需要）

- SDK 不規定有效 token 長什麼樣，你要自己實作 `TokenVerifier`：用 Keycloak 公鑰驗簽章，檢查 `iss`、`aud`、`exp`，失敗回傳 `None`。
- SDK 會根據 `AuthSettings` 自動提供 RFC 9728 的 metadata 路徑（`/.well-known/oauth-protected-resource/...`），並在沒有 token 時回 401 與 `WWW-Authenticate`。

Step 6：在每個 tool 裡取得使用者並檢查權限

- 從驗證過的 token 取出使用者 id（`sub`），檢查這個 tool 需要的 scope，再把 id 帶進 backend 與 DB（RLS）。

Step 7：測試並註冊

- 先用 MCP Inspector 測 tool 清單與呼叫。
- 再把 server 網址加進 Claude Code，例如 `claude mcp add --transport http 名稱 網址`。

程式骨架（v1 寫法）：

```python
from pydantic import AnyHttpUrl
from mcp.server.fastmcp import FastMCP
from mcp.server.auth.provider import AccessToken, TokenVerifier
from mcp.server.auth.settings import AuthSettings
from mcp.server.auth.middleware.auth_context import get_access_token

class KeycloakVerifier(TokenVerifier):
    async def verify_token(self, token: str) -> AccessToken | None:
        ...  # 用公鑰驗簽章，檢查 iss、aud、exp；失敗回傳 None

mcp = FastMCP(
    "orders",
    token_verifier=KeycloakVerifier(),
    auth=AuthSettings(
        issuer_url=AnyHttpUrl("https://keycloak.example.com/realms/corp"),
        resource_server_url=AnyHttpUrl("https://mcp.example.com/mcp"),
        required_scopes=["orders:read"],
    ),
)

@mcp.tool()
def get_order(order_id: str) -> dict:
    """依訂單編號查詢訂單狀態。只會回傳目前登入使用者自己的訂單。"""
    user_id = user_id_from(get_access_token())  # 你自己寫：取出 token 的 sub
    return backend.get_order(order_id, user_id=user_id)  # 現有的 backend 函式
```

Keycloak 這一側也要設定（細節依版本確認）：

- 讓 access token 的 `aud` 是你的 MCP server 網址，常見做法是 audience mapper。
- 依 tool 的類別定義 scope，例如 `orders:read`。
- 讓 MCP client 能登記，例如預先註冊 client 與 redirect URI。

## 8. 設計原則（MCP）

1. 授權由 server 強制，不靠 prompt。LLM 說「使用者允許我做」不算數。每個 tool 對應所需 scope，由 server 檢查。
2. token 不進 LLM 的對話內容。client 保管 token，LLM 只決定呼叫哪個 tool。
3. server 不轉發收到的 token。需要下游 token 時，向 Keycloak 換新的。
4. MCP server 只驗 token，不發 token。
5. token 只屬於一個 server：檢查 `aud`。
6. MCP server 做成薄轉接層，邏輯留在 backend。
7. tool 少而清楚。說明是寫給 LLM 讀的。
8. 身分一路帶到 DB，用 RLS 做最後一道防線。

## 9. 常見混淆

- 「MCP protocol 包含登入流程」不對。登入是 OAuth / OIDC，MCP 只規定要用它。
- 「公鑰是 MCP server 的」不對。公鑰是 Keycloak 的，server 只是拿來驗簽章。
- 「MCP client 必須驗 token」不對。client 直接從 Keycloak 取得 token，驗 token 是 server 的工作。
- 「Claude Code 就是瀏覽器」只對一半。它同時是介面和 MCP client；真正的瀏覽器只在登入時打開。
- 「stdio 的 MCP server 也要跑 OAuth」不對。本機 stdio 從環境變數取得憑證。

## 10. 下一步

學 MCP 的 AuthZ：scope 怎麼對應到每個 tool，token exchange 後 backend 怎麼根據使用者決定權限，DB 的 RLS 怎麼接起來。

Sources:
- MCP Authorization 規格：https://modelcontextprotocol.io/specification/latest/basic/authorization
- MCP Python SDK 授權文件：https://py.sdk.modelcontextprotocol.io/run/authorization/

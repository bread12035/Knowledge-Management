---
source_project: system design & code style
source_file: claude/bff-keycloak-authn-trust-links-pattern.md
title: BFF + Keycloak 的 AuthN 設計：Browser – BFF – Keycloak – DB
first_exported: 2026-11-29
updated: 2026-11-29
---
# BFF + Keycloak 的 AuthN 設計：Browser – BFF – Keycloak – DB

> 學習筆記（第 2 層）。接續 `oauth-oidc-keycloak-sso-concepts.md`（第 1 層：OAuth / OIDC / SSO / Keycloak 的關係）。
> 這份講 AuthN 在四個元件之間怎麼分工，並整理成設計原則。JWT 內部結構是下一層，這裡不展開。
> MCP 的完整版本（Claude Code – MCP client – MCP server – Keycloak – backend – DB，以及怎麼做出 MCP server）見 `mcp-authn-architecture-and-server-build-pattern.md`。

## 1. 先修正一個常見誤解：簽章不是加密

錯誤的說法：「Keycloak 的私鑰先 SHA256 雜湊再加密，BFF 用同樣方法解密，得到同一把私鑰。」

這個說法有三個問題：

- 私鑰不會離開 Keycloak。BFF 不需要，也拿不到私鑰。
- Hash（雜湊，把資料壓成固定長度的指紋）是單向的，不能解回原文。
- Keycloak 做的是 sign（簽章），不是 encrypt（加密）。

正確做法（RS256）：

- Step A：Keycloak 對 token 做 SHA256，再用私鑰簽章。
- Step B：BFF 從 Keycloak 的 JWKS endpoint（公開的公鑰清單網址）取得公鑰。
- Step C：BFF 用公鑰驗簽章。公鑰是公開的，不是祕密。

SHA256 真正出現的兩個地方：

- RS256 簽章（上面的 Step A）。
- PKCE：`code_challenge = SHA256(code_verifier)`。

這兩處 SHA256 的角色不同，比較見第 10 節。

BFF 與 Keycloak 之間真正共享的祕密是 `client_secret`，用來證明「我是這個 App」。

## 2. 角色對照（這個流程就是 OAuth 2.0 的 Authorization Code flow with PKCE）

| OAuth 的角色 | 在這個設計裡是誰 | 比喻 |
|---|---|---|
| Resource Owner（資料的主人） | 使用者（例如 Wang） | 本人 |
| Client（代替主人去拿權限的程式） | BFF（confidential client，有 `client_secret`） | 公司接待櫃台 |
| Authorization Server（確認身分、發 token） | Keycloak | 市政府身分辦公室 |
| Resource Server（被保護的 API） | 後端 API | 要進入的房間 |

這裡的 Client 是 BFF，不是瀏覽器。

哪些屬於 OAuth，哪些不是：

| 流程中的東西 | 屬於 |
|---|---|
| `state`、`code`、用 `code` 換 token、PKCE（`v1`、`challenge`） | OAuth 2.0 |
| `openid` 範圍、ID token（「他是 Wang」） | OIDC（加在 OAuth 上，負責登入） |
| BFF 發給瀏覽器的 cookie 與 session | BFF 自己的設計，不是 OAuth |

## 3. 流程：一步一步，用同一組例子

BFF 在流程中會產生這些值：

```
state          = s1                 申請單編號
code_verifier  = v1                 BFF 抽屜裡的鑰匙（隨機字串）
code_challenge = SHA256(v1)         鑰匙的指紋
code           = c1                 Keycloak 發的取貨單
client_secret  = 公司印章            BFF 與 Keycloak 事先約好
```

Step 1：BFF 發申請單

- 做什麼：Wang 到 BFF 說「我要登入」。BFF 把 `s1`、`v1` 存在自己的 session，給瀏覽器一個暫時 cookie，並把瀏覽器導向 Keycloak（附 `s1` 和 `challenge`）。
- 為什麼：`challenge` 是 `v1` 的指紋，單向，看到指紋推不出 `v1`。暫時 cookie 讓 BFF 在 Step 3 知道該取出哪個人的 `s1`、`v1`。

Step 2：Wang 在 Keycloak 輸入密碼

- 誰看得到：只有 Wang 的瀏覽器與 Keycloak。BFF 不在場。
- 為什麼：密碼只交給身分服務。BFF 不碰密碼，就不可能洩漏密碼。

Step 3：Keycloak 發取貨單

- 做什麼：Keycloak 確認是 Wang，把瀏覽器導回 BFF：`/callback?code=c1&state=s1`。
- 為什麼：`code` 一次性、很快過期、單獨沒用。BFF 收到時要確認 `s1` 是自己發出去的那個（防止別人硬塞一個不是自己發起的登入）。

Step 4：BFF 直連 Keycloak 換 token（後通道，不經過瀏覽器）

- 做什麼：BFF 送出 `c1`、`v1`、`client_secret`。
- Keycloak 檢查：`SHA256(v1)` 是否等於當初的 `challenge`；`client_secret` 是否正確。
- 結果：Keycloak 回傳 ID token、access token、refresh token。

Step 5：BFF 驗證 token

- 做什麼：用公鑰驗簽章，再檢查 `iss`、`aud`、`exp`。
- 為什麼：BFF 不盲目相信收到的東西。

Step 6：BFF 發 session cookie

- 做什麼：token 存在 BFF 的 session，只給瀏覽器 `sid=abc`（HttpOnly）。建議登入成功後換一個新的 `sid`，避免 session fixation（攻擊者預先塞給受害者一個已知 session id）。
- 為什麼：瀏覽器被入侵（XSS）時，攻擊者偷不到 token。這是 BFF 設計存在的主要理由。

之後的請求：瀏覽器帶 cookie → BFF 查 session → BFF 把 access token 放進 Bearer header 呼叫後端。

## 4. 誰看得到什麼

| 資料 | Browser | BFF | Keycloak | 目的 |
|---|---|---|---|---|
| 密碼 | 輸入 | 看不到 | 看得到 | 只讓身分服務認人 |
| `state`（`s1`） | 網址裡看得到 | 產生、保存 | 原樣帶回 | 確認回來的請求是自己發起的 |
| `code_challenge` | 網址裡看得到 | 產生 | 保存 | 等 Step 4 比對 `v1` |
| `code`（`c1`） | 網址裡看得到 | 收到 | 產生 | 一次性取貨單 |
| `code_verifier`（`v1`） | 看不到 | 產生、保存 | Step 4 才收到 | 證明起點與終點是同一方 |
| `client_secret` | 看不到 | 保存 | 保存 | 證明「我是這個 BFF」 |
| token | 看不到 | 存在 session | 簽發 | 呼叫 API |
| BFF 的 cookie（`sid`） | 保存 | 用來查 session | 不知道 | 瀏覽器與 BFF 之間的參考編號 |
| Keycloak 自己的 cookie | 保存 | 不知道 | 用來記得「已登入」 | SSO：第二個 App 不用再輸入密碼 |

瀏覽器不是「完全沒有記錄」：`code`、`state`、`challenge` 會留在網址與歷史紀錄，兩個 cookie 也在瀏覽器裡。設計目標是：這些東西被看到，也不能拿來冒充使用者。

## 5. 雙方互相確認身分

| 誰確認誰 | 確認什麼 | 用什麼比對 |
|---|---|---|
| Keycloak 確認 BFF | 你是這個 App 嗎？ | `client_secret` |
| Keycloak 確認 BFF | 來換貨的，是當初發起登入的那一方嗎？ | `v1` 對 `challenge`（PKCE） |
| Keycloak 確認 BFF | 登入真的成功了嗎？ | `code`（一次性取貨單） |
| BFF 確認 Keycloak | token 真的是 Keycloak 發的嗎？ | 簽章 + 公鑰 |

`code` 是登入成功的憑據，不是用來確認身分的比對方法。

## 6. 架構：Browser – BFF – Keycloak – DB 三段連線

```
Browser ──① cookie(sid)──────────── BFF ──② secret + PKCE + 簽章── Keycloak
                                     │
                                     └──③ user id（交易內設定）──── DB
```

三段連線各用不同的信任方法：

① Browser – BFF：確認 session 已登入

- BFF 只問一件事：這個 `sid` 對應的 session 裡，有沒有已驗證的身分？
- 有：把請求當成該使用者處理。沒有：回 302，開始登入。
- 例子：`GET /api/logs` + `Cookie: sid=abc` → BFF 查到 `{sub: u-1024, roles: [log-viewer]}` → 通過。
- 瀏覽器出示的是參考編號，身分資料存在 BFF 手上。

② BFF – Keycloak：瀏覽器看到的資訊，不能用來取得或偽造 token

- 偷看拿不到 token：瀏覽器看得到 `state`、`challenge`、`code`，但換 token 還需要 `v1` 和 `client_secret`，這兩個從不經過瀏覽器。
- 偽造不了 token：簽章來自 Keycloak 的私鑰，私鑰不離開 Keycloak。竄改或自造的 token，BFF 用公鑰一驗就失敗。

③ BFF/後端 – DB：把身分往下帶

- DB 不再問 Keycloak。後端已驗過身分，把 user id 帶進資料庫交易，Row-Level Security（RLS，資料庫逐列決定誰能讀寫）用這個 id 過濾資料列。
- 信任建立在「只有後端能連 DB」：要做網路隔離與獨立的 DB 帳號，否則有人直接連 DB 就能自稱任何使用者。

## 7. 設計原則

AuthN：

1. 祕密只放在能保守祕密的一方。token、`client_secret`、`v1` 只在 BFF 與 Keycloak。
2. 經過瀏覽器的東西，一律當成會被看到。這條路只放被看到也沒用的值：`state`、`challenge`、`code`。
3. 一個檢查只回答一個問題（見第 5 節）。
4. 雙方互相驗證，不盲目信任。
5. 密碼只交給身分服務。
6. 瀏覽器只拿參考編號，不拿憑證。cookie 設成 HttpOnly。
7. 簽章不是加密。私鑰只留在簽章者，驗證者用公鑰。

AuthZ：

8. 多層檢查，不靠單一關卡。BFF 做粗粒度（角色能打哪些 API），後端再檢查一次，DB 用 RLS 管到每一列。
9. 身分一路帶到資料庫。用使用者自己的身分查 DB，不用共用帳號，RLS 才有意義。

投射到 MCP：

10. MCP server 只驗 token，不發 token（它是 OAuth 2.1 resource server）。
11. token 只屬於一個 server。檢查 `aud`，不接受給別的服務的 token。
12. 不把使用者的 token 原封不動轉給下游。下游需要時，用 token exchange 換新的。

一句話總結：把祕密留在後端，讓每個檢查各管一件事，每一層都不盲目相信上一層。

## 8. 投射到 MCP server（簡版）

完整版本（六個元件、每一步的目的、怎麼做出 MCP server）見 `mcp-authn-architecture-and-server-build-pattern.md`。

| Web 系統 | MCP |
|---|---|
| 瀏覽器的介面部分 | Host app 的介面（例如 Claude Code 的 UI + LLM） |
| BFF（拿 token、跑登入流程） | MCP client（在 Host app 裡） |
| 登入頁所在的瀏覽器 | 真正的瀏覽器，只在登入時打開一次 |
| 後端 API | MCP server |
| Keycloak | Keycloak（Authorization Server） |
| role → API 權限 | scope / role → tool 權限 |
| DB RLS | DB RLS，完全相同 |

流程：

- Step 1：client 不帶 token 呼叫 MCP server。server 回 401，header 指向 Protected Resource Metadata 網址（RFC 9728）。
- Step 2：client 讀 metadata，得知 Keycloak 的位置。
- Step 3：client 與 Keycloak 跑 Authorization Code + PKCE，使用者登入。client 帶 `resource` 參數（RFC 8707），讓 token 只對這個 MCP server 有效。
- Step 4：client 帶 Bearer token 呼叫 MCP server。server 驗簽章、`iss`、`aud`、`exp`，檢查呼叫的 tool 需要哪個 scope/role，再用使用者身分查 DB（RLS 再擋一層）。

和 Web 設計的三個差別：

- 中間沒有 BFF cookie。MCP server 自己就是那道門：每次 tool call 都要驗 token、查權限。
- 要檢查 `aud`。
- 不原封不動轉發使用者的 token（原則 12）。

## 9. 常見混淆

- 「Keycloak 的私鑰要分享給 BFF」不對。BFF 只拿公鑰。
- 「簽章就是加密」不對。簽章只證明來源與完整性，token 內容本身仍可被讀取。
- 「瀏覽器完全沒有記錄」不對。`code`、`state` 會留在網址，兩個 cookie 在瀏覽器裡。
- 「PKCE 的 `v1` 是 BFF 的身分」不對。`v1` 證明同一方；BFF 的身分靠 `client_secret`。
- 「AuthZ 只在 BFF 做就夠」不對。後端與 DB 也要各自檢查。
- 「公鑰是用來驗私鑰的」不對。公鑰驗的是用私鑰做出來的簽章，私鑰從頭到尾不會出現。

## 10. 簽章（公鑰與私鑰）vs PKCE（SHA256）

兩者都用到 SHA256，但做的事不同。

簽章（Keycloak 的私鑰與公鑰）：

- Step 1：Keycloak 對 token 內容做 SHA256，得到一個指紋。
- Step 2：Keycloak 用私鑰處理這個指紋，產生簽章。
- Step 3：驗證者（BFF、MCP server、backend）收到 token 後，自己再算一次指紋，並用公鑰把簽章還原成指紋，兩個指紋一樣就通過。
- 它證明的事：這個內容是持有私鑰的人做的，而且沒被改過。

PKCE（`v1` 與 `challenge`）：

- Step 1：BFF（或 MCP client）產生 `v1`，算出 `challenge = SHA256(v1)`，把 `challenge` 先給 Keycloak。
- Step 2：換 token 時，BFF 把 `v1` 交給 Keycloak。
- Step 3：Keycloak 自己算 `SHA256(v1)`，和先前的 `challenge` 比對。
- 它證明的事：來換 token 的人，就是先前送出 `challenge` 的人。

比較：

| | 簽章 | PKCE |
|---|---|---|
| 有用到金鑰嗎 | 有，一對私鑰和公鑰 | 沒有，只有 SHA256 |
| SHA256 的角色 | 把內容壓成指紋，再交給私鑰處理 | 就是比對的主角 |
| 誰能驗 | 任何有公鑰的人 | 只有收到 `challenge` 的 Keycloak |
| 證明什麼 | 誰做的、有沒有被改 | 同一方先承諾、後揭露 |
| 壽命 | 金鑰長期使用 | 每次登入隨機產生，用完就丟 |

為什麼不能只用 hash：

- SHA256 沒有金鑰，任何人都能算。如果 token 只附一個指紋，攻擊者可以改內容，再重算一個指紋，驗證者驗不出來。
- 簽章多了一步私鑰處理，這一步只有 Keycloak 做得到。攻擊者改了內容，就無法產生對得上的簽章。

PKCE 為什麼不需要金鑰：

- 它靠的是順序：先給指紋，晚點才給 `v1`。
- 別人只看到指紋，推不出 `v1`（SHA256 無法反推），所以不能冒充。

一句話：SHA256 在簽章裡負責「做出可比對的指紋」，金鑰決定「誰有資格做出這個指紋的簽章」；在 PKCE 裡，SHA256 本身就是承諾與揭露的比對工具。

## 11. 下一步

學 JWT 與 JWKS：token 裡有哪些欄位，`iss`、`aud`、`exp` 各檢查什麼，公鑰驗簽章實際怎麼做。

---
source_project: system design & code style
source_file: claude/jwt-structure-jwks-verification-concepts.md
title: JWT：結構與驗證（含 JWKS）
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: jwt-structure-jwks-verification-concepts
aliases: [JWT, JSON Web Token, JWKS, kid, iss aud exp, 短期權杖, access token 格式, JWT 驗簽章]
date: 2026-12-21
sources: [對話「Hash + Salt 資安的應用」, 2026-12-21]
related: [[oauth-oidc-keycloak-sso-concepts]], [[bff-keycloak-authn-trust-links-pattern]], [[mcp-authn-architecture-and-server-build-pattern]], [[authn-authz-every-layer-verifies-decision]], [[crypto-auth-concepts-cheatsheet]]
---

# JWT：結構與驗證（含 JWKS）

## 一句話版本

JWT 是一種 token 的格式：一段帶簽章的 JSON。API 用 Keycloak 的公鑰（從 JWKS 網址取得）在本機驗簽章，不用每個請求都問發證方。

## 為什麼需要它（why）

- 前端登入後會拿到短期權杖（access token），之後每次呼叫 API 都帶著它。
- 如果 token 是 opaque token（一串隨機字串，內容看不出意義），API 每次都要去問「這個 token 是誰的？有效嗎？」。
- 服務變多時，這個查詢會變成瓶頸。
- 我們要的是：API 自己看 token 就能判斷。

## 它是什麼（what）

先分清楚三個層次：

| 層次 | 名詞 | 白話 |
|---|---|---|
| 用途 | Access token | 登入後，用來呼叫 API 的短期權杖。 |
| 格式 | JWT（JSON Web Token） | token 長什麼樣：`header.payload.signature`。 |
| 帶法 | Bearer token | 放在 `Authorization: Bearer <token>`。誰拿著，誰就能用。 |

一個 access token 常常同時是這三者：用途是 access token，格式是 JWT，帶法是 bearer。

JWT 的三段：

| 段 | 內容 | 白話 |
|---|---|---|
| header | `{"alg":"RS256","typ":"JWT"}` | 用什麼演算法簽的。 |
| payload | `{"sub":"alice","role":"user","exp":...}` | token 說了什麼：誰、角色、何時過期。 |
| signature | 發證方用私鑰做出的簽章 | 證明前兩段沒被改。 |

驗證用的名詞：

| 名詞 | 白話 |
|---|---|
| JWKS（JSON Web Key Set） | Keycloak 公開的網址，內容是目前有效的公鑰清單。 |
| `kid`（Key ID） | JWT header 裡的欄位，說明用哪一把金鑰簽的。JWKS 的每把公鑰也有 `kid`。 |
| `iss`（issuer） | 誰發的。 |
| `aud`（audience） | 發給誰用。 |
| `exp`（expiration） | 何時過期。 |

類比：JWT 像是蓋了公章的證明書，JWKS 像是公布欄上的公章樣本。
不同點：內容誰都看得到，因為 header 和 payload 只是 Base64 編碼，不是加密。公布欄上的樣本只能驗章，不能蓋章；蓋章要私鑰，私鑰不會出現在 JWKS。

## 怎麼運作（how）

例子：Alice 帶著 JWT 呼叫 `orders-api`。

示意用的 JWT 內容：

```
header : {"alg":"RS256","typ":"JWT","kid":"key-1"}
payload: {"iss":"https://sso.example.com/realms/corp",
          "aud":"orders-api",
          "sub":"alice",
          "exp":1766311200}
```

- Step 1：`orders-api` 讀 header，看到 `kid = key-1`。
- Step 2：API 查自己的 cache 有沒有 `key-1`。沒有的話，向 JWKS 網址 GET 一次，把公鑰清單存進 cache。
- Step 3：用 `key-1` 的公鑰驗簽章。不對就拒絕。
- Step 4：簽章對之後，檢查三個 claims：`iss` 是不是我信任的 Keycloak、`aud` 是不是我、`exp` 有沒有過。
- Step 5：全部通過，才相信 payload，讀出 `sub = alice`，繼續做權限檢查。

失敗的小例子：

| 情況 | 結果 |
|---|---|
| `aud` 是 `billing-api`，卻拿來打 `orders-api` | Step 4 拒絕。簽章是真的，但不是發給我的。 |
| `exp` 已過 | Step 4 拒絕。 |

`[已查證]` 上面 header 與 payload 的 Base64URL 編碼是實際算出來的：

```
header : eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9
payload: eyJzdWIiOiJhbGljZSIsInJvbGUiOiJ1c2VyIiwiZXhwIjoxNzY2MzExMjAwfQ
```

`[已查證]` 這個範例的 `exp = 1766311200` 對應 2025-12-21 10:00 UTC，以 2026-12-21 來看已經過期。它只是示意值，剛好可當 `exp` 檢查失敗的例子。

## 決定與規則

- `[決定]` 每一層都自己驗 token，不盲目相信上一層（使用者 2026-12-02 的決定，見 `authn-authz-every-layer-verifies-decision`）。
- `[建議]` 驗證時，`iss` 網址與演算法白名單寫死在 server 端，不信 token 傳來的值。這與上述決定文件的「保留不變的規則」一致。

## 容易搞錯

- 簽章驗過，不代表可以信任。簽章只證明內容沒被改、是持有私鑰的人簽的。「是不是發給我」「有沒有過期」要靠 `aud`、`exp` 檢查。
- JWT 不是 hash。JWT 的簽章過程用到 hash（RS256 內有 SHA-256），但 JWT 本身是帶簽章的 JSON。`bff-keycloak-authn-trust-links-pattern` 第 10 節有簽章與 PKCE 的比較。
- JWT 不是加密。payload 任何人都能解碼，不要放秘密。
- Bearer 是「怎麼帶」，JWT 是「長什麼樣」。兩者不同層次。
- `[未查證]` Keycloak 預設發的 access token 是 JWT，header 通常帶 `kid`。
- `[未查證]` JWT 發出後，在過期前很難收回，因為 API 不會去問發證方。所以 access token 要設短效期，通常幾分鐘。

## 待決與下一步

- 下一步：學 refresh token：access token 只活幾分鐘，過期後前端怎麼不重新登入就拿到新的。

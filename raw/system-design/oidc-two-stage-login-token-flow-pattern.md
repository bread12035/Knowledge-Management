---
source_project: system design & code style
source_file: claude/oidc-two-stage-login-token-flow-pattern.md
title: OIDC 兩階段：登入（階段 1）與發 token（階段 2）
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: oidc-two-stage-login-token-flow-pattern
aliases: [OIDC 兩階段, OIDC 階段 1 階段 2, 登入與發 token 流程, Keycloak 登入流程圖]
date: 2026-12-21
sources: [對話「Hash + Salt 資安的應用」, 2026-12-21]
related: [[oauth-oidc-keycloak-sso-concepts]], [[bff-keycloak-authn-trust-links-pattern]], [[jwt-structure-jwks-verification-concepts]], [[password-hash-salt-storage-concepts]], [[passkey-webauthn-oidc-login-method-concepts]], [[authn-authz-every-layer-verifies-decision]]
---

# OIDC 兩階段：登入（階段 1）與發 token（階段 2）

`[已查證]` 流程圖在 Whiteboard：https://claude.ai/artifact/T59F9NwXDDChNudStnzbSD

`[未查證]` 這是示意圖。Keycloak 登入頁、方法選項、BFF 角色是推斷，不是任何團隊的真實規格。

## 一句話版本

階段 1 回答「你是誰」。階段 2 把答案變成 token，讓 API 自己驗。

## 階段 1：登入（Authentication）

登入方法是可換的：通行金鑰，或直接輸入密碼。

| Step | 泳道（負責人） | 方框 | 出箭頭的動作 |
|---|---|---|---|
| 1 開始登入 | 使用者 | 1. 瀏覽器 | 開啟 → 2 |
| 1 開始登入 | 應用團隊 | 2. App | 導向 → 3 |
| 2 選登入方法 | 身分團隊 | 3. 登入頁（Keycloak） | 出題 → 4a；要密碼 → 4b |
| 3 證明身分 | 使用者 | 4a. 通行金鑰（裝置） | 簽名 → 5 |
| 3 證明身分 | 使用者 | 4b. 密碼 | 密碼 → 5 |
| 3 證明身分 | 身分團隊 | 7. 帳號資料（查詢用） | 公鑰與密碼 hash |
| 4 驗證 | 身分團隊 | 5. 驗證 | 記錄 → 6；查資料 ⇢ 7 |
| 5 記住登入 | 身分團隊 | 6. 登入紀錄（SSO session） | — |

## 階段 2：發 token 並驗證

| Step | 泳道（負責人） | 方框 | 出箭頭的動作 |
|---|---|---|---|
| 1 發 code | 身分團隊 | 1. 授權端點 | 送 code → 2 |
| 2 收 code | 應用團隊 | 2. App 後端 | 換 token → 3 |
| 3 換 token | 身分團隊 | 3. Token 端點 | 發 JWT → 4 |
| 4 拿到 JWT | 應用團隊 | 4. App 後端 | 帶 JWT → 5 |
| 5 驗 JWT | 後端團隊 | 5. API | 查公鑰 ⇢ 6 |
| 5 驗 JWT | 身分團隊 | 6. JWKS（查詢用） | — |

## 小例子（示意值）

- 輸入：Alice 打開 `orders` App。
- 階段 1：App 把她導向 Keycloak。她用通行金鑰（或密碼）登入。Keycloak 記下登入紀錄。
- 階段 2：Keycloak 給 App 一個 `code`。App 後端拿 `code` 換到 JWT。App 帶 JWT 呼叫 `orders-api`。API 用 JWKS 的公鑰驗簽章，再查 `iss`、`aud`、`exp`。
- 輸出：API 讀出 `sub = alice`，繼續做權限檢查。

## 元件

- **Keycloak**：登入、記住登入、發 token。像是市政府的身分辦公室。不同點：它也負責公布驗章用的公鑰。
- **App 後端**：保管 `code` 與 token，不讓瀏覽器碰到。像是公司接待櫃台。不同點：它不能自己發 token。
- **API**：驗 JWT 再放行。像是房間門口的警衛。不同點：它不問發證方，自己用公鑰驗。
- **JWKS**：Keycloak 公開的公鑰清單。像是公布欄上的公章樣本。不同點：樣本只能驗章，不能蓋章。

## 兩個階段用的是不同的金鑰對

| | 階段 1：通行金鑰登入 | 階段 2：JWT |
|---|---|---|
| 誰簽 | 使用者的裝置（私鑰） | Keycloak（私鑰） |
| 簽什麼 | 網站出的題目 | token 的內容 |
| 誰驗 | Keycloak | API |
| 用什麼驗 | 使用者的公鑰 | Keycloak 的公鑰（JWKS） |

## 設計理由

| 元件 | 為什麼放在這裡 |
|---|---|
| 登入交給 Keycloak | 密碼只交給身分服務，App 不碰密碼。 |
| 同一個登入頁選方法 | 換方法時 App 不用改。 |
| 通行金鑰 | 不交出秘密，只交簽名。見 `passkey-webauthn-oidc-login-method-concepts`。 |
| 密碼只存 salt + hash | 資料外洩時攻擊者要逐人猜。見 `password-hash-salt-storage-concepts`。 |
| SSO session | 第二個 App 免再登入。 |
| `code`（一次性） | 單獨沒用，要再配 PKCE 的 `v1` 與 `client_secret` 才能換 token。 |
| code 與 token 留在 App 後端 | 瀏覽器被入侵時偷不到 token。 |
| JWT + JWKS | API 在本機驗簽章，不必每次問 Keycloak。見 `jwt-structure-jwks-verification-concepts`。 |
| 短效 JWT | 被偷的損失小。 |

## 待跟負責團隊確認

- `[未查證]` Keycloak 的版本是否支援通行金鑰登入，要不要啟用。
- `[未查證]` App 是 BFF（後端保管 token）還是前端直接持有 token。圖是以 BFF 畫的。
- `[未查證]` access token 的效期、JWKS 快取時間、`aud` 的設定。
- `[未查證]` Keycloak 登入頁的方法選項與圖是否一致。

## 下一步

學 refresh token：access token 只活幾分鐘，過期後前端怎麼不重新登入就拿到新的。

---
source_project: system design & code style
source_file: claude/passkey-webauthn-oidc-login-method-concepts.md
title: Passkey（通行金鑰）：OIDC 階段 1 的一種登入方法
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: passkey-webauthn-oidc-login-method-concepts
aliases: [Passkey, 通行金鑰, WebAuthn, FIDO2, passwordless, setup key, TOTP 設定金鑰, 通行金鑰 vs 密碼]
date: 2026-12-21
sources: [對話「Hash + Salt 資安的應用」, 2026-12-21]
related: [[oidc-two-stage-login-token-flow-pattern]], [[oauth-oidc-keycloak-sso-concepts]], [[jwt-structure-jwks-verification-concepts]], [[password-hash-salt-storage-concepts]], [[crypto-auth-concepts-cheatsheet]], [[bff-keycloak-authn-trust-links-pattern]]
---

# Passkey（通行金鑰）：OIDC 階段 1 的一種登入方法

## 一句話版本

Passkey 用私鑰簽名來證明身分，不交出任何秘密。在 OIDC 裡，它是階段 1（登入，Authentication）的其中一種方法。另一種方法是直接輸入密碼。

## 為什麼需要它（why）

密碼和 TOTP 的設定金鑰（setup key）都是共用秘密（shared secret，雙方都知道同一個秘密）。要證明身分，就得交出秘密或由秘密算出的值。所以有三個洩漏口：

- 傳送時：假網站騙走密碼，或即時轉送 6 位數字。
- 網站那邊：存的秘密被偷。
- 你這邊：那串字被截圖或貼錯地方。

目標：網站不持有任何可以拿去登入的東西。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Passkey（通行金鑰） | 一對公鑰與私鑰。私鑰留在你的裝置，網站只存公鑰。 |
| WebAuthn | 瀏覽器的標準登入介面，passkey 靠它運作。 |
| Challenge（挑戰值） | 網站每次登入隨機給的題目。 |
| TOTP | 用秘密值加時間，算出每 30 秒換一次的 6 位數字。 |
| Setup key | 設定 TOTP 時，QR code 旁的文字版秘密值。 |
| Recovery codes | 備用救援碼，每組只能用一次。 |

類比：私鑰像你的印章，網站只留印文的樣本。
不同點：實體印章可被複製。Passkey 的私鑰通常存在裝置的安全晶片裡，看不到也匯不出。

## 怎麼運作（how）

註冊：

- Step 1：網站要求建立 passkey。
- Step 2：裝置產生一對金鑰，請你用指紋或 PIN 確認。
- Step 3：裝置只把公鑰交給網站。私鑰留在裝置。

登入（例子：Alice 登入 `example.com`，值為示意）：

- Step 1：Alice 說「我要登入」。
- Step 2：網站送出 challenge `c9f2` 和自己的網域。
- Step 3：裝置請 Alice 用指紋或 PIN 解鎖。這一步只在本機發生。
- Step 4：裝置用私鑰簽 `c9f2` 加網域，把簽名送回。
- Step 5：網站用公鑰驗簽名。通過就登入。

整個過程沒有秘密在網路上傳送。challenge 每次不同，所以重播舊簽名沒用。簽名綁網域，所以假網站拿到的簽名在真網站無效。

## 和 OIDC 的關係

- 在 SSO 設計裡，上面的「網站」就是 Keycloak。App 看不到通行金鑰的任何細節。
- 階段 1 也可以換成密碼。Passkey 不屬於 OIDC 規範，它只是登入方法的一種。
- 階段 2 發的 JWT 用的是另一組金鑰對。完整流程見 `oidc-two-stage-login-token-flow-pattern`。

| | 階段 1：通行金鑰登入 | 階段 2：JWT |
|---|---|---|
| 誰簽 | 使用者的裝置（私鑰） | Keycloak（私鑰） |
| 簽什麼 | 網站出的題目 | token 的內容 |
| 誰驗 | Keycloak | API |
| 用什麼驗 | 使用者的公鑰 | Keycloak 的公鑰（JWKS） |

兩邊的方向一樣：簽的人拿私鑰，驗的人拿公鑰。

## 和 setup key 的差異

| | Setup key（TOTP 秘密值） | Passkey |
|---|---|---|
| 類型 | 共用秘密：伺服器和你的 App 持有同一串 | 一對金鑰：伺服器只有公鑰 |
| 每次登入送什麼 | 用秘密值算出的 6 位數字 | 對 challenge 的簽名 |
| 伺服器外洩 | 攻擊者拿到秘密值，能算出數字 | 只拿到公鑰，沒用 |
| 被釣魚 | 6 位數字可被即時轉送 | 簽名綁網域，假網站拿不到可用的東西 |
| 你這邊洩漏 | 拿到那串字的人都能算出數字，直到你重設 | 私鑰在安全晶片裡，看不到、拿不走 |

## 防止洩漏

Setup key：

- 當成密碼處理。不截圖，不貼到 email 或聊天室。
- 存進密碼管理器，只在信任的裝置上輸入。
- Recovery codes 離線保存，與 setup key 分開。
- 懷疑洩漏時，到網站重設 2FA。舊的秘密值會失效。

做系統的人：

- `[未查證]` TOTP 秘密值不能像密碼一樣存 hash，因為伺服器要用原值計算。要加密存放，金鑰放 KMS（envelope encryption）。這與密碼存 hash 的做法相反。

Passkey：

- 沒有字串可洩漏。要保護的是裝置：設好螢幕鎖、指紋或 PIN。
- `[未查證]` 如果 passkey 同步到雲端帳號，雲端帳號就是新的保護重點。

## 決定與規則

- `[建議]` 公司不能帶手機時，可用公司筆電內建的 passkey，或 FIDO2 硬體安全鑰匙（USB 小裝置），都不需要手機。`[未查證]` 實際能不能用，依公司政策。

## 容易搞錯

- 簽名不是加密。裝置用私鑰「簽」題目，網站用公鑰「驗」。網站沒有把簽名「解開」成答案。
- 簽的是題目本身，不是「回答」題目。
- 「本人」的精確意思：持有那台裝置，而且通過本機解鎖。它不直接證明身分。
- 「Passkey 跟 access token 相反」不對。金鑰方向相同，差別是誰簽、簽什麼、誰驗。
- 那串 setup key 屬於共用秘密這一邊，不是 passkey 的私鑰。Passkey 沒有可看的字串。
- `[未查證]` Keycloak 新版支援 passkey 登入，細節依版本確認。

## 待決與下一步

- `[待決]` 公司的 Keycloak 版本是否啟用 passkey 登入。
- 下一步：學 passkey 的帳號復原（account recovery）：裝置遺失時，怎麼回到帳號。

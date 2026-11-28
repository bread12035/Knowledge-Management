---
source_project: system design & code style
source_file: claude/oauth-oidc-keycloak-sso-concepts.md
title: OAuth 2.0、OIDC、SSO、Keycloak：四個名詞的關係
first_exported: 2026-11-29
updated: 2026-11-29
---
# OAuth 2.0、OIDC、SSO、Keycloak：四個名詞的關係

> 學習筆記（第 1 層）。只講核心概念與為什麼需要它。JWT 內部結構是下一層，這裡不展開。

## 1. 一句話版本

這四個名詞在不同的層次，不是同一件事。

| 名稱 | 它是什麼 | 一句話 |
|---|---|---|
| OAuth 2.0 | 規則（protocol，大家事先約好怎麼交換資料的協定） | 管「授權」：App A 可以代表你做什麼 |
| OIDC（OpenID Connect） | 加在 OAuth 上面的一層規則 | 管「登入」：你是誰 |
| SSO（Single Sign-On，單一登入） | 目標 | 登入一次，就能用很多系統 |
| Keycloak | 工具（Identity Provider，負責確認你是誰、並發出 token 的服務） | 照 OAuth + OIDC 的規則運作，做出 SSO |

類比：OAuth 是交通規則，SSO 是「一張卡走遍全城」的服務，Keycloak 是發卡的公司。
不同的地方：OAuth 只是規則，自己不會發卡。

## 2. OAuth 2.0：拿到「權限」，但不用拿到密碼

為什麼需要它？
以前 App A 想用你在 App B 的資料，你得把 B 的密碼給 A。這很危險。
OAuth 改成：你同意，B 發一張有限制的通行證給 A。

類比：旅館房卡。房卡能開 502 號房，但上面沒寫你是誰。

小例子：列印 App 想讀你的 Google 相簿

- Step 1：列印 App 把你送到 Google 的同意頁。
- Step 2：你按「允許讀取相簿」。
- Step 3：Google 發 access token（存取憑證，一小段文字，代表「可讀相簿」）給列印 App。
- Step 4：列印 App 帶著 token 呼叫 Google 相簿 API，拿到照片。

列印 App 全程沒看到密碼。
但 access token 只說「可以做什麼」，沒說「你是誰」。

## 3. OIDC：在 OAuth 上多加一張「身分證」

為什麼需要它？
App 想讓你「登入」，就必須知道你是誰。OAuth 的 token 沒有這個資訊。

類比：旅館除了給房卡，還讓你出示身分證。
不同的地方：在 OIDC 裡，房卡和身分證在同一次流程一起發。

流程跟 OAuth 幾乎一樣，只改兩處：

- Step 1：App 在請求裡多加 scope（範圍）`openid`，意思是「我也想知道他是誰」。
- Step 3：除了 access token，還多發一個 ID token（身分憑證）。

ID token 內容範例：

```
sub:   "u-1024"          # 使用者的唯一編號
name:  "Wang"
email: "wang@example.com"
```

對照：

- access token → 你可以做什麼（授權，OAuth）
- ID token → 你是誰（登入，OIDC）

## 4. Keycloak 在做什麼

Keycloak 扮演 Google 的角色。

| 列印 App 例子 | 公司內部的情況 |
|---|---|
| 列印 App | 你的 App（例如 FastAPI 後端 + 前端頁面） |
| Google 的登入頁、同意頁 | Keycloak 的登入頁 |
| Google 發 access token + ID token | Keycloak 發 access token + ID token |
| Google 相簿 API | 你自己的 API |

小例子：Wang 登入公司 App，再登入第二個 App

- Step 1：Wang 打開前端頁面。頁面把他送到 Keycloak。
- Step 2：Wang 輸入帳號密碼。Keycloak 確認是他。
- Step 3：Keycloak 發 ID token（「他是 Wang」）和 access token（「他可以呼叫 API」）給 App。
- Step 4：App 帶著 access token 呼叫 API。API 檢查 token，決定讓不讓他進。
- Step 5：Wang 打開第二個 App。Keycloak 發現他已登入，直接發 token。不用再輸入密碼。這就是 SSO。

Keycloak 做的事：

- 管帳號密碼（你的 App 不用自己存密碼）。
- 照 OAuth 和 OIDC 的規則發 token。
- 記得使用者已登入（所以能做到 SSO）。

你的 App 只要做一件事：檢查 token 是不是真的。

## 5. 常見混淆

- 「OAuth 就是 SSO」不對。OAuth 是規則，SSO 是目標。
- 「OAuth 負責登入」不對。OAuth 只管授權。登入是 OIDC。
- 「Keycloak 就是 OAuth」不對。Keycloak 是照 OAuth/OIDC 規則實作的服務。

## 6. 下一步

學 JWT（JSON Web Token）：ID token 和 access token 裡面長什麼樣，App 怎麼確認 token 是 Keycloak 發的、沒有被偽造。

---
source_project: system design & code style
source_file: claude/crypto-auth-concepts-cheatsheet.md
title: 密碼學與認證概念速查表
first_exported: 2026-12-06
updated: 2026-12-06
---
# 密碼學與認證概念速查表

> 學習筆記（總覽）。每個名詞只放「解決的問題」和「作法」。細節請看各自的文件。

## 1. 密碼學基礎

| 技術 | 解決的問題 | 作法（一句話） |
|---|---|---|
| Symmetric encryption（對稱式加密，如 AES） | 資料要又快又安全地加密 | 加密和解密用同一把鑰匙。缺點：鑰匙要怎麼安全交給對方？ |
| Public / Private key（公鑰 / 私鑰） | 沒見過面，也要安全傳秘密 | 一對鑰匙。公鑰可公開，用來鎖。私鑰自己保管，用來開 |
| RSA | 怎麼做出這一對鑰匙 | 靠「兩個大質數相乘很容易，反推很難」 |
| Diffie-Hellman（金鑰交換） | 雙方不傳秘密，也要得到同一把鑰匙 | 各自算一個公開值，交換後各自算出相同的共用鑰匙。TLS 1.3 用它 |
| Hash（雜湊，如 SHA-256） | 大文件需要一個固定長度的「指紋」 | 任意長度輸入 → 固定長度輸出。改一個字，輸出完全不同。不能反推 |
| Digital signature（數位簽章） | 證明「誰寫的」和「沒被改過」 | 對 hash 用私鑰簽，別人用公鑰驗 |

## 2. 信任與傳輸

| 技術 | 解決的問題 | 作法（一句話） |
|---|---|---|
| Certificate（憑證） | 這把公鑰到底屬於誰 | 文件內容是「網域 + 公鑰」，由 CA 用私鑰簽名。憑證 = 內容 + 簽章 |
| CA（Certificate Authority） | 需要大家都信任的第三方 | 檢查申請人身分後簽發憑證。瀏覽器內建信任的 CA 公鑰名單 |
| TLS / HTTPS | 網路上的資料被偷看或竄改 | Handshake：驗憑證 → 約定 session key → 之後用對稱式加密傳資料 |

## 3. 認證與授權

| 技術 | 解決的問題 | 作法（一句話） |
|---|---|---|
| Authentication（AuthN，認證） | 你是誰 | 帳號密碼、ID token 等 |
| Authorization（AuthZ，授權） | 你可以做什麼 | 檢查權限、access token 的範圍 |
| OAuth 2.0 | App A 要用你在 App B 的資料，但不能拿你的密碼 | 你同意後，B 發有限制的 access token 給 A。管授權，不管登入 |
| OIDC（OpenID Connect） | OAuth 的 token 不知道「你是誰」 | 在 OAuth 上多加 scope `openid`，多發一個 ID token。管登入 |
| SSO（Single Sign-On） | 每個系統都要重新登入 | 登入一次，其他系統向同一個 IdP 拿 token，不用再輸入密碼。這是目標 |
| Keycloak（IdP） | 每個 App 都自己存密碼、發 token，太亂 | 集中管帳號，照 OAuth + OIDC 規則發 token。這是工具 |
| JWT（JSON Web Token） | API 要確認 token 是真的 | token 是一段帶簽章的 JSON。API 用公鑰驗簽章，確認是 IdP 發的、沒被改 |

## 4. 怎麼串起來

- 數位簽章 = Hash + 私鑰簽名。
- 憑證 = 內容 + CA 的數位簽章。
- TLS = 憑證（驗身分）+ 公鑰或 Diffie-Hellman（換鑰匙）+ 對稱式加密（傳資料）。
- JWT = token 內容 + IdP 的數位簽章。
- OAuth / OIDC 的請求和 token，都透過 TLS 傳送。

## 5. 常見混淆

- 簽章是「值」，憑證是「文件」。簽章回答「是不是這把私鑰簽的」，憑證回答「這把公鑰屬於誰」。
- 公鑰加密：公鑰鎖，私鑰開。簽章：私鑰簽，公鑰驗。方向相反。
- OAuth 管授權，OIDC 管登入，SSO 是目標，Keycloak 是工具。
- RSA 只是產生鑰匙對的一種演算法。TLS 1.3 換鑰匙已改用 Diffie-Hellman。

## 6. 相關文件

- `claude/oauth-oidc-keycloak-sso-concepts.md`：OAuth、OIDC、SSO、Keycloak 的詳細關係。

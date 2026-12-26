---
source_project: system design & code style
source_file: claude/password-hash-salt-storage-concepts.md
title: 密碼儲存：Hash + Salt
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: password-hash-salt-storage-concepts
aliases: [hash + salt, 密碼雜湊加鹽, password hashing, salt, rainbow table, 密碼儲存]
date: 2026-12-21
sources: [對話「Hash + Salt 資安的應用」, 2026-12-21]
related: [[crypto-auth-concepts-cheatsheet]], [[bff-keycloak-authn-trust-links-pattern]]
---

# 密碼儲存：Hash + Salt

## 一句話版本

DB 不存密碼，只存 `salt` 和 `hash(salt + 密碼)`。DB 外洩時，攻擊者拿不到密碼本身，而且必須逐人猜測。

## 為什麼需要它（why）

- DB 存明文密碼，外洩時所有人的密碼立刻曝光。
- 很多人在多個網站用同一組密碼，所以影響會擴散到其他網站。
- 目標：DB 被偷走時，攻擊者仍然拿不到原本的密碼。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Hash function（雜湊函數） | 把輸入變成固定長度的亂碼。不能反推。同樣輸入永遠得到同樣輸出。 |
| Salt（鹽） | 每個使用者各自一組隨機字串。先加在密碼前面，再做 hash。 |
| Rainbow table | 事先算好「常見密碼 → hash」的對照表。攻擊者外洩後直接查表。 |

類比：hash 像絞肉機，肉進去、絞肉出來，無法還原。
不同點：絞肉機每次結果可能不同，hash 對同樣輸入永遠給同樣結果。

## 怎麼運作（how）

註冊：

- Step 1：使用者輸入密碼 `password123`。
- Step 2：系統產生隨機 salt，例如 `a8f3`。
- Step 3：系統計算 `hash(a8f3 + password123)`。
- Step 4：DB 只存 `salt` 和 `hash`。

登入：

- Step 1：使用者輸入密碼。
- Step 2：系統從 DB 取出這個使用者的 salt。
- Step 3：系統計算 `hash(salt + 輸入的密碼)`。
- Step 4：結果與 DB 的 hash 相同就通過。

小例子：Alice 和 Bob 的密碼都是 `password123`。`[已查證]` 下面是實際用 SHA-256 算出的結果，只列前 16 碼。

| 使用者 | salt | 存進 DB 的 hash |
|---|---|---|
| 不加 salt（兩人一樣） | 無 | `ef92b778bafe771e` |
| Alice | `a8f3` | `abf922c1a4e72358` |
| Bob | `k9x2` | `59aae79b88a2a8c4` |

只有 hash 沒有 salt 的兩個問題：

- 同密碼得到同 hash。攻擊者看得出 Alice 和 Bob 密碼相同。
- 事先算好的對照表可以直接查。

加了 salt 之後：

- 同密碼也得到不同 hash。
- 事先算好的表失效。攻擊者要針對每個使用者的 salt 重新計算。

## 容易搞錯

- `[未查證]` Hash 不是加密。加密可以解回原文，hash 不行。
- `[未查證]` Salt 不是秘密。它和 hash 一起存在 DB。攻擊者拿到 DB 時也拿到 salt。
- `[未查證]` Hash + salt 不是讓外洩變得無害。它讓攻擊者必須逐人、逐個猜測，成本大幅提高。弱密碼仍然可能被猜到。
- `[未查證]` SHA-256 只是本次示範用。它算得太快，不適合存密碼。實務上用 bcrypt、Argon2 這類刻意放慢的 hash。這個說法與 `designed-to-scale-part2.md` 一致。

## 待決與下一步

- 下一步：學 slow hash（`bcrypt` / `Argon2`）。為什麼要刻意算得慢，以及它怎麼處理 salt。

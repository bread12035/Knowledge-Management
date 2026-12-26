---
source_project: system design & code style
source_file: claude/authz-role-sharing-policy-pep-pdp-concepts.md
title: AuthZ：Role、Sharing、Policy、PEP / PDP
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: authz-role-sharing-policy-pep-pdp-concepts
aliases: [AuthZ, Authorization, 授權, RBAC, Role, Group, Sharing, Policy, PEP, PDP]
date: 2026-12-22
sources: [對話「Authorization、Sharing、Policy 介紹」, 2026-12-22]
related: [[authn-authz-every-layer-verifies-decision]], [[jwt-structure-jwks-verification-concepts]], [[case-study-3c-recycling-service-authn-authz]], [[agent-least-privilege-delegation-concepts]]
---

# AuthZ：Role、Sharing、Policy、PEP / PDP

## 一句話版本

AuthZ 回答「誰可以對哪個東西做什麼動作」。Role 和 Sharing 是資料。Policy 是讀資料後回答 allow 或 deny 的規則。

## 為什麼需要它（why）

- AuthN 只回答「你是誰」。系統還要知道「你能做什麼」。
- 如果每支 API 各寫各的 `if`，改一條規則要改很多地方，也容易漏掉。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Role | 你是哪一類人。例如 `editor` 可以做「編輯」這類動作。 |
| Group | 把人分組，權限給整組。IAM 的做法。 |
| Sharing | 把某一份資料開給某個人或某個 Group。像 Google Drive 的「共用」。 |
| Policy | 讀 Role、Group、Sharing，然後回答 allow 或 deny 的規則。 |
| PEP（Policy Enforcement Point） | 擋請求的地方。例如 BFF、backend、DB。 |
| PDP（Policy Decision Point） | 做判斷的地方。可以只是 backend 裡的一個 function。 |

類比：PEP 像大樓的閘門。PDP 像後面的門禁系統。不同點是 PDP 不一定是獨立的機器。

## 怎麼運作（how）

例子。JWT：`sub=alice, role=editor, team=data`。DB：report-7 的 owner 是 Bob，分享給 data 團隊，權限是 `viewer`。

Policy（示意）：

```
read : 你是 owner，或這份有分享給你（或你的團隊）
edit : role=editor，而且（你是 owner，或分享權限是 editor）
```

Alice 要編輯 report-7：

- Step 1：BFF（PEP）做粗檢查。`editor` 可以呼叫「編輯 report」API。放行。
- Step 2：backend（PEP）整理問題：`subject=alice, action=edit, resource=report-7`。
- Step 3：PDP 看到分享權限只有 `viewer`。回答 deny。
- Step 4：backend 回 403。DB 沒有被改。

```
if not authz.check(user, "edit", report):   # PDP 判斷
    return 403                              # PEP 執行
```

DB 的 RLS（Row-Level Security，DB 逐列決定誰能讀寫）是最後一道 PEP。

## 決定與規則

- `[決定]` 每一層都做 AuthN 與 AuthZ 檢查（使用者 2026-12-02，見 [[authn-authz-every-layer-verifies-decision]]）。
- `[建議]` 規則集中寫在一個地方（例如 `authz.check`），各 API 呼叫它。
- `[建議]` Sharing 紀錄放在 DB，不放在 JWT。理由：數量多，而且常改。

## 容易搞錯

- 「有 Role 就能碰任何一份資料」不對。Role 通常只決定動作類型。哪一份資料還要查 owner 或 Sharing。
- 「團隊有權限所以我有」是 Group。Sharing 是針對某一份資料開權限。兩者可以一起用。

## 待決與下一步

- `[待決]` PDP 做成 backend 裡的 library，還是獨立的 Policy engine（專門做判斷的服務，例如 OPA）。
- 下一步：比較上面兩種做法。

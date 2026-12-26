---
source_project: system design & code style
source_file: claude/agent-least-privilege-delegation-concepts.md
title: Agent 的最小權限與代理（Delegation）
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: agent-least-privilege-delegation-concepts
aliases: [Least Privilege, 最小權限, Delegation, 委派, 代理人, Impersonation, 冒充, act claim, RFC 8693, token exchange]
date: 2026-12-22
sources: [對話「Authorization、Sharing、Policy 介紹」, 2026-12-22]
related: [[authz-role-sharing-policy-pep-pdp-concepts]], [[mcp-authn-architecture-and-server-build-pattern]], [[authn-authz-every-layer-verifies-decision]], [[always-on-agent-operation-tool-tier-memory-auth-pattern]]
---

# Agent 的最小權限與代理（Delegation）

## 一句話版本

Agent 用自己的身分代表使用者做事。它只拿這次任務需要的權限，而且很快過期。

## 為什麼需要它（why）

- Token 可能被偷。程式可能有 bug。Agent 可能被 prompt injection（資料裡藏指令，騙 agent 照做）。
- 權限越大，出事時的損害越大。
- 如果 agent 直接用使用者的 token，系統分不出是本人還是 agent。系統也無法只限制 agent。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Least Privilege | 只給工作需要的權限，只給需要的時間。 |
| 預設 deny | Policy 沒有明確允許的動作，一律拒絕。 |
| Delegation | Agent 用自己的身分行動。Token 寫明它代表誰。 |
| Impersonation | Token 看起來就是使用者本人，看不出有 agent。 |
| `act`（actor claim） | Token 裡記錄「實際是誰在做」的欄位（RFC 8693）。 |
| Token exchange | 拿原本的 token，向身分服務換一個範圍更小的新 token。 |

檢查權限問三件事：可以做什麼動作？可以碰哪些資料？可以用多久？

類比：Delegation 像委託書，櫃台知道代辦人和委託人各是誰。不同點是 token 會過期，範圍由系統檢查。

## 怎麼運作（how）

示意的 token 內容：

```
sub   : alice                    ← 代表誰
act   : {sub: report-agent}      ← 實際是誰在做
scope : report:read              ← 這次能做什麼
aud   : report-api               ← 只能給誰用
exp   : 10 分鐘後
```

`scope` 只說動作。限定「只有 report-7」需要 Policy 或 token 裡另外的欄位來表達。

例子：Alice 請 `report-agent` 摘要 report-7。

- Step 1：系統看任務，只需要讀 report-7。
- Step 2：agent 用自己的身分加上 Alice 的 token，換一個只能讀、10 分鐘過期的 token。
- Step 3：agent 帶新 token 呼叫 `report-api`。
- Step 4：PDP 檢查 Alice 可不可以讀，也檢查 agent 可不可以讀。兩個都 yes 才 allow。
- Step 5：audit log 記下「report-agent 代表 alice 讀了 report-7」。

失敗的例子：report 裡藏了「刪掉 report-7」。Agent 呼叫 delete。Token 沒有 delete 權限。PDP 回 deny。

## 決定與規則

- `[建議]` Agent 的實際權限 = 使用者權限與 agent 權限的交集。這要由 Policy 實作，不是 token exchange 自動做到的。
- `[建議]` Agent 不直接拿使用者的全部權限。

## 容易搞錯

- 「agent 代表我，所以能做我能做的全部事」不對。還要受 agent 自己的權限和這次任務限制。

## 待決與下一步

- `[未查證]` `act` 欄位的定義來自 RFC 8693，這次沒有打開原文核對。
- `[未查證]` 使用中的 Keycloak 版本能不能自動放入 `act`。實作前要確認。
- 下一步：agent 在沒有使用者在線時要用誰的身分（例如 always-on 維運 agent）。

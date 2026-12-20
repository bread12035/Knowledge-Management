---
id: red-team-eval-x-every-layer-authn-authz
title: Red team 測洩漏 ↔ 每層驗證授權（Red team eval × Every layer authn/authz）
type: bridge
summary: 零容忍的資料洩漏不能靠測試保證，要靠每一層的權限強制；Red Team 的「角色 × 資料領域」矩陣與 canary 是用來驗證那些權限真的擋住，兩者是強制與驗證的分工
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/error-analysis-and-red-team-pattern.md#怎麼運作（how）, raw/ai-new-tech/error-analysis-and-red-team-pattern.md#容易搞錯 / 失敗診斷, raw/system-design/authn-authz-every-layer-verifies-decision.md#2, raw/system-design/authn-authz-every-layer-verifies-decision.md#3]
evidence: [使用者決定, 討論結論, 我的判斷]
related: [red-team-eval, every-layer-authn-authz, mcp-server-auth]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# Red team 測洩漏 ↔ 每層驗證授權

> 零容忍的資料洩漏不能靠測試保證，要靠每一層的權限強制；Red Team 的「角色 × 資料領域」矩陣與 canary 是用來驗證那些權限真的擋住，兩者是強制與驗證的分工

## 對照
| | AI new tech：[[red-team-eval]] | System design：[[every-layer-authn-authz]] |
| --- | --- | --- |
| 解決的問題 | 上線前沒有真實失敗 trace，不知道 agent 會不會跨領域洩漏 {討論結論} | 只有一道門時，Gateway 被繞過或漏寫 `WHERE` 就沒有第二道防線 {討論結論} |
| 機制 | 「角色 × 資料領域」矩陣每格產生直接、間接、多輪、prompt injection 攻擊；用 tool-call log 與 canary 自動評分 {討論結論} | 每層自己驗 token（AuthN），授權越往後越細：scope → 業務規則 → RLS 逐列過濾 {使用者決定} |
| 代價 / 限制 | 沒找到失敗不代表安全；300 題全過時失敗率上界仍約 1% {討論結論}{我的判斷} | Keycloak audience、scope、token exchange 設定；每個服務都要驗證程式 {討論結論} |

## 共同原理
- 都把 LLM 當成不可信的一方：它可能被 prompt injection 說服去要別人的資料 {討論結論}
- 都以「角色能看到哪些資料」為單位思考：Red Team 的矩陣格子，就是授權規則的一格 {我的判斷}

## 差異
- 性質：權限強制是預防，在每次請求時擋住；Red Team 是抽樣驗證，只能證明「找到的洞」存在 {我的判斷}
- 失敗時：權限層漏了，下一層還能擋（RLS 回 0 列）；Red Team 漏了，沒有人會知道 {我的判斷}

## 在設計中怎麼用
- 用授權規則表產生 Red Team 矩陣：每一條「角色 X 不能看 Y」就是一格攻擊目標，canary 放在 Y 的資料裡 {我的判斷}
- Red Team 找到的洩漏先問「是哪一層沒擋」，修在權限層，再把該題放進必須全過的護欄集；不要只改 prompt {我的判斷}

## 相關
- [[red-team-eval]]：攻擊矩陣與 canary
- [[every-layer-authn-authz]]：每層驗證與逐列過濾
- [[mcp-server-auth]]：LLM 呼叫工具時的 token 與 scope

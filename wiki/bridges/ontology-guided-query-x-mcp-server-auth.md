---
id: ontology-guided-query-x-mcp-server-auth
title: Palantir 的受限工具 ↔ MCP server 的薄轉接層
type: bridge
summary: 兩邊都不讓 LLM 直接碰資料：LLM 只決定呼叫哪個包好的工具，讀、算、改由程式執行並檢查權限；改動類動作可要求人確認
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/ontology-hands-on-examples.md#3, raw/ai-new-tech/ontology-hands-on-examples.md#7, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#7, raw/system-design/mcp-authn-architecture-and-server-build-pattern.md#8]
evidence: [討論結論, 我的判斷]
related: [ontology-guided-query, mcp-server-auth, deterministic-over-llm, state-transition-authz, dreaming-x-web-content-acquisition]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# Palantir 的受限工具 ↔ MCP server 的薄轉接層

> 兩邊都不讓 LLM 直接碰資料：LLM 只決定呼叫哪個包好的工具，讀、算、改由程式執行並檢查權限；改動類動作可要求人確認

## 對照
| | AI new tech：[[ontology-guided-query]] | System design：[[mcp-server-auth]] |
| --- | --- | --- |
| 解決的問題 | agent 自己寫查詢會查錯表、用錯欄位；直接改資料很危險 {討論結論} | LLM 可能被 prompt injection，不能拿 token、不能自己決定權限 {討論結論} |
| 機制 | LLM 只能要求平台執行工具：data（查）、logic（算）、action（改）；action 可設成先由使用者確認 {討論結論} | MCP server 是 backend 上的薄轉接層：tool 少而清楚、回傳小、不開放原始 SQL；每個 tool 的 scope 由 server 檢查 {討論結論} |
| 代價 / 限制 | 限制多，能做的事受工具清單限制 {討論結論} | 要維護 tool 清單與 scope 對應 {討論結論} |

## 共同原理
- LLM 只做「選擇」，不做「執行」：它決定呼叫哪個工具與參數，真正讀寫資料的是程式 {討論結論}{我的判斷}
- 工具就是權限邊界：開放哪些工具決定了 LLM 最多能做什麼；不開放原始 SQL 或 UPDATE，就不必擔心它寫出不該寫的語句 {討論結論}{我的判斷}
- 會改變狀態的動作和讀取分開，可以單獨要求確認或更嚴格的權限 {討論結論}
- 工具說明是寫給 LLM 讀的入口：Palantir 的 ontology 說明有哪些物件與關係，MCP 的 docstring 說明做什麼、何時用 {討論結論}{我的判斷}

## 差異
- Palantir 的工具建在 ontology 上，物件與關係是先定義好的業務概念；MCP server 包的是既有 backend 函式，沒有共同的語意層 {我的判斷}
- 使用者目前的 query agent 是「讀 ontology 自己寫 SQL」，比 Palantir 的工具式彈性大，但權限要靠 DB 層（RLS、唯讀帳號）兜底 {討論結論}{我的判斷}
- MCP 的授權明確落在 OAuth token 與 scope；Palantir 的 action 確認是平台層設定 {討論結論}

## 在設計中怎麼用
- 讓 agent 讀資料：可以讓它依 ontology 寫查詢，但要有形式檢查（類型、關係、方向）並用唯讀帳號加 RLS 執行。
- 讓 agent 改資料：一律包成 action 工具，由程式檢查權限與狀態轉換（[[state-transition-authz]]），需要時要求人確認；不讓它產生 UPDATE。
- 兩者都把 LLM 當不可信的一方（[[dreaming-x-web-content-acquisition]]）。

## 相關
- [[ontology-guided-query]]、[[mcp-server-auth]]：兩端的細節
- [[deterministic-over-llm]]：執行與檢查交給程式
- [[state-transition-authz]]：改資料時的權限檢查
- [[dreaming-x-web-content-acquisition]]：LLM 是不可信的一方

---
id: interface-protocols
title: Jinja、OpenAPI、GraphQL、MCP、A2A 各管什麼（Interface protocols）
type: concept
summary: 五者都在約定兩方怎麼溝通，但種類不同：Jinja 是工具、OpenAPI 是描述檔、GraphQL 是介面、MCP 與 A2A 是協定；LLM 只讀寫文字，協定格式給 framework 讀，說明文字給 LLM 讀
domains: [system-design]
sources: [raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md#1, raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md#2, raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md#3, raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md#4, raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md#5, raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md#6, raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md#7]
evidence: [討論結論]
related: [mcp-server-auth, bff-token-handler, ontology-guided-query-x-mcp-server-auth]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# Jinja、OpenAPI、GraphQL、MCP、A2A 各管什麼（Interface protocols）

> 五者都在約定兩方怎麼溝通，但種類不同：Jinja 是工具、OpenAPI 是描述檔、GraphQL 是介面、MCP 與 A2A 是協定；LLM 只讀寫文字，協定格式給 framework 讀，說明文字給 LLM 讀

## 重點
- Interface 是對方能做什麼（REST API、GraphQL）；protocol 是訊息的格式與順序規則（MCP、A2A）；description 是把介面寫成檔案（OpenAPI）；Jinja 只填模板，不負責溝通 {討論結論}
- LLM 只讀寫文字，真的去解析與呼叫的是 framework；所以協定格式給 framework 讀，協定裡的說明文字（tool `description`、Agent Card）給 LLM 讀 {討論結論}
- MCP 解決每個 agent 接每個工具都要寫專用程式：工具方做一次 MCP server，所有支援的 agent 都能用；只有一個 agent、一兩個工具時直接 function calling 比較快 {討論結論}
- A2A 解決不同公司或框架的 agent 不知道對方會什麼：每個 agent 公開 Agent Card（`name`、`description`、`url`、`skills`），長任務用 `taskId` 追 `working` → `completed` {討論結論}

## 細節
| | 解決什麼 | 不適合 {討論結論} |
| --- | --- | --- |
| Jinja | 大部分固定、少部分會變的文字（prompt、email、設定檔），`{{ }}`、`{% for %}` | 邏輯很複雜時直接寫程式 |
| OpenAPI | 用 YAML / JSON 列 REST API 的路徑、參數、回應；可產生文件與 SDK、Gateway 可檢查請求；FastAPI 自動產生 `/openapi.json` | 程式內部函式呼叫 |
| GraphQL | 一個入口，前端指定要哪些欄位；手機與網頁欄位不同、一次拿多種資料、做 BFF | 簡單 CRUD（快取難、要多寫 resolver） |
| MCP | agent ↔ 工具：JSON-RPC，server 提供 tools、resources、prompts；工具定義 `name`、`description`、`inputSchema` | 一個 agent 一兩個工具 |
| A2A | agent ↔ agent：讀 Agent Card 決定交辦什麼 | — |

- MCP 最新穩定版（2026-07-28）移除了 initialize handshake 與 protocol session，協定變成 stateless；很多舊教學還在講舊的 session 流程 {討論結論}

## 在設計中怎麼用
- 寫 MCP tool 或 Agent Card 的說明時，把它當成給 LLM 的入口文字：做什麼、何時用、參數意思、回傳什麼（[[mcp-server-auth]]）。
- 選介面：前後端分開開發 → 先寫 OpenAPI；不同畫面要不同欄位 → GraphQL / BFF（[[bff-token-handler]]）；agent 接多個工具 → MCP。

## 相關
- [[mcp-server-auth]]：MCP server 的驗證與 tool 設計
- [[bff-token-handler]]：BFF 是 GraphQL 的常見用法之一
- [[ontology-guided-query-x-mcp-server-auth]]：LLM 只透過工具碰資料

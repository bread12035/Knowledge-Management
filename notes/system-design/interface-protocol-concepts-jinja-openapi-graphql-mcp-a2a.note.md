---
raw: raw/system-design/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md
raw_sha256: a1806376bd07a5a574ad60381e9e95c6aa47820f5f4381c89dc9924a61936584
source: system-design
title: 介面與協定概念速查表：Jinja、OpenAPI、GraphQL、MCP、A2A
generated: 2026-12-20
---
# 介面與協定概念速查表：Jinja、OpenAPI、GraphQL、MCP、A2A（note）

## 一句話
Jinja、OpenAPI、GraphQL、MCP、A2A 都在約定「兩方怎麼溝通」，但種類不同（工具、描述檔、介面、協定）；LLM 只讀寫文字、由 framework 真的去解析與呼叫，所以協定格式給 framework 讀，協定裡的說明文字給 LLM 讀。

## 主張
證據標記對照：原文是學習筆記（總覽，整理日期 2026-12-07），沒有證據標記，一律標 {討論結論}。原文說明例子是簡化版、欄位名稱不一定和正式規格相同，營收數字「只是示意」；這些例子值不當作規格。§5、§6 的版本狀態原文在 §11 列出來源（Linux Foundation 新聞稿 2026-04-09、modelcontextprotocol.io 規格與 2026-07-28 blog），但原文未逐條標記，仍標 {討論結論}。原文沒有使用者決定。

### §1 先看全貌
- 五者都在解決「兩個東西要合作，先約好怎麼溝通」：Jinja 程式→文字、OpenAPI 開發者↔REST API、GraphQL 前端→後端、MCP Agent→工具/資料、A2A Agent→Agent {討論結論} (§1)
- Interface（介面）是對方「能做什麼」，例如 REST API、GraphQL {討論結論} (§1)
- Protocol（協定）是訊息的格式和順序規則，例如 MCP、A2A {討論結論} (§1)
- Description（描述檔）是把介面寫成一份檔案，例如 OpenAPI {討論結論} (§1)
- Jinja 不是介面，只填模板，不負責兩邊溝通 {討論結論} (§1)

### §2 Jinja（template engine）
- Jinja 解決「大部分固定、少部分會變」的文字產生（prompt、email、設定檔），取代手動拼字串 {討論結論} (§2)
- 作法是把會變的地方寫成 `{{ }}`（迴圈用 `{% for %}`），執行時填值 {討論結論} (§2)
- 使用情境：組 LLM prompt（固定指令 + 會變的文件與問題）、產生 HTML（如 Flask 網頁模板）、產生設定檔或 SQL；dbt 與 Airflow 內部都用 Jinja {討論結論} (§2)
- 邏輯很複雜時不適合用 Jinja，直接寫程式比較清楚 {討論結論} (§2)

### §3 OpenAPI（API description spec）
- OpenAPI 用一份 YAML / JSON 列出 REST API 的路徑、參數、回應格式，解決前端不知道 API 長相、靠口頭說明出錯的問題 {討論結論} (§3)
- 工具可從 OpenAPI 自動產生 API 文件頁面與各語言 client SDK {討論結論} (§3)
- 前後端可先寫好 API 約定再同時開發 {討論結論} (§3)
- API Gateway 可用 OpenAPI 檢查請求格式，擋掉不合規的呼叫 {討論結論} (§3)
- OpenAPI 可讓 Agent 或工具知道某個 API 怎麼呼叫 {討論結論} (§3)
- OpenAPI 不適合描述程式內部的函式呼叫 {討論結論} (§3)
- FastAPI 會自動產生 OpenAPI 檔，放在 `/openapi.json` {討論結論} (§3)

### §4 GraphQL（query language for APIs）
- GraphQL 解決 REST 每個路徑回傳固定欄位的問題：只要名字卻拿整包、要同時拿用戶與訂單需打兩次（例如 `/users/1` 與 `/users/1/orders`） {討論結論} (§4)
- 作法是只有一個入口，前端寫 query 指定要哪些欄位；沒要的欄位（如 email）後端就不回 {討論結論} (§4)
- 使用情境：手機與網頁需要的欄位不同、一個畫面一次請求拿多種資料、做 BFF（Backend for Frontend）把多個服務合成一個入口 {討論結論} (§4)
- 簡單 CRUD 不適合 GraphQL：快取比較難做，後端要多寫 resolver {討論結論} (§4)

### §5 MCP（Model Context Protocol）
- MCP 解決每個 Agent 接 Slack、資料庫、檔案系統都要寫專用程式碼的問題 {討論結論} (§5)
- 作法：工具方做成 MCP server，Agent 當 client，用 JSON-RPC 訊息溝通；server 提供 tools、resources、prompts {討論結論} (§5)
- 工具方只寫一次 MCP server，所有支援 MCP 的 Agent 都能用；也可把內部系統包成工具讓 Agent 呼叫 {討論結論} (§5)
- 只有一個 Agent、一兩個工具時不適合 MCP，直接寫 function calling 比較快 {討論結論} (§5)
- MCP 最新穩定版是 2026-07-28 版，移除了 initialize handshake 和 protocol session，協定變成 stateless {討論結論} (§5)
- 陷阱：很多舊教學還在講舊的 session 流程 {討論結論} (§5)
- 工具定義含 `name`、`description`、`inputSchema`；呼叫用 `"method": "tools/call"` 帶 `name` 與 `arguments`，回應是 `content` 陣列（例：`get_revenue`，ticker、quarter） {討論結論} (§5)

### §6 A2A（Agent2Agent Protocol）
- A2A 解決不同公司或框架做的 Agent 彼此不知道對方會什麼、怎麼交辦任務的問題 {討論結論} (§6)
- 作法：每個 Agent 公開一張 Agent Card 寫明能力（`name`、`description`、`url`、`skills`），別的 Agent 讀卡後發出 task {討論結論} (§6)
- Task 可以很久才完成，先回 `status: working`、完成後回 `status: completed` 與 `result`，用 `taskId` 追蹤狀態 {討論結論} (§6)
- 使用情境：不同團隊用不同框架的 Agent 互相合作、把子任務交給另一家公司或部門的 Agent、長任務追蹤 {討論結論} (§6)
- 同一個框架裡的 sub-agent 不適合用 A2A，框架內建方式就夠 {討論結論} (§6)
- A2A 已發布 1.0 版（第一個穩定規格），由 Linux Foundation 管理 {討論結論} (§6, §11)

### §7 誰讀它：LLM 還是 framework
- 規則：LLM 只讀文字、只輸出文字；讀檔、解析 JSON、發網路請求全部是 framework（程式）在做 {討論結論} (§7)
- Jinja：framework 讀模板填值，LLM 只看到填好的結果，看不到 `{{ }}` {討論結論} (§7)
- OpenAPI：framework 用整份檔案產生文件、client、做驗證；LLM 通常只看到轉換後的工具描述，因為整份檔案常常太長 {討論結論} (§7)
- GraphQL：LLM 可以讀 schema 並寫出 query，執行仍由程式做 {討論結論} (§7)
- MCP：framework 處理 JSON-RPC 訊息；LLM 看到工具的名稱、說明、參數格式 {討論結論} (§7)
- A2A：framework 讀 Agent Card、送 task、追蹤狀態；LLM 看到其他 Agent 的名稱和技能說明，用來決定交給誰 {討論結論} (§7)
- MCP 資料流 Step 1–6：framework 向 server 要工具清單 → 把說明放進 prompt → LLM 輸出「呼叫 `get_revenue`，ticker=TSM，quarter=2026Q3」的文字 → framework 組成 `tools/call` 送出 → server 回結果、framework 轉成文字給 LLM → LLM 寫最後回答 {討論結論} (§7 Step 1–6)
- 分工：LLM 決定要呼叫什麼，framework 真的去呼叫；A2A 也是同樣分工 {討論結論} (§7)
- 協定格式給 framework 讀，協定裡的說明文字給 LLM 讀；工具 `description` 寫得好不好，直接影響 LLM 會不會選對工具 {討論結論} (§7)

### §8 怎麼串起來
- 「財報問答」系統的組合：OpenAPI 描述後端 REST API、GraphQL（選用）讓前端自由取欄位、Jinja 組 LLM prompt、MCP 讓 Agent 查資料庫和文件、A2A 把法律問題交給別的團隊的 Agent {討論結論} (§8)

### §9 常見混淆
- MCP 管 agent 對 tool，A2A 管 agent 對 agent；兩者互補，不是競爭關係 {討論結論} (§9, §11)
- OpenAPI 不是介面本身，是 REST 介面的說明書 {討論結論} (§9)
- Jinja 不是協定，是模板工具 {討論結論} (§9)
- 簡單情境不一定需要這些協定；一個 Agent 加一兩個工具，function calling 就夠 {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- wiki：mcp-server-auth（MCP server 的認證與授權；原文 §10 指向 MCP 認證架構文件）、identity-and-access（topic）、ontology-guided-query-x-mcp-server-auth（LLM 只決定呼叫哪個工具、程式執行，與 §7 分工相同）、ontology-guided-query（包好的工具給 agent 呼叫）、deterministic-over-llm（解析與呼叫交給程式、LLM 只做判斷）、gateway-authn-service-authz（Gateway 用 OpenAPI 檢查請求格式）、bff-token-handler（GraphQL 當 BFF 入口）、event-vs-api（介面選擇的另一個面向）、web-content-acquisition（官方 API 優先的取得順序；原文 §10 指向 HTTP API 與 HTML 抓取文件）、agent-orchestration-patterns（A2A 委派與 sub-agent）、progressive-disclosure（整份 OpenAPI 太長，只給 LLM 轉換後的工具描述）
- system-design raw：mcp-authn-architecture-and-server-build-pattern、http-api-vs-html-curl-cloudflare-bot-policy（原文 §10 相關文件）
- ai-new-tech 概念：tool use / function calling 與工具 description 品質（影響選對工具）、multi-agent 委派（A2A ↔ agent orchestration）、prompt 組裝與 injected context（Jinja 組 prompt）、agent harness 中 framework 與 LLM 的分工

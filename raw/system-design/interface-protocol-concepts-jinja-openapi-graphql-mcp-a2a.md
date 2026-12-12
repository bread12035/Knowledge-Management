---
source_project: system design & code style
source_file: claude/interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a.md
title: 介面與協定概念速查表：Jinja、OpenAPI、GraphQL、MCP、A2A
first_exported: 2026-12-13
updated: 2026-12-13
---
# 介面與協定概念速查表：Jinja、OpenAPI、GraphQL、MCP、A2A

> 學習筆記（總覽）。每個名詞只放「解決的問題」、「作法」、「使用情境」和「小例子」。
> 例子是簡化版，欄位名稱不一定和正式規格完全相同。
> 整理日期：2026-12-07。

## 1. 先看全貌

這五個東西都在解決同一個問題：兩個東西要合作，必須先約好「怎麼溝通」。

| 名稱 | 種類 | 誰對誰說話 | 一句話 |
|---|---|---|---|
| Jinja | 工具（template engine） | 程式 → 文字 | 把變數填進文字模板 |
| OpenAPI | 描述檔（description） | 開發者 ↔ REST API | 用一份檔案描述 API 長相 |
| GraphQL | 介面 + 查詢語言 | 前端 → 後端 | 前端自己指定要哪些欄位 |
| MCP | 協定（protocol） | Agent → 工具 / 資料 | Agent 呼叫外部工具的標準 |
| A2A | 協定（protocol） | Agent → Agent | Agent 之間互相委派任務的標準 |

三種「種類」的差別：

- **Interface（介面）**：對方「能做什麼」。例如 REST API、GraphQL。
- **Protocol（協定）**：訊息的格式和順序規則。例如 MCP、A2A。
- **Description（描述檔）**：把介面寫成一份檔案。例如 OpenAPI。

Jinja 不是介面。它只填模板，不負責兩邊溝通。

## 2. Jinja（template engine）

- **解決的問題**：常要產生「大部分固定、少部分會變」的文字，例如 prompt、email、設定檔。手動拼字串很亂。
- **作法**：會變的地方寫成 `{{ }}`，執行時填值。
- **使用情境**：
  - 組 LLM prompt：固定指令 + 會變的文件和問題。
  - 產生 HTML 頁面（如 Flask 的網頁模板）。
  - 產生設定檔或 SQL。dbt 和 Airflow 內部都用 Jinja。
- **不適合**：邏輯很複雜時。這時直接寫程式比較清楚。

**例子**

模板：
```jinja
你是{{ role }}。
參考資料：
{% for d in docs %}- {{ d.title }}
{% endfor %}
問題：{{ question }}
```

資料：
```python
{"role": "財報分析師",
 "docs": [{"title": "Q3 法說會"}, {"title": "Q2 法說會"}],
 "question": "毛利率變化？"}
```

輸出：
```
你是財報分析師。
參考資料：
- Q3 法說會
- Q2 法說會
問題：毛利率變化？
```

## 3. OpenAPI（API description spec）

- **解決的問題**：後端寫好 API，前端不知道有哪些路徑、要傳什麼。靠口頭說明會出錯。
- **作法**：寫一份 YAML / JSON，列出路徑、參數、回應格式。工具可以用它自動產生文件和 client code。
- **使用情境**：
  - 前後端分工：先寫好 API 約定，兩邊同時開發。
  - 自動產生 API 文件頁面和各語言的 client SDK。
  - API Gateway 用它檢查請求格式，擋掉不合規的呼叫。
  - 讓 Agent 或工具知道「這個 API 怎麼呼叫」。
- **不適合**：程式內部的函式呼叫。

**例子**

```yaml
paths:
  /users/{id}:
    get:
      parameters:
        - name: id
          in: path
          required: true
          schema: { type: integer }
      responses:
        "200":
          content:
            application/json:
              schema:
                type: object
                properties:
                  name: { type: string }
```

- 前端讀這份檔案，就知道要呼叫 `GET /users/1`。
- 回應會是 `{"name": "Ann"}`。
- FastAPI 會自動產生這份檔案，放在 `/openapi.json`。

## 4. GraphQL（query language for APIs）

- **解決的問題**：REST 的每個路徑回傳固定欄位。只要名字，卻拿到整包資料。要同時拿用戶和訂單，就要打兩次。
- **作法**：只有一個入口。前端寫 query，說明「我要哪些欄位」。
- **使用情境**：
  - 手機 App 和網頁需要的欄位不同，不想為每個畫面寫一個 API。
  - 一個畫面要同時拿用戶、訂單、商品，一次請求就夠。
  - 做 BFF（Backend for Frontend），把後面好幾個服務合成一個入口。
- **不適合**：簡單的 CRUD。GraphQL 的快取比較難做，後端也要多寫 resolver。

**例子**

前端送出：
```graphql
{
  user(id: 1) {
    name
    orders { total }
  }
}
```

後端回：
```json
{"data": {"user": {"name": "Ann", "orders": [{"total": 50}]}}}
```

- 前端沒要 email，後端就不會回 email。
- 用 REST 可能要打 `/users/1` 和 `/users/1/orders` 兩次。

## 5. MCP（Model Context Protocol）

- **解決的問題**：每個 Agent 都要接 Slack、資料庫、檔案系統。每接一個都要寫專用程式碼。
- **作法**：工具方做成 MCP server，Agent 當 client，用 JSON-RPC 訊息溝通。server 提供 tools、resources、prompts。
- **使用情境**：
  - 讓 Claude 或自己的 Agent 查公司資料庫、讀 Google Drive、發 Slack 訊息。
  - 工具方只寫一次 MCP server，所有支援 MCP 的 Agent 都能用。
  - 把內部系統包成工具，讓 Agent 呼叫。
- **不適合**：只有一個 Agent、一兩個工具時。直接寫 function calling 比較快。
- **版本狀態**：最新穩定版是 2026-07-28 版。這版移除了 initialize handshake 和 protocol session，讓協定變成 stateless。很多舊教學還在講舊的 session 流程。

**例子**

Server 公開一個工具：
```json
{"name": "get_revenue",
 "description": "查某公司某季營收",
 "inputSchema": {"properties": {"ticker": {"type": "string"},
                                "quarter": {"type": "string"}}}}
```

Agent 呼叫：
```json
{"method": "tools/call",
 "params": {"name": "get_revenue",
            "arguments": {"ticker": "TSM", "quarter": "2026Q3"}}}
```

Server 回：
```json
{"content": [{"type": "text", "text": "營收 233 億美元"}]}
```

（數字只是示意。）

## 6. A2A（Agent2Agent Protocol）

- **解決的問題**：不同公司或框架做的 Agent 想合作，但彼此不知道對方會什麼、怎麼交辦任務。
- **作法**：每個 Agent 公開一張 Agent Card，寫明自己的能力。別的 Agent 讀卡後，發出 task 給它。
- **使用情境**：
  - 不同團隊各自做了 Agent，用不同框架，想讓它們互相合作。
  - 一個 Agent 要把子任務交給另一家公司或另一個部門的 Agent。
  - 任務很久才完成，需要追蹤狀態。
- **不適合**：同一個框架裡的 sub-agent。框架內建的方式就夠了。
- **版本狀態**：A2A 已發布 1.0 版（第一個穩定規格），由 Linux Foundation 管理。

**例子**

法務 Agent 公開 Agent Card：
```json
{"name": "legal-agent",
 "description": "審查合約條款",
 "url": "https://legal.example.com/a2a",
 "skills": [{"id": "review_contract"}]}
```

財務 Agent 讀卡後，送出 task：
```json
{"skill": "review_contract",
 "input": "請審查附件合約的付款條款"}
```

法務 Agent 先回狀態：
```json
{"taskId": "t-1", "status": "working"}
```

完成後再回：
```json
{"taskId": "t-1", "status": "completed",
 "result": "第 5 條付款期限過短，建議改為 60 天"}
```

## 7. 誰讀它：LLM 還是 framework？

規則：**LLM 只讀文字、只輸出文字。** 讀檔、解析 JSON、發網路請求，全部是 framework（程式）在做。

| 名稱 | Framework 讀什麼 | LLM 會看到什麼 |
|---|---|---|
| Jinja | 讀模板，填值 | 只看到填好的結果。`{{ }}` 看不到 |
| OpenAPI | 讀整份檔案，用來產生文件、client、做驗證 | 通常只看到轉換後的工具描述。整份檔案常常太長 |
| GraphQL | 執行 query，回傳資料 | 可以讀 schema，並寫出 query。執行仍由程式做 |
| MCP | 處理 JSON-RPC 訊息、收發結果 | 看到工具的名稱、說明、參數格式 |
| A2A | 讀 Agent Card、送 task、追蹤狀態 | 看到其他 Agent 的名稱和技能說明，用來決定交給誰 |

**MCP 的資料流動**

- Step 1：Framework 向 MCP server 要工具清單。得到 `get_revenue`，說明是「查某公司某季營收」。
- Step 2：Framework 把這段說明放進 LLM 的 prompt。LLM 看到的是一段文字。
- Step 3：使用者問「台積電 Q3 營收多少？」LLM 輸出文字：「呼叫 `get_revenue`，ticker=TSM，quarter=2026Q3」。
- Step 4：Framework 讀懂這段輸出，組成 MCP 的 `tools/call` 訊息，送給 server。
- Step 5：Server 回結果。Framework 把結果轉成文字，交給 LLM。
- Step 6：LLM 用結果寫出最後回答。

LLM 做的是「決定要呼叫什麼」。Framework 做的是「真的去呼叫」。A2A 也是同樣的分工。

重點：協定的格式是給 framework 讀的。協定裡的「說明文字」是給 LLM 讀的。工具的 `description` 寫得好不好，直接影響 LLM 會不會選對工具。

## 8. 怎麼串起來

用「財報問答」系統當例子：

- **OpenAPI**：描述後端的 REST API。
- **GraphQL**：（選用）讓前端自由取欄位。
- **Jinja**：組出給 LLM 的 prompt。
- **MCP**：讓 Agent 能查資料庫和文件。
- **A2A**：讓這個 Agent 能把法律問題交給別的團隊的 Agent。

## 9. 常見混淆

- MCP 管 agent 對 tool，A2A 管 agent 對 agent。兩者互補，不是競爭關係。
- OpenAPI 不是介面本身，是 REST 介面的說明書。
- Jinja 不是協定。它是模板工具。
- 簡單情境不一定需要這些協定。一個 Agent 加一兩個工具，function calling 就夠。

## 10. 相關文件

- `claude/mcp-authn-architecture-and-server-build-pattern.md`：MCP 的認證架構與 server 建置方式。
- `claude/http-api-vs-html-curl-cloudflare-bot-policy.md`：HTTP API 與 HTML 抓取的差別。

## 11. 來源

- A2A 1.0 與 MCP 互補：Linux Foundation 新聞稿（2026-04-09），a2a-protocol.org
- MCP 2026-07-28 規格：modelcontextprotocol.io/specification/latest、blog.modelcontextprotocol.io/posts/2026-07-28/

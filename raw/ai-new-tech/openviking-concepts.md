---
source_project: AI new tech & studies
source_file: claude/openviking-concepts.md
title: OpenViking：給 AI agent 的 context database
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: openviking-concepts
aliases: [OpenViking, viking://, context database, 上下文資料庫, volcengine OpenViking, L0 L1 L2 分層載入, ov compile]
date: 2026-12-15
updated: [2026-12-16 L0/L1 大小改為官方字元數；檢索細節移到 [[openviking-retrieval-concepts]]]
sources: [OpenViking 介紹（glance-first）, 2026-12-15; https://github.com/volcengine/OpenViking; https://docs.openviking.ai/en/concepts/07-retrieval; https://docs.openviking.ai/en/concepts/08-session; https://www.mintlify.com/volcengine/OpenViking/api/filesystem/link]
related: [[dream-knowledge-pipeline-pattern]], [[Anthropic Agent Memory 整理指南]], [[Ontology 與 Knowledge Graph 指南]], [[Structure of agent system]], [[openviking-retrieval-concepts]], [[openviking-l0-l1-improvement-pattern]]
---

# OpenViking：給 AI agent 的 context database

## 一句話版本

OpenViking 把 agent 的記憶、文件、技能放進同一個虛擬檔案系統（`viking://`）。每個目錄有 L0、L1、L2 三層內容。agent 由淺入深地讀。`[已查證]`

## 為什麼需要它（why）

以下是官方 README 的自述。`[已查證]`，但屬於廠商說法。

- 記憶在程式碼裡、資源在向量庫、技能四散，難以統一管理。
- 長任務會產生大量 context。直接截斷或壓縮會丟資訊。
- 傳統 RAG 是平面儲存，缺少全局視角。
- RAG 的檢索像黑箱，出錯時很難查。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| context database | 給 agent 用的上下文資料庫 |
| `viking://` URI | 每筆資料的路徑，像檔案路徑 |
| resources / memories / skills | 三種 context：文件與程式碼、使用者偏好與經驗、怎麼做事 |
| L0 | `.abstract.md`，一句話摘要。目錄層級。官方預設 256 字元（舊版寫的約 100 token 是第三方數字） |
| L1 | `.overview.md`，結構與重點。目錄層級。官方預設 4000 字元（舊版寫的約 2k token 是第三方數字） |
| L2 | 原始檔，要用時才讀 |
| session | 一段對話。commit 後歸檔，並抽取長期記憶 |
| relation | 兩個 URI 之間有方向的連結，附 reason。用 `link()` 建立 |
| `ov compile` | 啟用 VikingBot 後，把原始資料編成 wiki、knowledge graph 或報告 |

## 怎麼運作（how）

**管理資料**
Step 1：`ov add-resource <url>`，回傳 `task_id`。
Step 2：背景處理，為目錄產生 L0 與 L1。
Step 3：資料以 `viking://` 路徑存放，可限定使用者與專案範圍。

**檢索**
Step 1：選入口。`find` 跑單一查詢，不看 session，不 rerank。`search` 會看 session 內容。
Step 2：`search` 在 session 有內容且開啟 `retrieval.enable_intent` 時，先做意圖分析，拆成零到多個查詢。每個查詢帶類型（MEMORY、RESOURCE、SKILL）。
Step 3：做全域向量搜尋，可縮到某個目錄子樹。
Step 4：`search` 且有 reranker 時，先多召回一倍，再 rerank 回 `limit` 筆。`find` 不 rerank。
Step 5：回傳 URI、層級、abstract、分數。之後 agent 怎麼讀 L0、L1、L2，文件沒寫規則。細節見 [[openviking-retrieval-concepts]]。

小例子（示意）：
- 輸入：`find "token 過期怎麼處理"`，範圍是 `viking://resources/my-project/`。
- 輸出：幾筆 `uri + level + abstract + score`。agent 讀 abstract 後，再決定要不要開原檔。

**資料生命週期（session）**
Step 1：`create_session`，再 `add_message` 記錄對話。
Step 2：`commit` 的同步階段：把訊息歸檔成 `messages.jsonl`，回傳 `task_id`。
Step 3：`commit` 的背景階段：LLM 寫摘要，抽取長期記憶，寫 `memory_diff.json` 當稽核紀錄，最後寫 `.done`。
Step 4：抽取時，ExtractLoop 先讀既有記憶。MemoryUpdater 再新增、修改或刪除。

## 決定與規則

使用者的觀察：OpenViking 和 Dream 做法幾乎相同。note 都存在 GitHub repo，都有 catalog。差別只在沒有 L0、L1、L2。

- `[建議]` Claude 補充：差異還有三點。
  - 目錄範圍：Dream 整個 repo 一份 catalog。OpenViking 每個目錄一份摘要。
  - 找資料的方式：Dream 由 LLM 讀 catalog。OpenViking 用向量搜尋。
  - 使用方式：Dream 的檔案任何工具都能開。OpenViking 要用 client 或 API。
- `[建議]` 目前規模下，Dream 的 catalog 加 LLM 閱讀就夠。不必為了 OpenViking 換系統。
- `[建議]` catalog 長到一次讀不完時，再借它的概念：每個資料夾加一句話摘要和一份重點概覽。

## 容易搞錯

- L0、L1、L2 的方向相反。OpenViking 的 L0 最短，L2 最完整。`Structure of agent system` 裡的 L0 是原始資料，L2 是摘要。名字相同，意思相反。
- 舊版 README 寫「目錄遞迴檢索」。現行檢索文件寫明不做遞迴，分數向上傳遞也已移除。以現行 docs 為準。`[已查證]`
- `commit` 回傳時，背景工作還沒做完。要輪詢 `task_id` 或等 `.done`，再讀 `memory_diff.json`。
- 摘要由 LLM 產生，可能漏細節。重要的事要回頭看 L2。
- L0、L1 是目錄層級的附屬檔。一般檔案沒有自己的 L0 與 L1。`[已查證]`

## 待決與下一步

- `[待決]` 檢索時有沒有用到 relations。第三方文件站說會提升檢索，但沒說怎麼用。現行檢索流程沒提。（2026-12-16 再查，見 [[openviking-retrieval-concepts]]）
- `[未查證]` `ov compile` 的輸入、參數和輸出路徑。官方 README 沒寫。
- `[未查證]` TTL、自動過期、刪除、去重演算法。官方文件沒寫。
- `[未查證]` 和 Dream 的對照是依使用者口述推的，沒讀過他的 repo。
- 下一步：agent 怎麼決定要讀到 L0、L1 還是 L2。

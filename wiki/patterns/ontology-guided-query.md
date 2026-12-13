---
id: ontology-guided-query
title: 用 ontology 引導 query agent（Ontology-guided query）
type: pattern
summary: Query agent 把 ontology 當 catalog 與檢查表：先找入口 node，再依 node 類型的關係一步步走，或一次寫出查詢再用 ontology 檢查；Palantir 更進一步只讓 agent 透過包好的工具讀、算、改
domains: [ai-new-tech]
sources: [raw/ai-new-tech/ontology-hands-on-examples.md#1, raw/ai-new-tech/ontology-hands-on-examples.md#2, raw/ai-new-tech/ontology-hands-on-examples.md#3, raw/ai-new-tech/ontology-hands-on-examples.md#5, raw/ai-new-tech/ontology-hands-on-examples.md#6, raw/ai-new-tech/ontology-hands-on-examples.md#7, raw/ai-new-tech/ontology-hands-on-examples.md#8]
evidence: [討論結論, 示意]
related: [ontology-knowledge-graph, ontology-guided-query-x-mcp-server-auth, knowledge-retrieval-design, deterministic-over-llm]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 用 ontology 引導 query agent（Ontology-guided query）

> Query agent 把 ontology 當 catalog 與檢查表：先找入口 node，再依 node 類型的關係一步步走，或一次寫出查詢再用 ontology 檢查；Palantir 更進一步只讓 agent 透過包好的工具讀、算、改

## 重點
- 一般 query agent 要自己拼 DB、meta data、業務流程與 domain knowledge，拼錯就查錯表；ontology 是「業務概念 → 表與欄位」的一層，位在 DB schema 之上 {討論結論}
- Sequeda 等人的 benchmark（GPT-4、zero-shot）：直接對企業 SQL 提問約 16.7%，改成對 KG 提問約 54.2% {討論結論}
- 圖檢索回答兩件事：從哪個 node 開始（入口：名稱比對或 embedding）、走哪些邊走多遠（擴展）{討論結論}
- 引導式 traversal：每一步可選的關係由目前 node 的類型決定，選項很少，LLM 不用在整張圖裡猜 {討論結論}
- Text-to-graph-query：把 ontology（類型、關係、方向）放進 prompt → 寫 Cypher / SPARQL → 檢查類型、關係、方向 → 失敗就把錯誤交回修正（Allemang & Sequeda 2024）{討論結論}

## 細節
- 例：「AI 部門主管的下屬負責哪些專案」依序走 `head`（Department → Person）、`manages`（Person → Person）、`works_on`（Person → Project）{示意}
- LLM 不知道關係名會猜（圖裡叫 `head` 它寫 `LEADS`），查不到也不知道自己錯；`(p:Project)-[:works_on]->(e:Person)` 方向錯會被檢查擋下 {討論結論}{示意}
- 一步步走可以當場調整但每步呼叫 LLM；一次寫完呼叫少但路徑要一次想對 {討論結論}
- Ontology 和單純 entity + relation 的差別是有從屬（is-a）；純 OWL 只放結構與約束，「滿 3 年才能請特休」這類條件規則要另外放 {討論結論}
- **Palantir**：語意層（Object type、Property、Link type）加動態層（Action type、Function）；LLM 不直接碰資料，只能要求平台執行工具，分 data（查）、logic（算）、action（改）三類，action 可設成先由使用者確認 {討論結論}
- 使用者目前的設計是 agent 讀 ontology 自己寫 SQL；Palantir 是讀 ontology 呼叫包好的工具，限制多所以較安全、較容易加權限 {討論結論}
- Semantica（開源 Python）：從 KG 反推 OWL ontology，偏 KG、推理與可追溯，沒有動態層；文件中的準確度數字是自我宣稱 {討論結論}

## 在設計中怎麼用
- 入口是最大風險：`AI 部門` 與 `AI 研究部門` 向量接近時，後面每步都合法、結果看起來合理卻是錯的；檢查入口類型、取前 3 個候選讓 LLM 或使用者確認 {討論結論}
- Ontology 檢查只管形式不管意思：「下屬」可能含下屬的下屬，只走一層 `manages` 語法合法但少人 {討論結論}
- 企業 ontology 太大時先取回相關的一小塊再放進 prompt {討論結論}
- 要讓 agent 改資料時，改走包好的 action 工具並由程式檢查權限，而不是讓它寫 UPDATE（[[ontology-guided-query-x-mcp-server-auth]]）{我的判斷}

## 相關
- [[ontology-knowledge-graph]]：ontology 與 graph 的基本概念
- [[ontology-guided-query-x-mcp-server-auth]]：跨領域：LLM 只透過受限工具碰資料
- [[knowledge-retrieval-design]]：其他檢索方式
- [[deterministic-over-llm]]：路徑合法性由程式檢查

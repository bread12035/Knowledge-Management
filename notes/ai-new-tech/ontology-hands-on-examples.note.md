---
raw: raw/ai-new-tech/ontology-hands-on-examples.md
raw_sha256: 0f6f270ccff993204f6f1cb659afd60fa2bae3be5e6910afd8861b11ec6bbdd7
source: ai-new-tech
title: Ontology 實戰範例
generated: 2026-12-13
---
# Ontology 實戰範例（note）

## 一句話
Query Agent 把 ontology 當 catalog 與檢查表：先找入口 node，再依 node 類型的關係選項一步步走（或一次寫出查詢再用 ontology 檢查）；Palantir 進一步讓 agent 只透過包好的工具讀、算、改資料。

## 主張
### §1 原始認知核對
- Ontology 是 KG 的 schema，可以從 KG 反推出 ontology，也可以用 ontology 建 KG；兩個方向都有人做 {討論結論} (§1)
- Ontology 是「業務概念」對應到「表與欄位」的一層，位在 DB schema 的上一層 {討論結論} (§1)
- Ontology 和單純 entity + relation 最大的差別是有從屬（is-a，例如 Engineer 是 Employee 的一種）{討論結論} (§1)
- 純 OWL 風格的 ontology 只放結構和約束；「滿 3 年才能請特休」這類條件規則不會自動進去，Palantir 把這類邏輯放在 Function 和 Action {討論結論} (§1)

### §2 為什麼 Query Agent 需要 Ontology
- 一般 query agent 要自己拼 DB、meta data、業務流程與 domain knowledge 三樣散落的東西，拼錯就查錯表或用錯欄位 {討論結論} (§2)
- Ontology 把 meta data 和業務概念整合成一張圖，agent 先查圖知道有哪些概念、怎麼連、資料在哪，再取資料；和一般目錄的差別是它還給出概念間的關係，agent 可沿關係走 {討論結論} (§2)
- Sequeda 等人的 benchmark（GPT-4、zero-shot）：直接對企業 SQL 資料庫提問準確度約 16.7%，改成對 KG 提問約 54.2% {討論結論} (§2, §9)

### §3 Palantir 的做法
- Palantir 的 Ontology 分兩層：語意層（Object type、Property、Link type，type 是 schema、object 與 link 是實例）與動態層（Action type、Function、Dynamic security）{討論結論} (§3)
- 語意層的資料來自原有 dataset，由 Funnel 把 dataset 與使用者編輯寫進 object database {討論結論} (§3)
- Action type 是一筆 transaction，依規則改一個或多個 object 的屬性；Function 放業務邏輯程式碼 {討論結論} (§3)
- LLM 不直接碰資料，只能要求使用工具，由平台執行；工具分 data（查）、logic（算）、action（改）三類 {討論結論} (§3)
- Action 可設成自動執行，或先由使用者確認 {討論結論} (§3)
- 例：「把訂單 #123 改成延遲出貨」→ Object Query 找到 `Order #123` → Action `MarkDelayed` → `status` 變 `Delayed` 並留紀錄 {示意} (§3)
- 使用者目前的設計是 agent 讀 ontology 自己寫 SQL；Palantir 是讀 ontology 呼叫包好的工具，限制較多所以較安全，也較容易加權限和稽核 {討論結論} (§3)

### §4 Semantica
- Semantica 是開源 Python 框架（`pip install semantica`），自稱「給 AI Agent 用的開源版 Palantir」，與 Palantir 無關 {討論結論} (§4)
- 流程：匯入資料 → 抽取 entity 與 relation → 建 KG → 圖分析與推理 → 保留決策來源 {討論結論} (§4)
- Ontology 部分用 6 階段 LLM 流程從圖資料產生 OWL ontology，以 HermiT/Pellet 驗證，支援 SHACL、SKOS；是「從 KG 反推 ontology」的實作 {討論結論} (§4)
- Semantica 沒有 Palantir 那種用 Action 改動真實系統的動態層，偏向 KG、推理與可追溯 {討論結論} (§4)
- 專案文件的準確度數字（例如 91%）是自我宣稱，未經驗證 {討論結論} (§4)

### §5 圖的檢索：入口 + 擴展
- Graph 檢索要回答兩個問題：從哪個 node 開始（入口），以及走哪些邊、走多遠（擴展）{討論結論} (§5)
- 找入口：問題說法和 node 名稱不同時用 embedding；問題直接提到明確名字時用名稱比對（entity linking，比對名稱或別名）{討論結論} (§5)
- 固定 k-hop 不分關係往外走 k 步，簡單但 hop 越多 node 暴增、k 太小又漏資料 {討論結論} (§5)
- 引導式 traversal 只沿問題需要的關係走，精準、資料量小，但要知道圖裡有哪些關係名；ontology 就是這張事先畫好的地圖 {討論結論} (§5)

### §6 引導式 traversal
- 每一步可選的關係由目前 node 的類型決定，選項很少，LLM 不用在整張圖裡猜 {討論結論} (§6)
- 流程：embedding 找入口 → 查 ontology 得到該類型往外的關係 → LLM 依問題挑一個 → 走到新 node → 重複，直到拿到答案或無關係可走 {討論結論} (§6)
- 例：「AI 部門主管的下屬負責哪些專案」依序走 `head`（Department → Person）、`manages`（Person → Person）、`works_on`（Person → Project）{示意} (§6)

### §7 Text-to-graph-query + Ontology 檢查
- LLM 不知道圖裡的關係名會猜（圖裡叫 `head` 它寫 `LEADS`），查不到也不知道自己寫錯；所以把 ontology 當允許使用的詞彙表 {討論結論} (§7)
- 流程：ontology（類型、關係、方向）放進 prompt → LLM 寫 Cypher 或 SPARQL → 檢查類型存在、關係存在、方向正確 → 失敗就把錯誤原因還給 LLM 修正 → 通過才送進圖資料庫執行 {討論結論} (§7)
- 例：`(p:Project)-[:works_on]->(e:Person)` 因方向錯誤被擋，修正為 Person → Project 後通過 {示意} (§7)
- 一次寫完整條查詢 LLM 呼叫次數少，但路徑要一次想對；一步一步走可以當場調整、不用事先知道整條路徑，但每步呼叫 LLM、較慢較貴 {討論結論} (§7)

### §8 限制與風險
- 入口選錯（`AI 部門` 與 `AI 研究部門` 向量接近）時，後面每步都合法，結果看起來合理卻是錯的 {討論結論} (§8)
- 入口防線：檢查入口類型是否符合問題預期；取前 3 個候選入口讓 LLM 或使用者確認 {討論結論} (§8)
- Ontology 檢查只管形式不管意思：「下屬」可能含下屬的下屬，只走一層 `manages` 語法合法但可能少一層人，檢查器抓不到 {討論結論} (§8)
- 企業 ontology 通常太大，不能整份放進 prompt，要先取回相關的一小塊 {討論結論} (§8, §9)
- 條件規則不在純 OWL ontology 裡，要另外放在 Function、規則引擎或文件 {討論結論} (§8)

### §9 相關論文
- Allemang & Sequeda 2024（Ontologies to the Rescue!）：用 ontology 檢查 LLM 產生的 SPARQL，再把錯誤說明交給 LLM 修正，即 §7 的做法 {討論結論} (§9)
- Neurosymbolic Join Resolution：符號方法算出合法 join 路徑，模型專心處理其餘 SQL，測試資料庫近 300 張表 {討論結論} (§9)
- arXiv 2607.18029：ontology 的設計方式是影響準確度的主要因素 {討論結論} (§9)
- LinkedIn 的 Text-to-SQL 做法：用一個 KG 彙整 schema、文件、查詢紀錄與範例，agent 只收到排名最高的表和欄位 {討論結論} (§9)
- TeQoDO（arXiv 2507.23358）：LLM 用 SQL 能力、不靠監督，從零建出對話系統的 ontology {討論結論} (§9)
- Gruber 1993 通常被引用為「ontology 是概念化的正式規格」定義的出處 {討論結論} (§9)

### §10–§11 重點與下一步
- 學習狀態：下一個要學「Ontology 很大時，怎麼只挑出和問題相關的一小塊放進 prompt」{討論結論} (§11)

## 變更
- （首次產生）

## 候選連結
- 本 source：ontology-knowledge-graph（前置文件；本篇是其在 Query Agent 上的應用）、ontology-knowledge-graph-x-knowledge-retrieval-design（entity linking 用別名 ↔ alias 表）、deterministic-over-llm（符號方法算 join 路徑、ontology 檢查查詢）、progressive-disclosure（ontology 太大只取相關一小塊）、rerank-strategies（取前 3 個候選入口再確認）、agent-orchestration-patterns（逐步走 vs 一次寫完）
- system-design：knowledge-retrieval-design（SQL 縮範圍、精確欄位用結構化查詢）、hybrid-search-rrf（入口用 embedding 與名稱比對兩路）、mcp-server-auth 與 state-transition-authz（Palantir 工具化 action 加權限與稽核、Action 先由使用者確認）、trigger-audit-log（Action 留紀錄）、golden-regression-gate（查詢先檢查再執行）、DB schema / data catalog / semantic layer、validator 與 domain model

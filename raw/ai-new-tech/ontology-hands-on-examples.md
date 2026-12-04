---
source_project: AI new tech & studies
source_file: claude/Ontology 實戰範例.md
title: Ontology 實戰範例
first_exported: 2026-12-05
updated: 2026-12-05
---
# Ontology 實戰範例

> 目標：把 Ontology 用在 Query Agent 上。Ontology 當 catalog，agent 沿著關係找資料。
> 前置文件：`Ontology 與 Knowledge Graph 指南`（Ontology 和 Graph 差在哪、怎麼抽取、怎麼建立）。
> 狀態：學習中。下一個要學的是「Ontology 很大時，怎麼只挑相關的一小塊放進 prompt」。

---

## 1. 我的原始認知，與核對結果

| 我的認知 | 判斷 | 補充 |
|---|---|---|
| Ontology 是 KG 的 schema，可以從 KG 抽取，也可以用它建 KG | 正確 | 兩個方向都有人做。Semantica 兩個方向都有。 |
| Ontology 含 domain knowledge 與 DB schema，agent 拿它寫 SQL | 大部分正確 | Ontology 是「業務概念」對應到「表與欄位」的一層，在 DB schema 的上一層。Palantir 的 agent 通常不直接寫 SQL，改用工具呼叫。 |
| Ontology 有從屬、類別、屬性、約束、關係 | 正確 | 從屬就是 is-a（Engineer 是 Employee 的一種）。這是和單純 entity + relation 最大的差別。 |
| DB、meta data、流程、domain knowledge 整合成 ontology，當 catalog | 正確，有一個限制 | 純 OWL 風格的 ontology 只放結構和約束。「滿 3 年才能請特休」這類條件規則不會自動進去。Palantir 把這類邏輯放在 Function 和 Action。 |

---

## 2. 為什麼 Query Agent 需要 Ontology

一般 query agent 拿到三樣東西：DB、meta data（每個欄位代表什麼）、業務流程與 domain knowledge。它自己讀完，再寫 SQL。

問題：這三樣散在不同地方，agent 要自己拼。拼錯，就查錯表或用錯欄位。

Ontology 的做法：把 meta data 和業務概念整合成一張圖。Agent 先查這張圖，知道「有哪些概念、概念之間怎麼連、資料在哪裡」，再去取資料。

**它像是**：圖書館的目錄。你先查目錄，再去書架找書。

**哪裡不一樣**：一般目錄只告訴你書在哪裡。Ontology 還告訴你概念之間的關係，所以 agent 可以沿著關係走。

**有數據支持**：Sequeda 等人的 benchmark 用 GPT-4、zero-shot，直接對企業 SQL 資料庫提問，準確度約 16.7%。同樣的問題改成對 KG 提問，準確度升到約 54.2%。

---

## 3. Palantir 的做法

Palantir 把 Ontology 當成組織的數位孿生（digital twin，把真實組織在系統裡複製一份）。它有兩層。

**語意層（描述世界）**

- Object type：一種實體或事件（例如 `Order`）。像 class 定義。
- Property：object type 的特徵（例如 `status`）。
- Link type：兩個 object type 之間的關係。
- 單一的 object 和 link 是實例。type 是 schema。
- 資料來源是原有的 dataset。Funnel 把 dataset 和使用者編輯寫進 object database。

**動態層（改變世界）**

- Action type：一筆 transaction，依規則改一個或多個 object 的屬性。
- Function：放業務邏輯的程式碼。
- Dynamic security：權限控制。

**AI 怎麼用它**

- Step 1：LLM 收到任務。
- Step 2：LLM 不直接碰資料，只能「要求」使用工具。
- Step 3：平台執行工具。工具分三類：data（查）、logic（算）、action（改）。
- Step 4：Action 可設成自動執行，或先由使用者確認。

**小例子**

- 輸入：「把訂單 #123 改成延遲出貨」。
- 流程：agent 呼叫 Object Query 找到 `Order #123`，再呼叫 Action `MarkDelayed`。
- 輸出：該 object 的 `status` 變成 `Delayed`，並留下紀錄。

**和我設計的差別**：我的 agent 是「讀 ontology，自己寫 SQL」。Palantir 是「讀 ontology，呼叫包好的工具」。後者限制較多，所以較安全，也容易加權限和稽核。

---

## 4. Semantica

Semantica 是開源 Python 框架（`pip install semantica`），自稱「給 AI Agent 用的開源版 Palantir」。它不是 Palantir 內部的東西。

- 流程：匯入資料 → 抽取 entity 和 relation → 建 KG → 圖分析與推理 → 保留決策來源。
- Ontology 部分：用 6 階段 LLM 流程，從圖資料產生 OWL ontology，並用 HermiT/Pellet 驗證。同時支援 SHACL、SKOS。
- 對應我的第 1 點：這是「從 KG 反推 ontology」的實作。

**哪裡不一樣**：Semantica 沒有 Palantir 那種「Action 改動真實系統」的動態層。它偏向 KG、推理和可追溯。

**注意**：專案文件裡的準確度數字（例如 91%）是它自己宣稱的，我沒有驗證。

---

## 5. 圖的檢索：入口 + 擴展

Graph 檢索要回答兩個問題：

1. **入口**：從哪個 node 開始？
2. **擴展**：從入口往外走，走哪些邊、走多遠？

**入口怎麼找**

| 方法 | 做法 | 適合 |
|---|---|---|
| Embedding | 問題轉向量，找最相似的 node | 問題說法和 node 名稱不一樣時 |
| 名稱比對（entity linking） | 抽出問題中的 entity，比對 node 名稱或別名 | 問題直接提到明確名字時 |

**擴展怎麼走**

- 固定 k-hop：不分關係，一律往外走 k 步，全部取回。
- 引導式 traversal：只沿著問題需要的關係走。

| | 固定 k-hop | 引導式 traversal |
|---|---|---|
| 優點 | 簡單，不用理解問題 | 精準，資料量小 |
| 缺點 | hop 越多 node 暴增；k 太小又漏資料 | 要知道圖裡有哪些關係名 |

**類比**：k-hop 像「把房子周圍 500 公尺的店全部列出來」。引導式像「照地圖走：先到加油站，再右轉到超市」。

**哪裡不一樣**：地圖要有人事先畫好。Ontology 就是這張地圖。

---

## 6. 引導式 traversal（一步一步走）

重點：**每一步可選的關係，由目前 node 的類型決定。** 選項很少，LLM 不用在整張圖裡猜。

**流程**

- Step 1：用 embedding 找到入口 node。
- Step 2：查 ontology，看這個 node 的類型有哪些「往外的關係」。
- Step 3：LLM 看問題，從這幾個關係裡挑一個。
- Step 4：沿著這個關係走，到達新的 node。
- Step 5：回到 Step 2。直到拿到答案，或沒有合適的關係可走。

**小例子**

Ontology：
- 類型：`Department`、`Person`、`Project`
- 關係：`head`（Department → Person）、`manages`（Person → Person）、`works_on`（Person → Project）、另有 `has_member`、`owns_budget`、`belongs_to`

問題：「AI 部門主管的下屬，負責哪些專案？」

- 入口：embedding 找到 `AI 部門`（`Department`）。
- 第 1 步：`Department` 往外有 `head`、`has_member`、`owns_budget`。LLM 選 `head`，到達王主管（`Person`）。
- 第 2 步：`Person` 往外有 `manages`、`works_on`、`belongs_to`。LLM 選 `manages`，到達下屬們。
- 第 3 步：LLM 選 `works_on`，到達 `Project`。
- 輸出：`[專案 A, 專案 B]`。

---

## 7. 另一種做法：Text-to-graph-query + Ontology 檢查

不一步一步走，改成讓 LLM 一次寫出整條查詢（Cypher 或 SPARQL）。Ontology 當「允許使用的詞彙表」。

**為什麼需要**：LLM 不知道圖裡的關係名。它會猜。圖裡叫 `head`，它寫成 `LEADS`，查不到東西，也不知道是自己寫錯。

**流程**

- Step 1：把 ontology（類型、關係、方向）放進 prompt。
- Step 2：LLM 讀問題，寫出查詢。
- Step 3：用 ontology 檢查查詢。類型存在嗎？關係存在嗎？方向對嗎？
- Step 4：檢查失敗，把錯誤原因還給 LLM，請它修正，回到 Step 3。
- Step 5：檢查通過，才送進圖資料庫執行。

**小例子**

第一次，LLM 寫成 `(p:Project)-[:works_on]->(e:Person)`。檢查失敗：`works_on` 必須從 `Person` 指向 `Project`。

第二次，LLM 修正：

```
MATCH (d:Department {name:'AI 部門'})-[:head]->(m:Person)
      -[:manages]->(e:Person)-[:works_on]->(p:Project)
RETURN DISTINCT p.name
```

檢查通過，執行，輸出 `[專案 A, 專案 B]`。

**兩種做法比較**

| | 一次寫完整條查詢 | 一步一步走 |
|---|---|---|
| 優點 | LLM 呼叫次數少 | 走錯可以當場調整，不用事先知道整條路徑 |
| 缺點 | 路徑要一次想對 | 每一步都要呼叫 LLM，較慢較貴 |

---

## 8. 限制與風險

- **入口選錯**：`AI 部門` 和 `AI 研究部門` 向量很接近，embedding 可能選錯。後面每一步都合法，但整條路徑建在錯的起點上，結果看起來合理卻是錯的。
  - 防線 1：檢查入口的類型是否符合問題的預期。
  - 防線 2：取前 3 個候選入口，讓 LLM 或使用者確認。
- **Ontology 檢查只管形式，不管意思**：「下屬」可能是直屬，也可能包含下屬的下屬。只走一層 `manages` 的查詢語法合法，但可能少一層人。檢查器抓不到。
- **Ontology 太大放不進 context**：企業 ontology 通常很大，不能整份放進 prompt。要先取回相關的一小塊。（下一步要學的主題）
- **條件規則不在 Ontology 裡**：純 OWL 風格的 ontology 不含「滿 3 年才能請特休」這類規則。要另外放在 Function、規則引擎或文件。

---

## 9. 相關論文

**基礎**
- [Gruber 1993, A Translation Approach to Portable Ontology Specifications](https://tomgruber.org/writing/ontolingua-kaj-1993/)：通常被引用為「ontology 是概念化的正式規格」這個定義的出處。

**Ontology + SQL agent**
- [Sequeda, Allemang, Jacob 2023, A Benchmark to Understand the Role of Knowledge Graphs on LLM Accuracy…](https://arxiv.org/abs/2311.07509)：對 KG 提問，準確度從約 16.7% 升到約 54.2%。
- [Allemang & Sequeda 2024, Ontologies to the Rescue!](https://arxiv.org/abs/2405.11706)：用 ontology 檢查 LLM 產生的 SPARQL，再把錯誤說明交給 LLM 修正。對應第 7 節。
- [Neurosymbolic Join Resolution for Enterprise Text-to-SQL](https://ceur-ws.org/Vol-4293/paper60.pdf)：符號方法算出合法 join 路徑，模型專心處理其餘 SQL。測試資料庫近 300 張表。
- [Natural Language Access to Domain-Specific Metadata (arXiv 2607.18029)](https://arxiv.org/pdf/2607.18029)：ontology 的設計方式是影響準確度的主要因素。
- [arXiv 2410.09244](https://www.arxiv.org/pdf/2410.09244)：企業 ontology 太大放不進 context window，要逐步取回需要的部分。

**業界實作**
- [Reimagining Text-to-SQL: A Survey](https://arxiv.org/pdf/2611.00171)：介紹 LinkedIn 的做法。用一個 KG 彙整 schema、文件、查詢紀錄與範例，agent 只收到排名最高的表和欄位。

**建 Ontology**
- [TeQoDO (arXiv 2507.23358)](https://arxiv.org/abs/2507.23358v1)：讓 LLM 用 SQL 能力，不靠監督，從零建出對話系統的 ontology。

---

## 10. 重點整理

| 名詞 | 白話 | 在流程中的位置 |
|---|---|---|
| Ontology | 圖裡有哪些類型、哪些關係的規格 | 當 catalog、當檢查表 |
| 入口（entrance node） | 檢索開始的 node | embedding 或名稱比對找出 |
| k-hop | 不分關係，往外走 k 步 | 簡單但雜訊多 |
| 引導式 traversal | 依 node 類型的關係選項，一步一步走 | 精準 |
| Text-to-graph-query | LLM 把問題轉成 Cypher 或 SPARQL | 一次寫完整條路徑 |
| Ontology 檢查 | 檢查查詢的類型、關係、方向 | 擋掉形式錯誤，但擋不住語意錯誤 |
| Palantir 動態層 | Action、Function、權限 | 讓 agent 能改資料，不只讀 |

## 11. 下一步

學「Ontology 很大時，怎麼只挑出和這個問題相關的那一小塊放進 prompt」。

---
raw: raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md
raw_sha256: c06aeb6c61768c5f2853b79b4bc7c39882dbaa98b9435b5662d3eccec5a2dea7
source: ai-new-tech
title: Reflection QA 改善 Q-Q retrieval、rerank、evaluator 方案
generated: 2026-11-29
---
# Reflection QA 改善 Q-Q retrieval、rerank、evaluator 方案（note）

## 一句話
把 MeMo 式的 reflection QA 當成一份資料資產，同時當 Q-Q retrieval 的索引、rerank 的訓練與評測資料、evaluator 的測試題；關鍵是每題都記下出處（gold chunk），並把索引集與測試集分開以免洩漏。

## 主張
原文狀態：設計方案，尚未實作（更新日期 2026-11-27）。原文證據標記對應：「（推論）」→ {我的判斷}；未標記的內容 → {討論結論}（其中引述論文的數字與發現，來源見原文 §10）。

### §1 一句話結論
- Reflection QA 可以同時服務三個用途：Q-Q retrieval 索引、rerank 訓練與評測、evaluator 測試 {討論結論} (§1)
- 每一題 QA 都要記下出處（gold chunk），這是整個方案的關鍵設計 {討論結論} (§1)

### §2 背景：MeMo 與 reflection QA
- MeMo（Memory as a Model，arXiv 2605.15156）由 Generator model 把文件改寫成 reflection QA，小型 Memory model 用這些 QA 做 SFT，Executive model 多輪詢問 Memory model {討論結論} (§2)
- MeMo 論文的 baseline（BM25、NV-Embed-V2、HippoRAG2）都對原始文件檢索，沒有「對 reflection QA 做 RAG」的對照組 {討論結論} (§2)
- 因為缺這個對照組，無法分辨 MeMo 的優勢來自把文件改寫成 QA，還是把 QA 訓練進權重 {討論結論} (§2)
- MeMo 刻意不在 QA 上加文件 ID；要做評測與檢索就必須把出處補回去 {討論結論} (§2)
- 論文數字（準確度 %，Executive 為 Qwen2.5-32B / Gemini-3-Flash）：NarrativeQA 上 MeMo 26.85 / 53.58、HippoRAG2 21.39 / 23.21、完美檢索 51.42 / 60.41 {討論結論} (§2)
- 論文數字：MuSiQue 上 MeMo 48.30 / 60.20、HippoRAG2 42.17 / 57.00；BrowseComp-Plus 上 MeMo 54.22 / 66.67、HippoRAG2 56.11 / 66.33 {討論結論} (§2)
- MeMo 的大優勢在需要整合全文的 synthesis 題；找特定文件的 lookup 題差距很小 {討論結論} (§2)
- MeMo 的成本：reflection 資料生成約 240 H200 GPU 小時，訓練 14B Memory model 約 180 小時；本方案只需要生成那一半，不需要訓練 {討論結論} (§2)

### §3 五個步驟對應的題型
- 第 1 步抽取事實（直接與推論）產出單一事實查找與推論型事實題，測基本檢索 recall {討論結論} (§3)
- 第 2 步合併產出同一脈絡下的多事實題，測能否一次撈回多個事實 {討論結論} (§3)
- 第 3 步驗證與改寫不產生新題，是品質關卡：確保題目能獨立理解、沒有代名詞 {討論結論} (§3)
- 第 4 步浮出實體產出「描述屬性、答案是名字」的題，測只有模糊描述時能否找到 {討論結論} (§3)
- 第 5 步跨文件綜合產出需要多份文件支持的題，測多跳檢索與 agentic 多輪；gold 是一組 chunk，評測看整組是否都撈到 {討論結論} (§3)

### §4 單筆資料格式
- 單筆 QA 欄位：qid、question、answer、type、gold_chunks（如 `doc1#c3`）、evidence_spans、verified、split {討論結論} (§4)
- type 取值 direct / indirect / multi_fact / entity / cross_doc，用來分題型看分數 {討論結論} (§4)
- split 取值 index 或 test，用來分開管理索引集與測試集 {討論結論} (§4)

### §5 三個用途
- Q-Q retrieval：索引存「問題」，命中後回傳答案與 chunk 指標 {討論結論} (§5.A)
- QuOTE 把假設性問題與 chunk 一起 embed 以改善檢索；Raina & Gales 把 chunk 拆成原子陳述再對原子產生問題，recall 高於直接用 chunk {討論結論} (§5.A)
- Doc2Query 類方法可能產生無關擴充、讓索引膨脹；第 3 步驗證就是過濾關卡 {討論結論} (§5.A)
- Rerank 的正樣本是 gold chunk，用 gold 標籤算 MRR、nDCG {討論結論} (§5.B)
- Rerank 的困難負樣本取同一實體或同一群組的其他 QA（主題相近、答案不同）{我的判斷} (§5.B)
- Evaluator（agentic loop 中判斷證據夠不夠）的「該通過」測試：給完整證據，應判定「夠」 {討論結論} (§5.C)
- Evaluator 的「該擋下」測試：拿跨文件題拿掉其中一份證據，應判定「不夠」 {我的判斷} (§5.C)
- 也可用 gold 答案量 evaluator 本身的準確率 {討論結論} (§5.C)

### §6 Agentic RAG 分段量測
- 分段指標：檢索看 recall@k（跨文件題看整組是否全撈到）、rerank 看 MRR 與 nDCG、evaluator 看證據足夠判斷的準確率、端到端看答案正確率 {討論結論} (§6)
- 分段量測讓你知道哪一段掉分就改哪一段 {討論結論} (§6)

### §7 風險與對策
- 洩漏：同一批 QA 同時當索引與測試集，Q-Q 幾乎必中，分數是假的 {討論結論} (§7.1)
- 防洩漏的對策：索引 QA 與測試 QA 分開生成（換 prompt、換模型），或留一批文件不進索引 {討論結論} (§7.1)
- 合成題不等於真實問題：有研究發現合成基準比較不同 generator 架構時排名不一致，RAGalyst 則幾乎沒看到來源偏差，證據不一致 {討論結論} (§7.2)
- 對策是用合成題擴大覆蓋，再用幾十題真實問題校準 {討論結論} (§7.2)
- 企業文件重複內容多，只標一個 gold chunk 會漏標，其他也能答的 chunk 被算錯；對策是參考 RARE 拆成原子事實追蹤冗餘 {討論結論} (§7.3)
- 第 3 步只檢查題目能否獨立理解，不檢查答案真偽 {討論結論} (§7.4)
- 答案真偽的對策：另加一步用原 chunk 檢查答案有根據，再抽樣人工看 {我的判斷} (§7.4)
- 第 5 步成本隨群組大小快速增加，論文給的複雜度是 O(k·C²·Q²)；對策是群組不要切太大 {討論結論} (§7.5)
- 生成的題目太乾淨、真實使用者會問得含糊；對策是生成時加入不同提問風格或角色 {我的判斷} (§7.6)

### §8 驗證實驗
- 比較三組：A 對原文 chunk 做 RAG、B 對 reflection QA 做 RAG（本方案）、C MeMo，用來拆出「QA 本身」與「訓練進權重」各自的貢獻 {討論結論} (§8)
- 判讀：B 贏 A 但輸 C 表示訓練進權重有價值；B 已接近 C 就不值得付訓練成本 {討論結論} (§8)

### §9 待辦
- 未完成：定義索引 QA 與測試 QA 的切分規則、學習 MeMo 的三階段推論協議、設計第 3 步之後的答案真偽檢查、準備幾十題真實問題作校準集 {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki：knowledge-retrieval-design（Q-Q 索引是一種檢索設計）、hybrid-search-rrf（與 rerank、多路檢索並用）、golden-dataset（帶 gold chunk 的 QA 就是檢索的 golden dataset）、ai-evaluation（分段量測、合成題校準）、grader-alignment（evaluator 本身要用 gold 量準確率）、error-analysis-loop（哪段掉分改哪段）、paired-test（A/B/C 三組驗證實驗的比較方式）、agent-harness-design（agentic loop 中的 evaluator）
- 跨 source 概念（system-design）：golden-regression-gate（測試集當回歸閘門）、測試資料與訓練資料隔離（train/test split、避免自己考自己）、索引膨脹控制、pass-by-reference（命中後回傳 chunk 指標而非全文）、單一事實來源追溯（provenance / lineage）

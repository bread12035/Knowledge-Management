---
raw: raw/ai-new-tech/contextualize-faq-index-plan.md
raw_sha256: a6edeada52ebabef5108b5af9af249d2a217a3d052d4a7d04bbb0f9daf6c8bc1
source: ai-new-tech
title: Contextualize 加常問問題的索引方案
generated: 2026-11-29
---
# Contextualize 加常問問題的索引方案（note）

## 一句話
每個 chunk 同時附上 context（解決文件側失去上下文）與常問問題 Q（解決查詢側問句對陳述句的形式落差），兩者作用位置不同可疊加；先補 context 再產生問題，建議用多向量或分開索引起步以便消融量測。狀態：設計方案，尚未實作（2026-11-27）。

## 主張
原文證據標記對應：「（推論）」→ {我的判斷}；其餘無標記 → {討論結論}。原文轉述的外部數字保留來源與限制，不升級。

### §1–2 結論與各自解決的問題
- 每個 chunk 同時附上 context（出自哪、在講什麼）與常問問題 Q，原本的 chunk 是 A；兩者作用位置不同，可以疊加 {討論結論} (§1)
- Contextualize 解決文件側問題：chunk 切出後失去上下文，例如「它」指誰、屬於哪份文件哪個章節 {討論結論} (§2)
- 附上常問問題解決查詢側問題：使用者問的是問句，chunk 是陳述句，形式對不上 {討論結論} (§2)
- 陳述句形式的內容與「詢問缺少資訊」的問句不一定最適合互相比對，依據是 Raina & Gales (2024) {討論結論} (§2)

### §3 證據
- Anthropic 的 contextual retrieval 號稱錯誤 chunk 檢索率最多降低 67%；這是 Anthropic 自己的說法、經 QuOTE 論文轉述，未獨立驗證 {討論結論} (§3)
- arXiv 2508.09755 消融實驗：GPT-4o 在 2Wiki 上答題 F1，只用文件 38.95、只用生成問題（AQG）67.29、兩者並用 69.19 {討論結論} (§3)
- 該實驗中並用在每一列都最高，但比只用問題通常只高不到 2 分；作者認為生成的問題已涵蓋檢索需要的大部分內容 {討論結論} (§3)
- 該實驗用多跳問答資料集與作者自己的流程，不一定適用於自家文件，必須自己量 {討論結論} (§3)

### §4 資料結構與順序
- 每筆索引資料欄位：chunk_id（例 `doc1#c3`）、doc_id、context、chunk_text、questions（陣列）{討論結論} (§4)
- 流程五步：切 chunk → 用整份文件為 chunk 補 context → 根據「context + chunk」產生問題 → 驗證問題，丟掉代名詞不清或沒有根據的 → 建索引 {討論結論} (§4)
- 先補 context 再產生問題，因為 context 能幫 Generator 解開代名詞，問題才能獨立理解，符合 reflection QA 的第 3 步 {我的判斷} (§4)

### §5 三種索引方式
- 方式 1 單一文字：context + chunk + 問題串成一段、一個向量；最簡單，但問題的訊號被稀釋 {討論結論} (§5)
- 方式 2 多向量：每個問題與「context + chunk」各一個向量，都指向同一 chunk_id，取最高分並去重；Q-Q 比對最精準、可分開量測，代價是索引變大、要處理去重 {討論結論} (§5)
- 方式 3 分開索引：chunk 索引與問題索引各一個，用 BM25 或 RRF 融合；容易做消融與調權重，但流程較複雜 {討論結論} (§5)
- 建議從方式 2 或 3 起步，因為可以分別量測各欄位的貢獻 {我的判斷} (§5)

### §6 風險與對策
- 索引膨脹：arXiv 2508.09755 每個 chunk 平均約 11.5 到 12.2 個問題，索引比只存 chunk 大很多；該論文沒有量化儲存成本 {討論結論} (§6)
- 生成問題的品質取決於底層 LLM，可能引入雜訊；Doc2Query 後續研究指出生成可能產生無關擴充；對策是第 4 步驗證 {討論結論} (§6)
- 數字或公式型 chunk 常產不出問題，要保留 chunk 本身的向量當後備；表格多的文件要特別注意 {討論結論} (§6)
- context 依賴整份文件，文件改了，同一份文件所有 chunk 的 context 和問題都要重產 {我的判斷} (§6)
- 附在索引上的問題不能再拿來當測試題，測試題要另外生成，否則洩漏 {討論結論} (§6)

### §7 消融實驗
- 比較四組：只有 chunk、chunk + context、chunk + 問題、chunk + context + 問題；最後一組再與方式 1、2、3 交叉比較 {討論結論} (§7)
- 指標：檢索看 recall@k、MRR；端到端看答案正確率 {討論結論} (§7)

### §8 待辦
- 未決：每個 chunk 產生幾個問題（參考約 10 個）、問題的驗證與過濾規則、消融的指標與測試題、表格或數字型 chunk 的後備策略 {討論結論} (§8)

## 變更
- （首次產生）

## 候選連結
- [[hybrid-search-rrf]]：方式 3 用 BM25 或 RRF 融合 chunk 索引與問題索引
- [[knowledge-retrieval-design]]：檢索設計總覽；本方案是在寫入時先為 chunk 補 context 與問題
- [[llm-wiki-x-knowledge-retrieval-design]]：寫入時先整理、查詢時再比對的共同原理
- [[golden-dataset]]：附在索引上的問題不能當測試題，要分開生成（dev / held-out 分離）
- [[ai-evaluation]]、[[paired-test]]：§7 消融實驗的比較方式
- [[deterministic-over-llm]]：數字、公式、表格型 chunk 不靠生成問題，保留原向量或結構化查詢
- [[postgres-hub]]：多向量 / 分開索引的儲存可能落在 pgvector
- 相關原文：「Reflection QA 改善 QQ retrieval、rerank、evaluator 方案」（reflection QA 第 3 步）
- system-design 對應概念：寫入時預先計算（denormalization / materialized view，對應 [[event-log-current-state]]）、衍生資料依賴整份文件時的失效與重建（cache invalidation，對應 [[single-source-of-truth]] 的可重建複本）、多向量指向同一 chunk_id 的去重（對應 [[idempotent-consumer]] 的以 ID 去重）

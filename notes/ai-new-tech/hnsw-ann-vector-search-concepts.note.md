---
raw: raw/ai-new-tech/hnsw-ann-vector-search-concepts.md
raw_sha256: 6940263edf0d0fde1579590ad614d50fad550f13c07731ce4bedfcb5d665da30
source: ai-new-tech
title: HNSW、ANN 與向量相似搜尋
generated: 2026-12-27
---
# HNSW、ANN 與向量相似搜尋（note）

## 一句話
向量相似搜尋是任務，ANN 是用「幾乎最近」換速度的方法類別，HNSW 是 ANN 裡最常用的一種演算法（多層圖，上層大步跳、下層小步找）；三者是不同層級，不是互相競爭。

## 主張
原文證據標記對應：`[未查證]` → {我的判斷}（Claude 的說法，未經外部來源查證）；`[建議]` → {我的判斷}（原文明說使用者沒有做選定，是 Claude 的選用建議）；`（示意）` 的小例子 → {示意}；`[待決]` → {OPTIONAL}；原文未標記的段落 → {討論結論}。原文沒有任何外部一手來源標記。

### 一句話版本
- 向量相似搜尋是「任務」，ANN 是「加速這個任務的方法類別」，HNSW 是 ANN 裡最常用的一種演算法 {我的判斷} (一句話版本)

### 為什麼需要它（why）
- 資料有百萬筆時，brute-force（逐筆全部算一遍）太慢，所以需要 ANN {討論結論} (why)

### 它是什麼（what）
- Embedding similarity search 是任務：給一個查詢向量，找最像的幾個向量 {討論結論} (what)
- Brute-force kNN 每筆都算，結果 100% 準，但資料多就慢 {討論結論} (what)
- ANN（Approximate Nearest Neighbor）是方法類別：接受「幾乎最近」，換取速度 {討論結論} (what)
- HNSW（Hierarchical Navigable Small World）把向量連成多層的圖：上層節點少、連線長，用來大步跳；下層小步找 {討論結論} (what)
- IVF（Inverted File）是另一種 ANN：先把向量分群，只搜尋離查詢最近的幾群 {討論結論} (what)
- 三者的層級關係是：任務 → 精確（brute-force）或近似（ANN）→ 哪一種近似演算法（HNSW、IVF） {討論結論} (what)
- 類比：找最近的咖啡店，brute-force 是每間都走一遍；HNSW 是高鐵到城市、捷運到區、最後步行；類比的落差是 HNSW 可能漏掉真正最近的那間，且圖要放在記憶體裡 {討論結論} (what)

### 怎麼運作（how）
- HNSW 搜尋從頂層（例：L2）的入口節點出發 {討論結論} (how)
- 每一層都往離查詢向量 q 更近的鄰居跳；沒有更近的鄰居時下降一層 {討論結論} (how)
- 到底層 L0（含全部向量）後小步搜尋並記下附近的候選點，最後從候選取最近的 k 個回傳 {討論結論} (how)
- 例：q =「請假流程」的向量、k = 3，路徑 L2 節點 1→5、L1 節點 5→7→9、L0 節點 9→8，輸出節點 8、9、7；它們可能不是真正最近的 3 個，這就是「近似」 {示意} (how)

### 決定與規則（Claude 的選用建議，使用者未選定）
- 資料少於幾萬筆時，用 brute-force 就夠 {我的判斷} (決定與規則)
- 資料多、要低延遲、記憶體夠時，選 HNSW {我的判斷} (決定與規則)
- 記憶體吃緊時考慮 IVF 這類方法；IVF 比 HNSW 省記憶體，但常常較不準 {我的判斷} (決定與規則)
- pgvector、Qdrant 等向量資料庫都支援 HNSW {我的判斷} (決定與規則)

### 容易搞錯
- 「向量相似搜尋」和「ANN」不是二選一：ANN 是做相似搜尋的其中一種方式 {討論結論} (容易搞錯)
- 「近似」的代價是可能漏掉真正最近的點，準確度與速度要取捨 {討論結論} (容易搞錯)
- 原文的互動圖是簡化版：真實 HNSW 每個節點有多條連線，也有建圖（插入新向量）的步驟 {討論結論} (容易搞錯)

### 待決與下一步
- HNSW 關鍵參數 M、efConstruction、efSearch 如何影響速度、準確度、記憶體，尚未學；這是原文列的下一步 {OPTIONAL} (待決)
- HNSW 的建圖（插入）過程尚未學 {OPTIONAL} (待決)
- 與 IVF、PQ、DiskANN 等方法的實測比較尚未做 {OPTIONAL} (待決)

## 變更
- （首次產生）

## 候選連結
- dimension-reduction（原文 related 列出 Dimension Reduction 整理：PCA、UMAP、LoRA；同為向量 / embedding 處理）
- postgres-hub（PostgreSQL 加 extensions 當向量庫；原文提到 pgvector 支援 HNSW）
- hybrid-search-rrf（向量排名是 hybrid search 的一半，ANN 是向量排名的底層實作）
- knowledge-retrieval-design（檢索設計 topic；「精確欄位用結構化查詢不用向量猜」與 ANN 的近似代價相關）
- rerank-strategies（兩階段檢索：ANN 先廣撈候選，rerank 再排準；bridge rerank-strategies-x-hybrid-search-rrf 的「第一階段要寬」）
- contextual-chunk-index（chunk 的向量索引）
- btree-vs-lsm（system-design 概念：索引結構的讀寫與記憶體取捨，可與 HNSW vs IVF 的速度 / 記憶體 / 準確度取捨對照）
- build-vs-buy（system-design：先用 Postgres 能做的 pgvector，再考慮 Qdrant 等新服務）
- openviking-concepts（原文 related 列出，wiki 尚無此頁）

---
raw: raw/ai-new-tech/dimension-reduction-pca-umap-lora.md
raw_sha256: f1e4d67652d8247a252e76cf8a78cbf1b79f8b3dde607ce4048dff8cf0d04ec0
source: ai-new-tech
title: Dimension Reduction 整理：PCA、UMAP、LoRA
generated: 2026-12-13
---
# Dimension Reduction 整理：PCA、UMAP、LoRA（note）

## 一句話
降維在保留結構的前提下把高維向量變成少數維度；UMAP 保鄰居關係但扭曲距離，PCA 旋轉後丟掉變化小的軸，LoRA 把同樣的 low-rank 想法用在微調的改動量；共同前提是重要資訊集中在少數方向。

## 主張
原文沒有證據標記；一般說明用 {討論結論}，數字例子用 {示意}，原文自己標明的推測用 {我的判斷}。

### §1 降維的目的
- 維度太多時點與點的距離會變得差不多（curse of dimensionality），分群會做不好 {討論結論} (§1)
- Dimension reduction 把每個點的數字變少，同時保留「誰和誰靠近」的結構 {討論結論} (§1)
- 降維一定會扭曲，降維後的距離只能當參考 {討論結論} (§1)
- 降維是 lossy 壓縮，目的不是省空間而是看見結構；保留鄰居關係，丟掉雜訊與重複資訊，不能還原 {討論結論} (§1)
- 三個主要用途：視覺化（2D/3D）、降低雜訊與加速計算、給分群與相似度搜尋等後續步驟用 {討論結論} (§1)

### §2 UMAP
- UMAP（Uniform Manifold Approximation and Projection）擅長保留鄰居關係，常用於 embedding 的 2D 視覺化，也常放在分群之前 {討論結論} (§2)
- 直接丟掉部分維度常會把本來靠近的點弄散；資料通常位在像捲起來的紙一樣的低維 manifold 上，要攤平而不破壞鄰居關係 {討論結論} (§2)
- UMAP 4 步：每點找最近 k 個鄰居 → 依距離畫加權圖 → 在 2D 隨機放點 → 反覆調整（高維有強線就拉近、沒線就推遠）直到兩張圖相似 {討論結論} (§2)
- 5 句話（貓、狗、兔子、股票、基金，各 1536 維）、k = 2 的例子，輸出動物一群、金融一群 {示意} (§2)
- UMAP 會扭曲距離，不可直接拿它的 2D 距離當相似度 {討論結論} (§2)

### §3 高維 cosine similarity 被稀釋
- Cosine similarity 一次比較所有維度，數值大的維度影響大，與意思無關的維度也會拉低分數（similarity dilution）{討論結論} (§3)
- Embedding 的單一維度沒有可讀的意思，準確說法是「一群和意思無關的維度（方向）把分數拉低」{討論結論} (§3)
- 兩種形式：雜訊維度多而有用維度少；少數維度數值特別大而主導分數 {討論結論} (§3)
- 例：A = B = [1,1,1,1,0] 時 cosine = 1.0；A 第 5 維改成 5 → 0.37；縮到 1 → 0.89 {示意} (§3)
- 常見情境：特徵尺度不同、維度多但有用少（bag-of-words、TF-IDF）、embedding anisotropy（向量擠在同方向，cosine 全偏高約 0.7–0.9）、混入長度/語言/格式等無關資訊 {討論結論} (§3)
- 現代 embedding model 在一般 RAG 場景通常夠用；問題較常出現在原始特徵、固定 threshold、窄領域 {我的判斷} (§3)
- 三個解法：standardization（每維減平均除以標準差）、先用 PCA 降維去雜訊再算相似度、不依賴分數絕對值（cosine 做 top-k 粗篩看排名，不設固定門檻，再用 reranker 精排）{討論結論} (§3)
- BERTopic 在分群前先用 UMAP 降維，原因與先降維再算相似度類似 {討論結論} (§3)

### §4 PCA
- PCA = 旋轉 + 丟掉變化小的軸；旋轉不損失資訊，損失資訊的是丟軸這一步 {討論結論} (§4)
- PCA 本身不拉伸；除以標準差叫 whitening，是另一個可選步驟 {討論結論} (§4)
- PCA 的前提假設是「變化大的方向有用、變化小的方向是雜訊」，這只是假設，不一定成立 {討論結論} (§4)
- 主成分是 variance 最大的方向，PC1 最大、PC2 次之，彼此垂直；PCA 只能找直線軸，不能像 UMAP 攤平捲起的形狀 {討論結論} (§4)
- PCA 4 步：置中 → 用 covariance matrix 的 eigenvector 找變化最大方向 → 旋轉座標 → 只留前 k 軸 {討論結論} (§4)
- 4 點例子中 PC1 = (1,1) 變化量 2.67、PC2 = (1,-1) 變化量 0.67，k = 1 保留 80% 變化量，P1 與 P2 重疊即丟軸的損失 {示意} (§4)
- scikit-learn `PCA`：`n_components` 可給整數（例 256）或 0–1 小數（例 0.95 累積變異量）；`whiten` 預設 False，True 會放大雜訊軸；`svd_solver` 只影響速度，資料大可用 `randomized` {討論結論} (§4)
- Standardization 不在 PCA 裡，PCA 只自動置中；各維尺度不同時要先用 `StandardScaler` {討論結論} (§4)
- 決定 k 可看累積解釋變異比例，或用自己的任務比較降維前後的 recall@k；建議用後者，因為直接衡量在乎的結果 {討論結論} (§4)
- 對 similarity search 的幫助：降噪（需驗證，不保證）、省空間加速（1536 → 256 維，大小剩 1/6）、讓分群與建索引更好做 {討論結論} (§4)
- 用法：用所有文件 embedding `fit` 一次 PCA，同一個 PCA 轉換文件向量存進向量資料庫，查詢時 query 也用同一個 PCA 轉換後再算 cosine {討論結論} (§4)
- 常見錯誤：query 忘了轉換，或查詢時重新 fit 新的 PCA；座標系不同，分數沒有意義 {討論結論} (§4)

### §5 LoRA
- Adapter 是在凍結模型旁加小模組、只訓練小模組的一類方法；LoRA（Low-Rank Adaptation）是其中最常用的一種，小模組用 low-rank 矩陣 {討論結論} (§5)
- LoRA 不是壓縮模型本身，而是壓縮微調時的改動量 {討論結論} (§5)
- Full fine-tuning 的記憶體需求是模型本身好幾倍（梯度、優化器狀態），且每個任務都要存一份完整模型 {討論結論} (§5)
- LoRA 凍結 W，只學 ΔW = B × A；假設微調改動量只需少數方向（rank r）就能表示，與 PCA 對資料的假設同構 {討論結論} (§5)
- B 初始化為全 0，所以一開始 ΔW = 0，模型行為與原本相同 {討論結論} (§5)
- 推論輸出 = W·x + B·(A·x)；訓練完可合併成 W' = W + B·A，不增加推論時間 {討論結論} (§5)
- 4×4 的 W、r = 1 時 A、B 共 8 個參數；x = [1,2,0,1] 的計算例 {示意} (§5)
- 4096×4096 的 W 有 16,777,216 個參數；r = 8 時 A、B 合計 65,536，約 0.4% {討論結論} (§5)
- 同一個基礎模型可搭配多個 adapter，每個任務只存自己的 A、B，需要時再換上 {討論結論} (§5)
- 前提是改動量夠簡單；很多任務成立但不保證，r 太小可能學不好新任務 {討論結論} (§5)

### §6 三者比較
- PCA 與 UMAP 處理資料向量，LoRA 處理模型權重的改動量；PCA 與 LoRA 是線性，UMAP 非線性 {討論結論} (§6)
- 距離可靠度：PCA 較可靠，UMAP 會扭曲不可當相似度，LoRA 不適用 {討論結論} (§6)
- 主要用途：PCA 降噪、省空間、加速搜尋；UMAP 視覺化與分群前處理；LoRA 低成本微調 {討論結論} (§6)
- 三者共同想法：重要的資訊通常集中在少數方向上 {討論結論} (§6)

### §7 待學
- 尚未學：LoRA 的 `r`、`alpha`、要套在哪些層；UMAP 的 `n_neighbors`、`min_dist` {討論結論} (§7)

## 變更
- （首次產生）

## 候選連結
- [[rerank-strategies]]：§3 解法三「cosine 粗篩、reranker 精排」
- [[hybrid-search-rrf]]：同樣「只看排名不看分數絕對值」的想法
- [[knowledge-retrieval-design]]：向量檢索的前處理（降維、標準化）與固定 threshold 的陷阱
- [[contextual-chunk-index]]：embedding 檢索品質相關
- [[deterministic-over-llm]]：「用自己的任務量 recall@k 決定 k」偏向可測量的決定
- [[golden-dataset]]、[[paired-test]]：比較降維前後的 recall@k 要用固定題庫與成對比較
- [[postgres-hub]]：pgvector 存降維後向量可省空間（1536 → 256）
- system-design 概念：query 與文件必須用同一個 fit 的 PCA → 與 [[single-source-of-truth]] / schema 版本一致性類似（轉換器是共用的、版本化的 artifact，換 PCA 就要整批重建索引，可對照 [[injected-context-x-cache-invalidation]] 的「source 變了整批重建」）
- system-design 概念：LoRA 的「凍結底座 + 可插拔小 adapter」↔ plugin / adapter 架構、[[worker-monitor-split]] 的 hexagonal adapter
- 可能新頁：dimension-reduction、pca、umap、lora、similarity-dilution（目前 wiki 無對應頁）

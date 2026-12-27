---
id: dimension-reduction
title: 降維：PCA、UMAP 與 LoRA（Dimension reduction）
type: concept
summary: 降維在保留結構的前提下把高維向量變成少數維度；UMAP 保鄰居但扭曲距離，PCA 旋轉後丟掉變化小的軸，LoRA 把同樣的 low-rank 想法用在微調的改動量
domains: [ai-new-tech]
sources: [raw/ai-new-tech/dimension-reduction-pca-umap-lora.md#1, raw/ai-new-tech/dimension-reduction-pca-umap-lora.md#2, raw/ai-new-tech/dimension-reduction-pca-umap-lora.md#3, raw/ai-new-tech/dimension-reduction-pca-umap-lora.md#4, raw/ai-new-tech/dimension-reduction-pca-umap-lora.md#5, raw/ai-new-tech/dimension-reduction-pca-umap-lora.md#6]
evidence: [討論結論, 我的判斷, 示意]
related: [hybrid-search-rrf, knowledge-retrieval-design, contextual-chunk-index, injected-context-x-cache-invalidation, vector-index-ann]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 降維：PCA、UMAP 與 LoRA（Dimension reduction）

> 降維在保留結構的前提下把高維向量變成少數維度；UMAP 保鄰居但扭曲距離，PCA 旋轉後丟掉變化小的軸，LoRA 把同樣的 low-rank 想法用在微調的改動量

## 重點
- 維度太多時點與點的距離變得差不多（curse of dimensionality），分群做不好；降維是 lossy、不能還原，目的是看見結構不是省空間 {討論結論}
- UMAP 保鄰居關係，常用於 embedding 的 2D 視覺化與分群前處理（BERTopic）；它扭曲距離，不能拿 2D 距離當相似度 {討論結論}
- PCA = 旋轉 + 丟掉變化小的軸；旋轉不損資訊，丟軸才損；前提假設「變化大的方向有用、小的是雜訊」不一定成立 {討論結論}
- Similarity dilution：cosine 一次比所有維度，與意思無關的方向或數值特別大的維度會把分數拉低或主導 {討論結論}
- LoRA 不壓縮模型，而是壓縮微調的改動量：凍結 W，只學 ΔW = B × A；和 PCA 對資料的假設同構 {討論結論}
- 共同想法：重要的資訊通常集中在少數方向上 {討論結論}

## 細節
- UMAP 4 步：找每點 k 個鄰居 → 依距離畫加權圖 → 在 2D 隨機放點 → 反覆拉近有強線的、推遠沒線的 {討論結論}
- Dilution 例：A = B = [1,1,1,1,0] 時 cosine 1.0；A 第 5 維改成 5 → 0.37 {示意}
- 解法：standardization、先 PCA 去雜訊再算相似度、只用 cosine 做 top-k 排名而不依賴固定 threshold；現代 embedding 在一般 RAG 通常夠用，問題較常出現在原始特徵、固定 threshold、窄領域 {討論結論}{我的判斷}
- scikit-learn `PCA`：`n_components` 給整數（例 256）或 0 到 1 小數（例 0.95 累積變異量）；`whiten` 預設 False；PCA 只自動置中，尺度不同要先 `StandardScaler` {討論結論}
- LoRA：B 初始化為 0，一開始行為不變；訓練完可合併成 W' = W + B·A，不增加推論時間；4096×4096 的 W 有 16,777,216 個參數，r = 8 時 A、B 合計 65,536，約 0.4% {討論結論}
- 同一個基礎模型可搭配多個 adapter，每個任務只存自己的 A、B；r 太小可能學不好 {討論結論}

## 在設計中怎麼用
- 向量檢索要降維（例 1536 → 256 維，大小剩 1/6）時：用所有文件 embedding `fit` 一次 PCA，文件與 query 都用同一個 PCA 轉換；query 忘了轉換或查詢時重新 fit，座標系不同、分數沒有意義 {討論結論}
- PCA 換了（重新 fit）就要整批重建索引，和其他衍生資料一樣（[[injected-context-x-cache-invalidation]]）{我的判斷}
- k 的選法：用自己的任務比較降維前後的 recall@k，比看累積解釋變異更直接 {討論結論}
- 降噪效果要驗證，不保證 {討論結論}

## 未解與衝突
- 尚未學：LoRA 的 `r`、`alpha`、要套在哪些層；UMAP 的 `n_neighbors`、`min_dist` {討論結論}

## 相關
- [[hybrid-search-rrf]]：cosine 只用排名的做法
- [[knowledge-retrieval-design]]：向量檢索的位置
- [[contextual-chunk-index]]：同樣是寫入時預先處理的向量
- [[injected-context-x-cache-invalidation]]：衍生資料要整批重建
- [[vector-index-ann]]：降維後的向量索引

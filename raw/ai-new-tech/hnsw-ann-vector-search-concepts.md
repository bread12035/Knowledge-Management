---
source_project: AI new tech & studies
source_file: claude/hnsw-ann-vector-search-concepts.md
title: HNSW、ANN 與向量相似搜尋
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: hnsw-ann-vector-search-concepts
aliases: [HNSW, ANN, Approximate Nearest Neighbor, 近似最近鄰, Hierarchical Navigable Small World, 向量相似搜尋, embedding similarity search, vector index, 暴力搜尋, brute-force kNN, IVF]
date: 2026-12-15
sources: [HNSW、ANN 與向量相似搜尋（glance-first）, 2026-12-15]
related: [[Dimension Reduction 整理：PCA、UMAP、LoRA]], [[openviking-concepts]]
---

# HNSW、ANN 與向量相似搜尋

## 一句話版本

向量相似搜尋是「任務」。ANN 是「加速這個任務的方法類別」。HNSW 是 ANN 裡最常用的一種演算法。`[未查證]`

## 為什麼需要它（why）

資料有百萬筆時，逐筆比對（brute-force，全部算一遍）太慢。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Embedding similarity search（向量相似搜尋） | 任務。給一個查詢向量，找最像的幾個向量。 |
| Brute-force kNN（暴力搜尋） | 每筆都算。100% 準，但資料多就慢。 |
| ANN（Approximate Nearest Neighbor，近似最近鄰） | 方法類別。接受「幾乎最近」，換取速度。 |
| HNSW（Hierarchical Navigable Small World） | ANN 的一種。把向量連成多層的圖。上層大步跳，下層小步找。 |
| IVF（Inverted File） | ANN 的另一種。先分群，只搜最近幾群。 |

三者不是競爭關係，是不同層級：任務 → 精確或近似 → 哪一種近似演算法。

類比：在大城市找最近的咖啡店。暴力搜尋是每間店都走一遍。HNSW 是先搭高鐵到對的城市，再搭捷運到對的區，最後步行。哪裡不一樣：HNSW 可能漏掉真正最近的那間，而且圖要放在記憶體裡。

## 怎麼運作（how）

HNSW 搜尋，簡化為一條路徑。

Step 1：從頂層（L2）的入口節點出發。上層節點少，連線長。
Step 2：在每一層，往離查詢向量 q 更近的鄰居跳。沒有更近的鄰居時，下降一層。
Step 3：到底層（L0，有全部向量），小步搜尋，並記下附近的候選點。
Step 4：從候選取最近的 k 個，回傳。

小例子（示意）：
- 輸入：q =「請假流程」的向量，k = 3。
- 路徑：L2 節點 1 → 5；L1 節點 5 → 7 → 9；L0 節點 9 → 8。
- 輸出：節點 8、9、7。它們可能不是「真正最近」的 3 個。這就是「近似」。

## 決定與規則

使用者在這次討論沒有做選定。以下是 Claude 的選用建議。

- `[建議]` 資料少於幾萬筆時，用暴力搜尋就夠。`[未查證]`
- `[建議]` 資料多、要低延遲、記憶體夠時，選 HNSW。`[未查證]`
- `[建議]` 記憶體吃緊時，考慮 IVF 這類方法。IVF 比 HNSW 省記憶體，但常常較不準。`[未查證]`
- `[建議]` pgvector、Qdrant 等向量資料庫都支援 HNSW。`[未查證]`

## 容易搞錯

- 「向量相似搜尋」和「ANN」不能二選一。ANN 是做相似搜尋的其中一種方式。
- 「近似」的代價是可能漏掉真正最近的點。準確度與速度要取捨。
- 互動圖是簡化版：真實 HNSW 每個節點有多條連線，也有建圖（插入新向量）的步驟。

## 待決與下一步

- `[待決]` HNSW 的關鍵參數（M、efConstruction、efSearch）怎麼影響速度、準確度、記憶體。尚未學。
- `[待決]` HNSW 的建圖（插入）過程。尚未學。
- `[待決]` 與 IVF、PQ、DiskANN 等方法的實測比較。尚未學。
- 下一步：HNSW 的三個關鍵參數。

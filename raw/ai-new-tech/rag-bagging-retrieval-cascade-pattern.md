---
source_project: AI new tech & studies
source_file: claude/rag-bagging-retrieval-cascade-pattern.md
title: RAG：多路檢索（bagging 味道）加多層過濾（cascade）
first_exported: 2026-12-26
updated: 2026-12-26
---
---
name: rag-bagging-retrieval-cascade-pattern
aliases: [RAG ensemble, 多路檢索, 多層 rerank, cascade reranking, 級聯過濾, 粗篩到細篩, RAG gradient boosting, RAG bagging, LambdaMART]
date: 2026-12-23
sources: ["gradient boosting、bagging、bootstrap 複習與 RAG 設計討論, 2026-12-23", "https://arxiv.org/abs/2601.19535", "https://arxiv.org/abs/2603.27253", "https://frutik.github.io/awesome-search/Concepts/LambdaMART"]
related: [[Ensemble 方法與 Bias、Variance]], [[Rerank 三種比較方式：Pointwise、Pairwise、Listwise]]
---

# RAG：多路檢索（bagging 味道）加多層過濾（cascade）

## 一句話版本

先用多路找文件，求不漏。再一關一關過濾，求精準。

## 為什麼需要它（why）

- 單一查詢可能漏掉正確文件。
- 向量分數只看「像不像」。版本、日期、有沒有直接回答，需要另外判斷。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| reranker | 把找到的候選文件再排一次 |
| cascade | 級聯過濾。一關接一關，每關刪掉一些 |
| LambdaMART | 用 gradient-boosted decision trees 做排序的演算法 `[已查證]` |
| recall | 召回率。正確文件還在的比例 |

## 怎麼運作（how）

Step 1：多路檢索。三個 agent 或三種 prompt 各自找文件。
Step 2：取聯集。任一路找到就留下。
Step 3：粗篩。用便宜的方法（向量 + BM25）。
Step 4：中篩。用一個 reranker model。
Step 5：細篩。agent + prompt 從不同角度判斷。

小例子（示意）：
- 輸入：「最新的請假規定」。
- 過程：100 篇候選 → 粗篩 30 篇 → 中篩 10 篇 → 細篩 3 篇。
- 輸出：3 篇文件，2026 版排在 2023 版前面。

## 決定與規則

使用者提出的想法：只取 gradient boosting 的概念，用多個 agent + 不同 prompt 堆疊多層 rerank，由粗到細。使用者同意「三路 agent 比較像 bagging」。以下是 Claude 的評估。

- `[建議]` 這個分層設計合理。它是 cascade，不是 boosting。
- `[建議]` 多路結果取聯集，不用投票。（理由：只有一路找到的文件，可能正是關鍵。）
- `[建議]` 早期關卡以不漏為目標。貴的判斷放後面。
- `[建議]` 想多一點 boosting 味道：下一關看得到上一關的分數與理由，專查不確定的文件。各關分數加權相加。
- `[建議]` 每一關量 recall。多一關沒有讓結果變好，就拿掉。（理由：每關都花時間和 token。）

## 容易搞錯 / 失敗診斷

**Cascade 不是 boosting**

| | Cascade | Boosting |
|---|---|---|
| 後一步做什麼 | 在剩下的裡面再挑 | 修正前面的錯 |
| 結果怎麼合 | 只看最後一關 | 分數相加 |
| 前面的錯 | 救不回來 | 後面可補救 |

- 症狀：正確文件最後不見。原因：某一關刪掉了。修法：量每關 recall，修掉最多的那一關。
- 例子：3 關各保留正確文件的機率 95%，且互相獨立，最後約 86%（示意，算術 0.95³）。
- 多路 agent 借用的是 bagging 的想法。沒有重抽訓練資料，也沒有訓練模型。
- 三個 agent 用同一個模型，容易犯同樣的錯。角度要真的不同。
- 真正用到 gradient boosting 的接法是 LambdaMART reranker。它需要「哪篇文件有用」的訓練標記。有研究用 LLM 的回饋訓練它（LURE-RAG，只讀到搜尋摘要）。`[已查證]`
- 文件庫裡沒有答案時，多路與多層都沒用。要補文件。

## 待決與下一步

- `[待決]` 要不要採用這個設計。還沒實作，也沒量過。
- `[待決]` 各關分數要只看最後一關，還是加權相加。
- 下一步：學 recall@k，用它量每一關有沒有漏。

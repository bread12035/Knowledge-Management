---
source_project: AI new tech & studies
source_file: claude/retrieval-rerank-answerability-pattern.md
title: 摘要用來找，原文用來排，最後檢查能不能回答
first_exported: 2027-01-02
updated: 2027-01-02
---
---
name: retrieval-rerank-answerability-pattern
aliases: [rerank 看原文, 能不能回答的檢查層, answerability check, evidence check, Jev rerank, 品質分, static quality score, hotness, PageRank 類排序]
date: 2026-12-30
sources: ["agent retrieval 的摘要、rerank 與能否回答檢查（本 Project 對話）, 2026-12-30", "https://docs.typesafe.ai/primitives/noul", "https://docs.typesafe.ai/model-jaggedness/jev-1.13", "https://arxiv.org/html/2512.05334v1", "https://github.com/volcengine/OpenViking/blob/v0.4.18/docs/en/guides/01-configuration.md", "https://github.com/volcengine/OpenViking/pull/6057"]
related: [[Contextualize 加常問問題的索引方案]], [[rag-bagging-retrieval-cascade-pattern]], [[Rerank 三種比較方式：Pointwise、Pairwise、Listwise]], [[openviking-retrieval-concepts]], [[Reflection QA 改善 QQ retrieval、rerank、evaluator 方案]]
---

# 摘要用來找，原文用來排，最後檢查能不能回答

## 一句話版本

用便宜的摘要和問題找候選。用原文重排。最後檢查這組結果能不能回答 query。

## 為什麼需要它（why）

- 摘要在建索引時寫。寫的時候不知道之後會被問什麼。
- 摘要可能漏掉答案所在的細節。
- 排在前面的文件，不一定回答得了問題。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| rerank | 用 query 把已找到的候選再排一次 |
| answerability check | 檢查找到的內容能不能回答 query |
| static quality score | 和 query 無關的文件品質分 |
| Jev | TypeSafe AI 的決策模型。問是非題，回傳 yes 的機率 `[已查證]` |

## 怎麼運作（how）

Step 1：用索引（摘要、常問問題、原文）取 20 筆。
Step 2：用原文 rerank，留 5 筆。
Step 3：逐筆問「能不能回答」。
Step 4：再問一次「5 筆合起來夠不夠」。
Step 5：夠就回答並附出處。缺一部分就只搜缺的部分。完全沒有就改寫 query。到次數上限就回「找不到」。

小例子（示意）：
- 輸入：「到職第一年，特休可以預支嗎？」
- 過程：B 的原文寫「到職未滿一年不得預支」。
- 輸出：「不可以，依據 B。」

## 決定與規則

- `[決定]` rerank 不只看摘要，要看原文。
- `[決定]` 設計一層檢查，判斷 retrieval 結果能不能回答。包含「5 筆合起來夠不夠」。
- `[建議]` Step 3 可用 Jev 或公司內部小模型。公司資料能不能送外部 API 要先確認。
- `[建議]` 重搜要有次數上限。
- `[建議]` 「能回答」的機率門檻用自己的標註題決定。
- `[建議]` 品質分只在通過相關度後用來分高下。過期版本先用日期或版本濾掉。
- `[建議]` 品質分用「能回答次數 ÷ 被判定次數」，不用 rerank 名次扣分。沒被撈到的文件保持中性。

## 品質分的想法（討論中）

- 原本的想法是依 rerank 名次加扣分。已改成依「能不能回答」，見下一節。
- `[待決]` 使用者的想法：用 OpenViking LLM wiki 的連結數量當 PageRank。
  - `[建議]` 連結數只算入度，不是 PageRank。index 頁連結多，但不代表能回答。
- `[已查證]` OpenViking v0.4.18 設定文件有 `hotness_alpha`，把常被讀取或剛更新的內容加分。預設 0.0（關閉）。
- `[已查證]` OpenViking PR 6057（讀取時仍是 open）用 `related:` 連結擴充候選，但不用連結數量排名。

## 回饋迴圈：用「能不能回答」持續改進 rerank

- `[決定]` 能回答就加分，不能回答就扣分。分數在後面的輪次用來改進 rerank。這取代「依 rerank 名次加扣分」。

**分數可以改善兩件事（使用者的分法）**

| | 方法一：原文品質 | 方法二：原文和問題的關係 |
|---|---|---|
| 記在哪 | 原文 chunk | (問題或問法, chunk) 這一對 |
| 意思 | 高品質代表更能回答問題（推論） | 這個 chunk 適合回答這類問題 |
| 和 query 有關嗎 | 無關 | 有關 |

**用分數的方式**
- 用標記訓練 reranker：資料是 (query, chunk, 能或不能)。
- reranker 是 agent 時：把紀錄寫進 prompt。
- 整合進 OpenViking 的 `hotness_alpha`。

**注意 [建議]**
- 扣分只記在「問題和 chunk」的關係。不要扣原文品質。一段文件答不了這題，不代表它不好。
- 只有被撈到的 chunk 會被判定。沒撈到的保持中性。
- 判定可能出錯。定期抽樣人工檢查。
- `hotness_alpha` 現在看讀取次數和更新時間。要放入加扣分，需要改程式。`[未查證]`
- 合起來才能回答時，不要把單一 chunk 記成不能回答。

## 用 evals 決定哪個好（2026-12-30）

- `[決定]` 兩種方法都記下，用 AI evals 或 comparison 測試哪一個好。
  - 分數：方法一（原文品質）對方法二（問題和原文的關係）。
  - 索引：Q-Q 對加描述的摘要。見 `Contextualize 加常問問題的索引方案` 第 11 節。
- `[建議]` 同一批題目做 paired 比較。索引和分數分開測，一次只改一個。測試題不能是累積分數用過的題目。指標：recall@N、MRR、能回答的比例。

## 方法二怎麼記分 `[建議]`

存一張表，一列是一對 (過去的問題, chunk)：問題文字、問題向量、chunk_id、chunk 版本、能回答次數、判定次數。
- Step 1：新 query 進來，找相似度過門檻的過去問題。
- Step 2：查這些問題和各候選 chunk 的紀錄。
- Step 3：分數 =（能回答次數 + 1）÷（判定次數 + 2）。沒紀錄是 0.5，不加不減。
- chunk 改版後，舊紀錄失效。

**用 embedding 範圍代替每一句問題**
- `[待決]` 使用者的想法：一列改成 (一個 embedding 範圍, chunk)。可以接住各種變形問法，也減少表的筆數。
- `[建議]` 一個範圍 = 中心向量 + 相似度門檻 + 一句代表的真實問題（給人檢查）。
- `[建議]` 新 query 落在範圍內就用它的紀錄。落不進任何範圍就開新範圍。
- `[建議]` 風險：向量很近的問題，答案可能不同（例：未滿一年 / 滿一年）。門檻用「答案是否同一個 chunk」的標註問題對來定。
- `[建議]` 換 embedding model 時，範圍要重建。

## 品質分加連結做 PageRank（使用者的想法）

- `[待決]` 後面的 agent 常標註某 chunk 能回答好問題。這個品質分搭配連結，做類似 PageRank 的排序。
- `[建議]` 做法是 Personalized PageRank：起點權重用品質分，再沿連結傳遞。
- `[建議]` 風險：被連到的頁不一定能回答。熱門的越來越熱門。先和「只用品質分」比較，有變好才加連結。
- `[建議]` 品質分用比例，不用次數。用次數量到的是熱門度。
- 例（示意）：只用品質分時，只有 B 得高分。加連結時，B 連到的「請假流程」頁也分到一部分。

## 量測指標

- recall@N：正確文件有進前 N 筆的比例。用在第一階段。
- MRR：每題取「1 ÷ 第一個正確文件的名次」，再平均。沒找到算 0。用在排序。
- 例（示意）：3 題的正確文件名次是 1、3、沒進前 5。recall@5 = 2/3。MRR@5 = (1 + 1/3 + 0) / 3 = 4/9。

## 容易搞錯 / 失敗診斷

- rerank 和 sparse 混淆 → sparse 是第一階段的關鍵字比對。rerank 是之後用 query 重排候選。
- 正確文件沒出現 → 第一階段就漏掉 → rerank 救不回來。先量 recall@N。
- 版本或日期判錯 → Jev 官方列出日期比較不可靠 `[已查證]` → 用程式判斷。

## 待決與下一步

- `[待決]` 分數怎麼算、怎麼衰減。先用訓練、prompt、還是 hotness。
- `[未查證]` Jev 用在中文文件的準確度。
- `[未查證]` rerank 摘要和 rerank 原文在自己的資料上差多少。一篇研究顯示 GPT-4o 用摘要判斷相關性和用全文相近，但測的不是這個流程。
- 下一步：學 recall@N，先量基準。

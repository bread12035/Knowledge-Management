---
source_project: system design & code style
source_file: claude/rrf-score-fusion-reranker-hybrid-search-concepts.md
title: RRF、Score Fusion 與 Reranker：Hybrid Search 的「合併」與「重排」
first_exported: 2026-12-06
updated: 2026-12-06
---
# RRF、Score Fusion 與 Reranker：Hybrid Search 的「合併」與「重排」

> 整理自 2026-12-01 的學習對話。專案：system design & coding style。
> 相關文件：`claude/postgres-hub-hybrid-search-peer-spaced-repetition-pattern.md`（有可執行的 `rrf()`）、`claude/rag-methods-comparison.md`、`claude/postgres-sag-alias-golden-eval-pattern.md`。

## 一句話

Hybrid search 有兩條路（keyword 和 vector）。**Score fusion** 把兩份排名合成一份。**RRF** 是其中一種做法。**Reranker** 是第二階段，負責把少量候選排得更準。兩條路的結果也可以不做 fusion，直接取**聯集**再交給 Reranker（見第 7 節）。

## 1. 要解決的問題（Why）

- **Keyword search（BM25）**：比對字面。找得到精確名詞（例如 `SKIP LOCKED`）。找不到同義說法。
- **Vector search**：比對語意。找得到意思像的文字。找不到精確名詞。
- 兩條路各回傳一份排名。分數的尺度不同（BM25 可能是 12.7，cosine 可能是 0.83），不能直接相加。

## 2. RRF（Reciprocal Rank Fusion，倒數排名融合）

**定義**：不看分數，只看名次。每份排名裡，一篇文件得 `1 / (k + 名次)`。把所有排名的得分加總，再排序。k 常用 60。

**小例子**（k = 60）：

- Keyword 排名：`A, B, C`
- Vector 排名：`B, D, A`

| 文件 | Keyword | Vector | 總分 |
|---|---|---|---|
| B | 1/62 | 1/61 | 0.0325 |
| A | 1/61 | 1/63 | 0.0323 |
| D | 無 | 1/62 | 0.0161 |
| C | 1/63 | 無 | 0.0159 |

輸出：`B, A, D, C`。B 在兩條路都靠前，所以第一。只出現在一條路的文件仍保留，只是分數較低。

```python
def rrf(*rankings, k=60):
    score = {}
    for r in rankings:
        for pos, doc in enumerate(r, 1):
            score[doc] = score.get(doc, 0) + 1/(k+pos)
    return sorted(score, key=score.get, reverse=True)
```

## 3. Weighted sum 與 RRF 的差別

傳統做法 **Weighted sum**（加權總和）：`0.5 × keyword 分數 + 0.5 × vector 分數`。

問題：尺度不同。例如 BM25：A = 12.7、B = 3.1；cosine：B = 0.83、A = 0.78。權重 0.5 / 0.5 直接相加：A = 6.74，B = 1.97。A 大勝，只因為 BM25 數字大，不是 A 比較相關。

所以要先 **Normalization**（正規化，把分數壓到同一範圍，例如 0 到 1）。但正規化對極端高分敏感，一個離群值會把其他分數壓扁。

| | Weighted sum | RRF |
|---|---|---|
| 用什麼算 | 分數 | 名次 |
| 要先正規化嗎 | 要 | 不用 |
| 要調的參數 | 權重、正規化方式 | 幾乎只有 k |
| 優點 | 保留「差多少」，可細調 | 簡單、穩定、不怕尺度不同 |
| 缺點 | 對分數分布敏感，要調參 | 丟掉分數差距（第 1 名遠勝第 2 名，與只勝一點，看起來一樣） |

一句話：Weighted sum 看「差多少」。RRF 只看「排第幾」。

## 4. 其他融合方法

| 方法 | 一句話 |
|---|---|
| Normalized weighted sum（min-max 或 z-score） | 先正規化再加權。Weaviate 的 relative score fusion、Qdrant 的 DBSF 屬於這類。 |
| Borda count | 和 RRF 一樣只看名次，但名次與得分是線性關係。 |
| CombSUM / CombMNZ | 傳統 IR 做法：正規化分數相加；MNZ 再乘上「有幾條路找到它」。 |
| Reranker（cross-encoder） | 不是合併，是第二階段重排（見下一節）。 |
| Learning to rank | 用標註資料訓練模型，學出融合方式。效果最好，成本最高。 |

## 5. Reranker（cross-encoder）

**Why**：Vector search 把問題和文件**分開**轉成向量再比較（bi-encoder）。模型沒有把兩者放在一起讀過，會漏細節。例如問「怎麼避免重複送達」，文件寫「重送時會產生重複訊息」。字很像，向量很近，但文件沒有回答「怎麼避免」。RRF 只合併名次，不會改正這種錯誤。

**What**：Reranker 把「問題 + 一篇文件」**一起**讀進模型，輸出相關分數。這種模型叫 cross-encoder。它只能重排候選，不能找回沒進候選的文件。它很慢，因為每組「問題 + 文件」都要跑一次。

**How**：

- Step 1：Hybrid search 加 RRF，快速取前 50 筆。
- Step 2：Reranker 把 50 組「問題 + 文件」逐一打分。
- Step 3：依新分數排序，取前 5 筆。
- Step 4：把 5 筆交給 LLM 回答。

**小例子**（分數為示意用的假數字）：問題「Outbox 怎麼避免重複送達？」

| 文件 | 內容 | RRF 名次 | Reranker 分數 | 新名次 |
|---|---|---|---|---|
| B | Outbox 重送時會產生重複訊息 | 1 | 0.55 | 2 |
| A | 消費端用 idempotency key 去重 | 2 | 0.92 | 1 |
| D | Outbox 的 lease 機制 | 3 | 0.30 | 3 |

**為什麼不全部用 Reranker**：100 萬筆就要跑 100 萬次模型，太慢太貴。分工是：先縮小範圍，Reranker 在小範圍內排準。

## 6. RRF 的限制：一條路很高、另一條路沒找到

**問題**：BM25 排第 1，但 Vector 沒把它放進前 N 名（或反過來）。這篇文件會被擠掉嗎？

**答案**：有可能。RRF 獎勵「兩條路都同意」的文件。

**原因**：

- RRF 只看名次，每條路只取前 N 筆。
- 文件沒進某條路的前 N 名，那條路給它 0 分。
- 兩條路都有的文件，得分相加。

**小例子**（k = 60，最終取前 3）：

- BM25 排名：`X, Q, P, S, R`
- Vector 排名：`P, R, Q, S`（X 不在 Vector 的前 N 名）

| 文件 | BM25 | Vector | 總分 |
|---|---|---|---|
| P | #3 → 1/63 | #1 → 1/61 | 0.0323 |
| Q | #2 → 1/62 | #3 → 1/63 | 0.0320 |
| R | #5 → 1/65 | #2 → 1/62 | 0.0315 |
| S | #4 → 1/64 | #4 → 1/64 | 0.0313 |
| X | #1 → 1/61 | 無 | 0.0164 |

輸出：前 3 筆是 `P, Q, R`。X 是 BM25 的第 1 名，卻排在最後。X 可能是含精確名詞的文件：BM25 很確定，Vector 完全找不到。

**這不是 bug**，是設計。RRF 假設「兩條路都同意」比「一條路很肯定」更可靠。要保住單一路的強訊號，有三個做法：

1. 取大候選池：每條路取前 50 或 100 筆，文件比較容易同時進兩份名單。
2. Weighted RRF：給比較信任的那條路較高權重。
3. 不做 fusion，改用聯集再 Rerank（下一節）。

注意：Reranker 只能重排候選。被 RRF 擠出名單的文件，Reranker 看不到。所以候選池要夠大。

## 7. 聯集後 Rerank（不做 fusion）

**想法**：不合併名次。直接把 BM25 和 Vector 的候選取聯集，全部交給 Reranker 打分。

**為什麼可行**：Reranker 對每篇文件打的分數，在同一把尺上。所以不需要 fusion，也不用調 k 或權重。

**How**：

- Step 1：BM25 取前 N 筆。Vector 取前 N 筆。
- Step 2：兩份名單合併並去重（Dedupe，同一篇只留一份）。
- Step 3：Reranker 把每篇候選逐一打分。
- Step 4：依分數取前 5 筆，交給 LLM。

**小例子**（沿用第 6 節）：

- BM25 排名：`X, Q, P, S, R`
- Vector 排名：`P, R, Q, S`
- 聯集：`X, Q, P, S, R`（5 篇）

Reranker 分數（示意用的假數字）：X = 0.95、P = 0.90、Q = 0.70、R = 0.40、S = 0.30。

輸出：前 3 筆是 `X, P, Q`。X 被救回來了，因為 Reranker 看的是內容，不是兩條路的共識。

**比較**：

| | 先 RRF，再 Rerank | 聯集，再 Rerank |
|---|---|---|
| 單一路的強訊號 | 可能被擠掉 | 保留 |
| Reranker 要處理幾篇 | 少（RRF 先截斷） | 多（最多 2N 篇） |
| 延遲與成本 | 較低 | 較高 |
| 要調的參數 | k、權重 | 只有 N |
| 風險 | 偏好「共識」，可能漏掉單路強訊號 | 全靠 Reranker。它判斷錯，就沒有備援 |

聯集的做法丟掉了「兩條路都同意」這個訊號。這個訊號有時有用。

**折衷做法**：聯集太大時，先用 RRF 把 2N 篇縮到前 30 到 50 篇，再交給 Reranker。

## 8. 實務組合

- 做法 A：Keyword + Vector → RRF 合併取前 50 → Reranker 排前 5 → LLM 回答。
- 做法 B：Keyword + Vector → 取聯集並去重 → Reranker 排前 5 → LLM 回答。
- 折衷：做法 B 的聯集太大時，中間加一步 RRF 縮小範圍。

選哪個，用 golden dataset 量測，不用猜。

## 9. 下一步

學「怎麼量檢索品質」（Recall@k、MRR），才能證明做法 A、做法 B 哪個真的比較好。這可接到 `claude/structured-rag-golden-eval-hexagonal-pattern.md` 的 golden dataset 做法。

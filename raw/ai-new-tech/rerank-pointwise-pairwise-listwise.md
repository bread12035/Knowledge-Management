---
source_project: AI new tech & studies
source_file: claude/Rerank 三種比較方式：Pointwise、Pairwise、Listwise.md
title: Rerank 三種比較方式：Pointwise、Pairwise、Listwise
first_exported: 2026-12-05
updated: 2026-12-05
---
# Rerank 三種比較方式：Pointwise、Pairwise、Listwise

整理日期：2026-11-28
用途：學習 rerank（重新排序）時 LLM 看候選文件的三種方式，並記錄「先修剪候選，再 rerank」的設計想法。
證據標記：[來源] 出自第 6 節的論文，只讀到搜尋摘要；[一般知識] 通用做法，未另外查來源；[建議] 本討論的設計建議，尚未在你的專案驗證；[示意] 教學用的假設數字；[已驗算] 算術已檢查。

---

## 1. 一頁摘要

| # | 概念 | 一句話 |
| --- | --- | --- |
| 1 | Rerank | 先用 retriever 取回候選文件，再用更準的方法重新排序 |
| 2 | Pointwise | 一次看一份文件，給一個分數，最後依分數排序 |
| 3 | Pairwise | 一次看兩份文件，問哪一份更相關，再由很多次比較得到排序 |
| 4 | Listwise | 一次把整串文件給 LLM，直接輸出排序 |
| 5 | 三者的取捨 | 差別在「一次看幾份」：看越多，彼此能比較，但 context 越長 |

**一條主線：** retriever 取回 top N → 選一種 rerank 方式 → 取 top k。

---

## 2. 核心概念

### 2.1 三種方式

**範例：** 問題是「年假怎麼申請？」。候選有 A、B、C、D 四份文件。[示意]

**Pointwise（逐筆打分）**
- 一次只看一份文件，給一個分數。
- A = 0.9、B = 0.2、C = 0.7、D = 0.1。
- 依分數排序：A > C > B > D。
- 它像是老師一份一份改考卷。
- 常見實作：cross-encoder（把問題與單一文件一起輸入的專用小模型，輸出相關分數）[一般知識]。

**Pairwise（兩兩比較）**
- 一次看兩份，問「A 和 B 哪個更相關？」
- 要比很多次。完整比較 n 份要 n(n−1)/2 次。4 份要 6 次。200 份要 19,900 次 [已驗算]。
- 它像是一對一的比賽。
- 可以搭配 sorting algorithm（排序演算法，例如 heap sort）減少比較次數 [來源：Setwise 論文]。

**Listwise（整串排序）**
- 一次把 A、B、C、D 全部給 LLM，直接輸出「A > C > B > D」。
- 只要呼叫 1 次。LLM 能同時比較所有文件。
- 它像是老師把四份考卷攤開，一次排名次。
- 文件太多放不下時，用 sliding window（滑動窗口）：每次排一個視窗，再往前滑 [來源：RankGPT]。

### 2.2 取捨

| | Pointwise | Pairwise | Listwise |
| --- | --- | --- | --- |
| 一次看幾份 | 1 份 | 2 份 | 整串 |
| LLM 呼叫次數 | N 次（可平行） | 很多（完整比較 O(N²)） | 少（約 1 次，或 sliding window 幾次） |
| 文件彼此能比較嗎 | 不能 | 只能成對比 | 能 |
| 效果 | 較差 | 通常最好 | 好，常用折衷 |
| 效率 | 最高 | 最低 | 中到高 |
| 主要風險 | 分數不一致，不同文件的分數沒有共同尺度 [一般知識] | 成本高 | 文件太多超出 context；輸出順序受輸入順序影響 |

來源說明：
- 「Pairwise 效果最好但效率不足；Pointwise 效率最高但效果落後」[來源：Setwise 論文的比較結果]。
- 「Listwise 被視為效果與效率的最佳折衷，是常用的做法；挑戰是 context 長度與輸入順序影響結果」[來源：TourRank 論文的文獻回顧]。

---

## 3. 相關方法（三種方式的延伸）

| 方法 | 做法 | 解決什麼 |
| --- | --- | --- |
| RankGPT（2023） | Listwise + sliding window | 候選比 context 多 |
| Setwise（2023） | 一次給一小組文件，問「哪一份最相關」，配合排序演算法 | 降低 pairwise 的呼叫次數與 token 用量 |
| TourRank（WWW 2025） | 把候選分組，每組選出晉級者，一輪輪淘汰；用點數制加總多次結果 | context 有限、輸入順序影響結果 |
| BracketRank（2026） | 把 rerank 當成淘汰賽，依模型 context 上限自動分組 | 同上，針對需要推理的檢索 |
| Pre-filtering（2024） | rerank 前，先用 LLM 給每段 0 到 1 的相關分數，用門檻濾掉無關段落 | 無關段落會誤導 reranker |

---

## 4. 設計想法：先修剪候選，再 rerank [建議]

**想法（使用者提出）：** retrieve 取回較大的 top N，先用「分成兩組、Agent 選一組」的方式，多輪縮小候選，再接 rerank 取 top k。

**範例（N = 200，k = 5）[示意]：**
1. RAG 取回 200 份候選。
2. 用 embedding 分群，把 200 份分成 A、B 兩組，各 100 份。
3. Agent 看兩組的摘要，選出「明顯無關」的一組丟掉。剩 100 份。
4. 重複 2 到 3 輪，剩 25 到 50 份。
5. 用 rerank（例如 listwise）取 top 5。

**設計重點：**
- **丟掉比選擇安全。** 問「哪一組明顯無關？」，不要問「哪一組是答案？」。再加一個選項「兩組都有用」。這樣只丟明顯無關的，風險小。
- **丟錯組就救不回來。** rerank 再準，也選不到已被丟掉的文件。每一輪的錯誤會累積（例如每輪 95% 正確，10 輪後約 60%）[已驗算]。
- **分組要有意義。** 用分群或 metadata（部門、文件類型）切。隨機切兩半，Agent 無法判斷。
- **多文件才能回答的問題，不適合「只選一組」。**
- **要不要做，看 reranker：**
  - Reranker 是 LLM listwise：N 太大會超出 context，修剪有用。
  - Reranker 是 cross-encoder：直接 rerank 200 份可能就夠，不一定需要修剪。
- **驗證方法：** 每一輪記錄「標準答案文件還在不在」。這個比率是修剪的安全度（recall@N，每輪都量）。

**文獻狀態：** 截至 2026-11-28 的搜尋，沒有找到和這個組合完全相同的論文（語意分群、二選一、Agent 丟群、再 rerank）。最接近的是 TourRank（分組加淘汰）與 Pre-filtering（rerank 前先濾無關）。

---

## 5. 延伸：同樣三種方式也用在 LLM-as-judge [一般知識]

- Pointwise judge：直接給一個答案打分。
- Pairwise judge：比較 A、B 哪個更好。通常和人的判斷更一致，但有 position bias（位置偏好），要交換順序各判一次再合併。
- Listwise judge：一次排名多個答案。
- 相關文件：《Paired test 概念與範例指南》（judge 的輸出如何選檢定）、《AB test 評估 AI 指南》（judge 偏差）。

---

## 6. 來源

- Sun et al., "Is ChatGPT Good at Search? Investigating Large Language Models as Re-Ranking Agents"（RankGPT, 2023）：arxiv.org/abs/2304.09542
- Zhuang et al., "A Setwise Approach for Effective and Highly Efficient Zero-shot Ranking with Large Language Models"（2023，SIGIR 2024）：arxiv.org/abs/2310.09497
- Chen et al., "TourRank: Utilizing Large Language Models for Documents Ranking with a Tournament-Inspired Strategy"（WWW 2025）：arxiv.org/abs/2406.11678
- BracketRank（2026）：arxiv.org/abs/2604.08834
- "Re-Ranking Step by Step: Investigating Pre-Filtering for Re-Ranking with Large Language Models"（2024）：arxiv.org/abs/2406.18740
- 「LLM-guided Hierarchical Retrieval」（LATTICE, 2025）：arxiv.org/abs/2510.13217（相關：樹狀走訪式檢索，非 rerank）

---

## 7. 限定與待驗證

- 第 2.1 節的分數與文件是教學用示意。
- 論文內容多數只讀到搜尋摘要，沒有讀全文。數字與結論請以原文為準。
- 第 2.2 節「Pointwise 分數沒有共同尺度」是一般認知，沒有另外查來源。
- 第 4 節是設計建議，尚未實驗。修剪的實際損失要用你的資料量測。
- 還沒涵蓋：pairwise 結果如何用 Bradley-Terry / Elo 轉成排名、各方法的實測成本與延遲比較。

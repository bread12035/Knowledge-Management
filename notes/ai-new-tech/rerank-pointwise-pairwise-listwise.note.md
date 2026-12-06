---
raw: raw/ai-new-tech/rerank-pointwise-pairwise-listwise.md
raw_sha256: 2b01baf742e22097fe6cf3c9372c636967d1383cd3c5597a752017a8c63d60e6
source: ai-new-tech
title: Rerank 三種比較方式：Pointwise、Pairwise、Listwise
generated: 2026-12-06
---
# Rerank 三種比較方式：Pointwise、Pairwise、Listwise（note）

## 一句話
Rerank 的三種方式差在 LLM 一次看幾份文件（1 份、2 份、整串）：看越多越能互相比較，但 context 越長；另有一個未驗證的設計想法：rerank 前先分群、讓 Agent 丟掉明顯無關的一組，多輪修剪候選。

## 主張
原文證據標記對應：[來源]（只讀到論文搜尋摘要）→ {第三方}、[一般知識] → {討論結論}、[建議] → {我的判斷}、[示意] → {示意}；[已驗算] 的數字保留並註明。

### §1 一頁摘要
- Rerank 是先用 retriever 取回候選文件，再用更準的方法重新排序；主線是 retriever 取回 top N → 選一種 rerank 方式 → 取 top k {討論結論} (§1)
- 三種方式的差別在「一次看幾份」：看越多，文件彼此能比較，但 context 越長 {討論結論} (§1)

### §2.1 三種方式
- Pointwise 一次只看一份文件給一個分數，最後依分數排序 {討論結論} (§2.1)
- Pointwise 的常見實作是 cross-encoder：把問題與單一文件一起輸入、輸出相關分數的專用小模型 {討論結論} (§2.1)
- Pairwise 一次比兩份「哪個更相關」；完整比較 n 份要 n(n−1)/2 次，4 份 6 次、200 份 19,900 次（已驗算）{討論結論} (§2.1)
- Pairwise 可搭配排序演算法（例如 heap sort）減少比較次數 {第三方} (§2.1，Setwise 論文)
- Listwise 一次把整串文件給 LLM 直接輸出排序，只要呼叫約 1 次，LLM 能同時比較所有文件 {討論結論} (§2.1)
- Listwise 的文件放不進 context 時，用 sliding window 每次排一個視窗再往前滑 {第三方} (§2.1，RankGPT)

### §2.2 取捨
- LLM 呼叫次數：pointwise N 次且可平行；pairwise 完整比較 O(N²)；listwise 約 1 次或 sliding window 幾次 {討論結論} (§2.2)
- Pairwise 效果最好但效率最低；pointwise 效率最高但效果落後 {第三方} (§2.2，Setwise 論文)
- Listwise 被視為效果與效率的最佳折衷、是常用做法；挑戰是 context 長度與輸入順序會影響結果 {第三方} (§2.2，TourRank 文獻回顧)
- Pointwise 的主要風險是分數不一致：不同文件的分數沒有共同尺度（未另查來源）{討論結論} (§2.2, §7)

### §3 相關方法
- RankGPT（2023）：listwise 加 sliding window，處理候選比 context 多的情況 {第三方} (§3)
- Setwise（2023，SIGIR 2024）：一次給一小組文件問「哪一份最相關」，配合排序演算法，降低 pairwise 的呼叫次數與 token 用量 {第三方} (§3)
- TourRank（WWW 2025）：候選分組、每組選晉級者一輪輪淘汰，用點數制加總多次結果，對付 context 有限與輸入順序影響 {第三方} (§3)
- BracketRank（2026）：把 rerank 當淘汰賽，依模型 context 上限自動分組，針對需要推理的檢索 {第三方} (§3)
- Pre-filtering（2024）：rerank 前先用 LLM 給每段 0 到 1 的相關分數，用門檻濾掉會誤導 reranker 的無關段落 {第三方} (§3)

### §4 設計想法：先修剪候選，再 rerank（使用者提出的想法，尚未實驗，不是已定的決定）
- 想法：retrieve 取回較大的 top N，用「embedding 分群成兩組、Agent 丟掉明顯無關的一組」多輪縮小候選，再接 rerank 取 top k {我的判斷} (§4)
- 範例 N = 200、k = 5：分兩組各 100、Agent 看兩組摘要丟一組，重複 2 到 3 輪剩 25 到 50 份，再用 listwise 取 top 5 {示意} (§4)
- 丟掉比選擇安全：問「哪一組明顯無關？」而非「哪一組是答案？」，並提供「兩組都有用」選項 {我的判斷} (§4)
- 丟錯組救不回來，rerank 再準也選不到已丟掉的文件；每輪 95% 正確時 10 輪後約剩 60%（已驗算）{我的判斷} (§4)
- 分組要用分群或 metadata（部門、文件類型）切；隨機切兩半 Agent 無法判斷 {我的判斷} (§4)
- 需要多份文件才能回答的問題，不適合「只選一組」的修剪 {我的判斷} (§4)
- 修剪是否值得做取決於 reranker：LLM listwise 時 N 太大會超出 context，修剪有用；cross-encoder 直接 rerank 200 份可能就夠 {我的判斷} (§4)
- 驗證方法：每一輪記錄標準答案文件是否還在（每輪的 recall@N），當作修剪的安全度 {我的判斷} (§4)
- 截至 2026-11-28 沒找到完全相同組合的論文；最接近的是 TourRank（分組加淘汰）與 Pre-filtering（rerank 前先濾無關）{討論結論} (§4)

### §5 LLM-as-judge 的三種方式
- 同樣三種方式也用在 LLM-as-judge：pointwise 給單一答案打分、pairwise 比 A/B 哪個好、listwise 一次排名多個答案 {討論結論} (§5)
- Pairwise judge 通常和人的判斷更一致，但有 position bias，要交換順序各判一次再合併 {討論結論} (§5)

### §7 限定與待驗證
- 論文內容多數只讀到搜尋摘要、未讀全文，數字與結論以原文為準 {討論結論} (§7)
- 尚未涵蓋：pairwise 結果如何用 Bradley-Terry / Elo 轉成排名、各方法的實測成本與延遲比較 {討論結論} (§7)

## 變更
- （首次產生）

## 候選連結
- [[knowledge-retrieval-design]]：rerank 是檢索流程中「找與排」的一步；修剪再 rerank 是同一條主線的變形
- [[hybrid-search-rrf]]：RRF 合併排名在 rerank 之前；可對照「只看名次」與 LLM rerank
- [[reflection-qa]]：其中提到 rerank 訓練與評測資料
- [[contextual-chunk-index]]、[[retrieval-sufficiency-evaluator]]：同屬 RAG 檢索品質的相鄰做法
- [[grader-alignment]]、[[paired-test]]：§5 pairwise judge 的 position bias 與交換順序；原文指向《Paired test 概念與範例指南》
- [[ai-evaluation]]、[[golden-dataset]]：§4 每輪量 recall@N 需要帶標準答案文件的題庫
- [[deterministic-over-llm]]：cross-encoder / embedding 分群能做的部分不一定要交給 LLM
- system-design 對應概念：排序演算法與比較次數（O(N²) vs heap sort）、tournament / bracket 式分組淘汰（類似分治、map-reduce）、多階段 filter 漏斗（每階段 recall 損失累積，類似 pipeline 的錯誤傳遞）、批次大小受 context 上限限制（類似 batch size 與記憶體上限的取捨）

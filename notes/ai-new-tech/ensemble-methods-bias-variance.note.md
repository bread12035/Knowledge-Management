---
raw: raw/ai-new-tech/ensemble-methods-bias-variance.md
raw_sha256: e361f7b04d0926422be09e2e6172a07ba99a2de52c0f076036b8e9bc89638142
source: ai-new-tech
title: Ensemble 方法與 Bias、Variance
generated: 2026-12-13
---
# Ensemble 方法與 Bias、Variance（note）

## 一句話
先判斷錯誤是 bias（每次錯得一樣）還是 variance（每次錯得不同）再選方案：投票與 bagging 降 variance，boosting 與補資訊降 bias；成員錯誤越相關，ensemble 越沒用。

## 主張
原文證據標記對應：[一般知識] → {討論結論}、[建議] → {我的判斷}、[示意] → {示意}；[已驗算] 的數字保留並註明。原文說明全文是機器學習通用概念，這次沒有另外查來源。

### §1 一頁摘要
- Ensemble 是多個成員加上聚合，目的是比單一成員更準；主線是先看錯誤是 bias 還是 variance，再選方案 {討論結論} (§1)
- Bagging 和投票主要降 variance；boosting 主要降 bias {討論結論} (§1)

### §2.1 Bias、Variance、Noise
- Bias 是每次往同一方向錯，來自知識缺口或理解錯誤；variance 是每次答案不同，來自資料或取樣的隨機性；noise 是資料本身的不確定性，任何方法都無法消除 {討論結論} (§2.1)
- 預期誤差 ≈ bias² + variance + noise {討論結論} (§2.1)

### §2.2 為什麼分開看
- Variance 大的症狀是同一題多次執行答案不一致，用投票或 bagging 平均掉；只加新資訊沒用 {討論結論} (§2.2)
- Bias 大的症狀是每次錯得一樣，用補新資訊、換方法或 boosting；多跑幾次再投票沒用，因為多數也是錯的 {討論結論} (§2.2)

### §2.3 為什麼投票只能降 variance
- 三個各 70% 正確、錯誤彼此獨立的成員，多數決正確率 78.4%；三者錯誤完全相關時仍是 70%（已驗算）{示意} (§2.3)
- 平均 n 個成員後的 variance = ρσ² + (1 − ρ)σ²/n，ρ 是成員間相關係數 {討論結論} (§2.3)
- σ² = 1、n = 5 時，ρ = 0 → 0.2、ρ = 0.5 → 0.6、ρ = 1 → 1.0（已驗算）{示意} (§2.3)
- 成員越不同（ρ 越小）ensemble 越有效；成員有同一個盲點等於 ρ 接近 1，投票沒用，這就是 bias {討論結論} (§2.3)

### §3.1 Voting / Averaging
- 分類取多數、數值取平均；soft voting 是平均各成員給的機率再取最高 {討論結論} (§3.1)
- 投票主要降 variance，前提是成員錯誤不太相關；成員有相同盲點時沒用 {討論結論} (§3.1)

### §3.2 Bootstrap
- Bootstrap 是從 n 筆資料抽出再放回 n 次得到新樣本，同一筆可能被抽到多次或一次都沒抽到 {討論結論} (§3.2)
- Bootstrap 兩個用途：重複抽樣上千次算統計量的信賴區間，以及當 bagging 的基礎 {討論結論} (§3.2)
- Bootstrap 本身不是 ensemble，是產生多份不同資料的工具 {討論結論} (§3.2)

### §3.3 Bagging
- Bagging 對 B 份 bootstrap 樣本各訓練一個模型，可平行，預測時投票或平均 {討論結論} (§3.3)
- Random Forest 是 bagging 加上每次分裂只看隨機一部分特徵，讓樹之間更不同（ρ 更小）{討論結論} (§3.3)
- Bagging 適合 variance 大、bias 小的模型（例如很深的決策樹）；基本模型 bias 大時幫不上忙 {討論結論} (§3.3)

### §3.4 Boosting
- Boosting 依序訓練成員，提高前一個答錯資料的權重，最後加權組合；AdaBoost 調資料權重，Gradient Boosting 擬合前一輪殘差 {討論結論} (§3.4)
- Boosting 主要降 bias（弱模型疊出強模型），也降一些 variance {討論結論} (§3.4)
- Boosting 不能平行，且容易被雜訊誤導，把標錯的資料當難題反覆學 {討論結論} (§3.4)

### §3.5 Stacking
- Stacking 另訓練一個 meta-model，輸入各成員的預測、輸出最終答案；降 bias 或 variance 視情況而定 {討論結論} (§3.5)
- Meta-model 要用成員沒看過的資料訓練，否則過擬合，因此需要額外資料 {討論結論} (§3.5)

### §3.6 Mixture of Experts
- MoE 由 router（gating network）決定輸入交給哪個專家或各專家權重，讓專家專注一類資料以降 bias {討論結論} (§3.6)
- Router 判斷錯時專家再強也沒用；專家之間的資料分布要夠分開 {討論結論} (§3.6)
- LLM 內部的 sparse MoE 是模型架構；系統層級路由到不同 agent 是類似概念，但不是同一件事 {討論結論} (§3.6)

### §4 對應到 agent 寫 SQL
- 把 ensemble 用在 LLM 是類比，不是原本的統計定義 {我的判斷} (§4)
- Voting：同一 agent 產生 5 個 SQL 全部執行，依執行結果分組取最大組 {示意} (§4)
- Bootstrap：從 20 個範例的庫抽出再放回 3 個當 few-shot；評估時對 200 題重複抽樣 1000 次算準確率信賴區間 {示意} (§4)
- Boosting：第 2 次嘗試看到第 1 次的執行錯誤再修正，或把常失敗的題目加進範例庫 {示意} (§4)
- Stacking 是 selector 學會哪類題目該信哪個 agent；系統層級 MoE 是 router 依題型（單表、多表 join、時間統計）分給對應 agent 或 prompt {示意} (§4)
- Variance 例：5 次中 3 次正確、1 次 BETWEEN 漏掉 10/31、1 次 MONTH 混入去年 10 月，投票 3/5 勝出正確 {示意} (§4)
- Bias 例：5 次都用已過期的 `resign_flag` 欄位，投票 5/5 一致但全錯；解法是補欄位說明、領域規則、正確範例，不是多跑幾次 {示意} (§4)
- 判斷規則：多次執行答案不一致且多數常對 → variance 為主，用投票或 bagging；答案一致但都錯 → bias 為主，補資訊或改方法 {我的判斷} (§4)

### §5 限定與待驗證
- 同一個 LLM 產生的候選之間錯誤通常不獨立，實際改善會比 78.4% 小 {我的判斷} (§5)
- LLM 取樣不是真正的 bootstrap，prompt 變體也不是獨立訓練；bias/variance 分解在 LLM 上沒有嚴格定義 {我的判斷} (§5)
- 尚未涵蓋：debate、self-refine、verifier，以及如何在 SQL 任務實測 bias 與 variance 的比例 {討論結論} (§5)

## 變更
- （首次產生）

## 候選連結
- 本 source / 既有 wiki：rerank-strategies（聚合時「怎麼選」，原文列為相關文件）、paired-test（bootstrap 信賴區間與評估）、ai-evaluation、golden-dataset（把失敗題加進範例庫）、error-analysis-loop（boosting 式回填失敗）、grader-alignment、two-layer-judge-check（多次判定與一致性）、agent-orchestration-patterns（多 agent 投票、路由）、deterministic-over-llm（依執行結果分組，而非讓 LLM 判斷）
- system-design：redundancy 與共因失效（ρ 接近 1 的冗餘無效，對應 N-version programming）、依類型路由到不同 handler 或 worker（MoE 類比）、重試 vs 修根因（variance 型錯誤重試有效、bias 型錯誤要改設計）、hybrid-search-rrf（多個排名器聚合）

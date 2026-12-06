---
raw: raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md
raw_sha256: 6dccad0b5fe3c2bda0af3dab373c5c1be7b9b72439cc1deeaaff44e5d4120034
source: ai-new-tech
title: Pointwise 加 Pairwise 兩層檢查設計：Evaluator 與 SQL Agent
generated: 2026-12-06
---
# Pointwise 加 Pairwise 兩層檢查設計：Evaluator 與 SQL Agent（note）

## 一句話
第一層 pointwise 依 rubric 給 1 到 5 分保留絕對尺度；只在容易錯的相鄰分數才啟動第二層 pairwise，把答案和相鄰分數的 anchor 兩種順序各比一次，兩次一致且與第一層矛盾才重打一次，仍矛盾交給人；是否值得要用人工標註和便宜基準線驗證。

## 主張
原文證據標記對應：[來源]（論文）→ {第三方}（多數只讀到搜尋摘要）；[來源] 指向其他 project 文件 → {討論結論}；[一般知識] → {討論結論}；[建議] → {我的判斷}（原文明說是本討論的設計建議、尚未在專案驗證，不是使用者決定）；[示意] → {示意}；[已驗算] 的數字保留並註明。

### §1 一頁摘要
- 主線：pointwise 保留絕對尺度 → pairwise 只做局部比較 → 有矛盾才修正 → 用人工標註驗證有沒有變好 {我的判斷} (§1)

### §2 為什麼這樣設計
- Pointwise 的優點是每個答案有絕對分數，可跨批次追蹤 {討論結論} (§2)
- Pointwise 分數對 prompt 小改動敏感；研究定義三種 scoring bias：rubric order bias、score ID bias、reference answer score bias（arXiv 2506.22316）{第三方} (§2)
- Pairwise 相對比較通常更容易、更一致 {討論結論} (§2)
- Pairwise 的分數沒有絕對意義，跨題目不能直接比（arXiv 2609.35739 引 Yan et al. 2024）；且有位置偏好（arXiv 2306.05685、2406.07791）{第三方} (§2)
- 兩者合用：pointwise 提供尺度，pairwise 只用在邊界，不需要絕對意義 {我的判斷} (§2)
- 給 judge 一份人寫的正確參考答案有幫助（arXiv 2503.05061）{第三方} (§2)

### §3.1 前置：rubric 與 anchor
- 每個分數寫清楚標準，並準備 1 到 2 個專家標註的 anchor（範例答案）{討論結論} (§3.1)
- Anchor 只從開發集挑，不用驗收集；同分數多個 anchor 時隨機選一個，避免對單一範例過擬合 {我的判斷} (§3.1)
- 用人工標註做第一層分數 vs 人工分數的 confusion matrix，找出最常搞混的相鄰分數對 {討論結論} (§3.1)
- 80 題範例（已驗算）：錯誤 29 題中 3 與 4 互相搞混 22 題，約 76%，所以第二層優先檢查 3/4 邊界 {示意} (§3.1)

### §3.2 執行步驟
- 第一層輸出固定欄位：`score`、`reason`、`criteria_met`、`criteria_missing`、`runner_up`（第二可能的分數）{討論結論} (§3.2)
- 先寫理由再給分；能取得機率時用機率加權分數並看機率分布（G-Eval，arXiv 2303.16634）{第三方} (§3.2)
- 第二層觸發條件（任一成立）：分數屬容易錯的分數；`runner_up` 是相鄰分數且 judge 自認接近；相鄰分數機率 ≥ 0.25（門檻是示意）；都不成立就直接採用第一層 {我的判斷} (§3.2)
- 第一層給 s 分時，第二層比兩次：答案 vs s+1 分 anchor、答案 vs s−1 分 anchor，問「好、一樣、還是差」{我的判斷} (§3.2)
- 給 judge 的 anchor 不附分數標籤，分數對應由程式處理，以避免 reference answer score bias（依 arXiv 2506.22316 推論）{我的判斷} (§3.2)
- 每個比較把答案與 anchor 的順序對調各判一次 {討論結論} (§3.2)
- 第二層用不同 prompt，可能的話用不同模型，減少與第一層相同的盲點 {我的判斷} (§3.2)
- 決策表：對 s+1「差」且對 s−1「好」→ 確認 s；對 s+1「好或一樣」且兩順序一致 → 建議升 s+1 並重打；對 s−1「差或一樣」且兩順序一致 → 建議降 s−1 並重打；兩順序結果不同 → 標低信心、不重打、交人或補樣本 {我的判斷} (§3.2)
- 重打時給第一層第二層的比較結果與理由，要求引用 rubric 條目重新給分，不直接告訴它「應該是幾分」，避免順從 {我的判斷} (§3.2)
- 重打最多一次：與第二層一致就採用；仍矛盾標低信心交人；無人可審時採第二層方向，因為它是和 anchor 直接比較的結果 {我的判斷} (§3.2)
- 不重打第二次，避免 3 → 4 → 3 來回擺盪 {我的判斷} (§3.2)

### §4 Evaluator 範例（HR 年假問答，虛構）
- 範例 A：缺「連續超過 5 天需加簽」的答案，對 4 分 anchor 兩順序都「差」、對 2 分 anchor 都「好」→ 確認 3 分 {示意} (§4)
- 範例 B：只缺次要資訊（試用期）的答案，第一層誤給 3 分；對 4 分 anchor 兩順序都「一樣」→ 重打後改為 4 分；顯示第一層把「缺次要資訊」當成「缺主要條件」，第二層用 anchor 抓到 {示意} (§4)
- 範例 C：對 4 分 anchor 原順序「差」、對調後「一樣」→ 標低信心，不重打 {示意} (§4)
- 成本（已驗算）：第二層 2 個比較 × 2 種順序 = 4 次呼叫；假設 40% 啟動第二層、15% 重打，平均每題 1 + 0.4 × 4 + 0.15 = 2.75 次呼叫 {示意} (§4)

### §5 SQL agent 範例
- SQL 第一層針對易錯處（來自 error analysis 的失敗分類：日期邊界、join 類型、聚合、欄位選擇、dialect）逐項打分 {示意} (§5)
- 日期條件 rubric 的 5 分是半開區間 `>= 起日 AND < 次月起日`；`leave_date` 是 datetime 時 `BETWEEN '2026-10-01' AND '2026-10-31'` 會漏掉 10/31 00:00 之後的資料 {示意} (§5)
- 範例中兩種寫法都執行：BETWEEN 得 IT 6、半開區間得 IT 7（正確），差 1 筆是 10/31 下午離職者 {示意} (§5)
- SQL 有執行結果可驗證，第二層用執行結果的差異當證據比 LLM 意見可靠；LLM pairwise 只在沒有客觀驗證時才需要 {我的判斷} (§5)

### §6.1–6.2 驗證資料與比較版本
- 驗證需 100 到 200 題領域人員的人工標註，每個分數都要有題，特別要有相鄰分數的邊界題 {討論結論} (§6.1)
- 分開發集與驗收集；anchor 與 rubric 只用開發集調，驗收集只在最後看一次 {討論結論} (§6.1)
- 比較四個版本：B0 只有 pointwise；B1 pointwise 取樣 5 次平均（arXiv 2412.05579）；B2 G-Eval 機率加權；B3 兩層設計 {第三方} (§6.2)
- B3 沒贏過便宜基準 B1 或 B2，就不值得多花成本 {我的判斷} (§6.2)

### §6.3–6.4 指標與檢定
- 指標：quadratic weighted kappa、完全一致率與 ±1 一致率、邊界正確率（只看人工 3、4 分題）、穩定度（同題評 k 次的不一致比例）、順序一致率、重打率、正確翻轉與錯誤翻轉、平均每題呼叫次數 {討論結論} (§6.3)
- 重打後分數朝人工分數靠近算正確翻轉，遠離算錯誤翻轉 {討論結論} (§6.3)
- 每題記 B0、B3 是否與人工分數相同，數 b（B0 對 B3 錯）與 c（B0 錯 B3 對），用 McNemar exact test 檢定，並看正確翻轉是否明顯多於錯誤翻轉 {討論結論} (§6.4)

### §6.5–6.7 檢查附和、消融、判斷標準
- 確認率（第二層確認第一層的比例）接近 100% 可能只是附和 {討論結論} (§6.5)
- Mutation test：把好答案刪掉一個主要條件，看第二層是否抓到 {討論結論} (§6.5)
- 不給 anchor、只給 rubric 文字做對照，驗證 anchor 有沒有用 {討論結論} (§6.5)
- 消融：第二層同模型 vs 不同模型、重打有無附理由、單邊（只比 s+1）vs 雙邊（比 s+1 與 s−1）{討論結論} (§6.6)
- 預期標準：B3 的邊界正確率與 weighted kappa 優於 B1 且 CI 不重疊或 McNemar 顯著；重打率低於約 20%；錯誤翻轉遠低於正確翻轉 {我的判斷} (§6.7)
- 重打率太高代表第一層 rubric 本身有問題，要先修 rubric {我的判斷} (§6.7)

### §7 風險與對策
- 兩層用同一模型時錯誤相關、第二層只是附和；對策是不同 prompt 或模型、看確認率、做 mutation test {討論結論} (§7)
- 直接問「3 分對不對」容易得到「對」；改問「比較好、一樣、還是差」{討論結論} (§7)
- Anchor 偏差：每個分數多個 anchor、隨機選、不附分數標籤 {討論結論} (§7)
- 本設計只提升 evaluator 的穩定度與和專家的一致性，仍不代表 User；要用專家標註與被動訊號持續對照 {討論結論} (§7)

### §8–9 參考與限定
- 參考：CHASE-SQL（候選產生與 pairwise 選擇，arXiv 2410.01943）、CSC-SQL（執行結果投票、前兩名交 LLM，arXiv 2505.13271）、LLM-as-a-Judge 文獻回顧（self-verification、score smoothing，arXiv 2411.15594）{第三方} (§8)
- 沒有找到與本設計完全相同的論文；最接近的是 G-Eval、judge self-verification 與 self-debiasing、CHASE-SQL 的 pairwise 選擇 {討論結論} (§9)
- 第 3.1、4、5 節的分數、題數、機率門檻、成本都是教學示意；HR 政策、rubric、anchor 是虛構的 {討論結論} (§9)
- 「不給 judge 看 anchor 分數標籤」沒有直接實驗證明是最好做法；第二層重打是否比多次取樣平均更有效仍待第 6 節實驗驗證 {我的判斷} (§9)
- 尚未涵蓋：anchor 數量、機率門檻怎麼定、多維度 rubric、第二層 judge 的 prompt 範本 {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- 本 source wiki：grader-alignment（kappa、McNemar、mutation test、順序交換）、paired-test（§6.4 的 McNemar）、golden-dataset（開發集 / 驗收集分離、邊界題）、ai-evaluation（topic）、error-analysis-loop（SQL 易錯處清單來自失敗分類）、deterministic-over-llm（SQL 用執行結果驗證，不靠 LLM 意見）、retrieval-sufficiency-evaluator（evaluator 設計）、primary-guardrail-gate（重打率、錯誤翻轉當門檻）
- 本 source 其他文件：model-evals-product-evals（6.2 校準 judge、6.3 順序交換）、paired-test-guide（2.5 McNemar）；原文提到但尚未匯入的《Rerank 三種比較方式》《Ensemble 方法與 Bias、Variance》
- system-design：golden-regression-gate（固定案例擋退步）、escalation 與停止條件（重打上限一次、仍矛盾交人，對應 saga-compensation 的「用盡重試交人」）、retry 上限避免振盪、執行結果當 ground truth 的驗證（SQL 半開區間的日期邊界處理）

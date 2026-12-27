---
id: two-layer-judge-check
title: Pointwise 打分加 pairwise 邊界檢查（Two-layer judge check）
type: pattern
summary: 第一層 pointwise 依 rubric 打分保留絕對尺度；只在容易錯的相鄰分數才啟動第二層，和相鄰分數的 anchor 兩種順序各比一次，矛盾才重打一次，仍矛盾交人；要用人工標註與便宜基準線驗證值不值得
domains: [ai-new-tech]
sources: [raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md#2, raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md#3, raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md#4, raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md#5, raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md#6, raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md#7, raw/ai-new-tech/pointwise-pairwise-two-layer-check-design.md#9]
evidence: [第三方, 討論結論, 我的判斷, 示意]
related: [grader-alignment, rerank-strategies, paired-test, golden-dataset, deterministic-over-llm, error-analysis-loop, llm-judge-calibration]
status: active
created: 2026-12-06
last_dreamed: 2026-12-27
review_count: 1
next_review: 2027-01-03
---
# Pointwise 打分加 pairwise 邊界檢查（Two-layer judge check）

> 第一層 pointwise 依 rubric 打分保留絕對尺度；只在容易錯的相鄰分數才啟動第二層，和相鄰分數的 anchor 兩種順序各比一次，矛盾才重打一次，仍矛盾交人；要用人工標註與便宜基準線驗證值不值得

## 重點
- Pointwise 有絕對分數、可跨批次追蹤，但對 prompt 小改動敏感（rubric order、score ID、reference answer score 三種 bias）；pairwise 較一致，但分數沒有絕對意義且有位置偏好 {討論結論}{第三方}
- 合用：pointwise 提供尺度，pairwise 只用在邊界 {我的判斷}
- 用人工標註做第一層 vs 人工的 confusion matrix，找最常搞混的相鄰分數對；範例中 29 題錯誤有 22 題是 3/4 互混 {討論結論}{示意}
- 第二層問「比 anchor 好、一樣、還是差」，不問「3 分對不對」（容易得到「對」）；每個比較對調順序各判一次 {討論結論}
- 重打最多一次，避免 3 → 4 → 3 擺盪；仍矛盾就標低信心交人 {我的判斷}
- 這個設計只提升 evaluator 的穩定度與和專家的一致性，仍不代表 User {討論結論}

## 細節
- 第一層輸出：`score`、`reason`、`criteria_met`、`criteria_missing`、`runner_up`；先寫理由再給分；能取得機率時看機率分布（G-Eval）{討論結論}{第三方}
- 第二層觸發（任一）：分數屬易錯分數、`runner_up` 是相鄰分數、相鄰分數機率 ≥ 0.25（門檻是示意）{我的判斷}
- Anchor 只從開發集挑、不附分數標籤（分數對應由程式處理）；同分多個 anchor 隨機選 {我的判斷}
- 第二層用不同 prompt，可能的話用不同模型，減少相同盲點 {我的判斷}
- 決策：對 s+1「差」且對 s−1「好」→ 確認；對 s+1「好或一樣」且兩順序一致 → 升並重打；對 s−1「差或一樣」→ 降並重打；兩順序不同 → 低信心 {我的判斷}
- 成本示意：第二層 4 次呼叫，40% 啟動、15% 重打時平均每題 2.75 次 {示意}
- SQL agent：有執行結果時，用執行結果的差異當證據比 LLM 意見可靠（BETWEEN 漏掉 10/31 下午的資料）；LLM pairwise 只在沒有客觀驗證時才需要 {示意}{我的判斷}

## 在設計中怎麼用
- 驗證：100 到 200 題人工標註，分開發集與驗收集；比 B0 只 pointwise、B1 取樣 5 次平均、B2 G-Eval 機率加權、B3 兩層設計；B3 沒贏 B1 或 B2 就不值得 {討論結論}{我的判斷}
- 指標：quadratic weighted kappa、±1 一致率、邊界正確率、穩定度、重打率、正確與錯誤翻轉；B0 vs B3 用 McNemar（[[paired-test]]）{討論結論}
- 檢查附和：確認率接近 100% 可能只是附和；做 mutation test 與「不給 anchor」的對照 {討論結論}
- 重打率高於約 20% 代表 rubric 本身有問題，先修 rubric {我的判斷}
- 能客觀驗證的部分先用程式驗證（[[deterministic-over-llm]]）。

## 未解與衝突
- 「不給 anchor 分數標籤」沒有直接實驗證明；重打是否比多次取樣平均更有效待實驗；anchor 數量、機率門檻、多維度 rubric 未涵蓋 {我的判斷}{討論結論}

## 相關
- [[grader-alignment]]：judge 與人的一致性
- [[rerank-strategies]]：pointwise / pairwise 的一般取捨
- [[paired-test]]：McNemar 比較版本
- [[golden-dataset]]：開發集與驗收集分開
- [[deterministic-over-llm]]：能執行驗證就不用 LLM 判斷
- [[error-analysis-loop]]：易錯處的來源
- [[llm-judge-calibration]]：第一層 judge 的校準

---
id: ensemble-bias-variance
title: Ensemble 與 bias / variance 診斷（Ensemble and bias-variance）
type: concept
summary: 先判斷錯誤是 bias（每次錯得一樣）還是 variance（每次錯得不同）再選方案：投票與 bagging 降 variance，boosting 與補資訊降 bias；成員錯誤越相關，投票越沒用
domains: [ai-new-tech]
sources: [raw/ai-new-tech/ensemble-methods-bias-variance.md#1, raw/ai-new-tech/ensemble-methods-bias-variance.md#2, raw/ai-new-tech/ensemble-methods-bias-variance.md#3, raw/ai-new-tech/ensemble-methods-bias-variance.md#4, raw/ai-new-tech/ensemble-methods-bias-variance.md#5, raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#8, raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#9]
evidence: [討論結論, 我的判斷, 示意]
related: [bootstrap-confidence-interval, agent-orchestration-patterns, two-layer-judge-check, error-analysis-loop, deterministic-over-llm]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# Ensemble 與 bias / variance 診斷（Ensemble and bias-variance）

> 先判斷錯誤是 bias（每次錯得一樣）還是 variance（每次錯得不同）再選方案：投票與 bagging 降 variance，boosting 與補資訊降 bias；成員錯誤越相關，投票越沒用

## 重點
- 預期誤差 ≈ bias² + variance + noise：bias 是每次往同一方向錯（知識缺口、理解錯）、variance 是每次答案不同（取樣隨機）、noise 任何方法都無法消除 {討論結論}
- Variance 大 → 投票、bagging 平均掉，只加新資訊沒用；bias 大 → 補新資訊、換方法、boosting，多跑幾次投票沒用，因為多數也是錯的 {討論結論}
- 平均 n 個成員後 variance = ρσ² + (1 − ρ)σ²/n：成員錯誤越相關（ρ 越大）越沒效；有同一個盲點等於 ρ ≈ 1，這就是 bias {討論結論}
- 三個各 70%、錯誤獨立的成員多數決得 78.4%；錯誤完全相關時仍是 70%（已驗算）{示意}
- 診斷法：設定不變，每題跑 5 次；全對是穩定對、全錯是穩定錯（bias，補資訊）、1 到 4 次對是不穩定（variance，投票可救）{討論結論}

## 細節
| 方法 | 做法 | 主要降 | 注意 {討論結論} |
| --- | --- | --- | --- |
| Voting / averaging | 多數決或平均；soft voting 平均機率 | variance | 成員錯誤不能太相關 |
| Bagging | 每份 bootstrap 樣本訓練一個模型再投票；Random Forest 再隨機選特徵讓樹更不同 | variance | 基本模型 bias 大時沒用 |
| Boosting | 依序訓練，加重前一個答錯的資料（AdaBoost）或擬合殘差（Gradient Boosting） | bias | 不能平行；會把標錯的資料當難題反覆學 |
| Stacking | meta-model 學怎麼組合各成員 | 視情況 | meta-model 要用成員沒看過的資料訓練 |
| Mixture of Experts | router 把輸入分給專家 | bias | router 錯了專家再強也沒用 |

**對應到 agent 寫 SQL**（類比，不是統計定義）{示意}{我的判斷}：
- Voting：同一個 agent 產生 5 個 SQL，全部執行，依執行結果分組取最大組；比的是執行結果，不是 SQL 文字
- Variance 例：5 次中 1 次 `BETWEEN` 漏掉 10/31、1 次 `MONTH()` 混入去年 10 月，投票 3/5 選對
- Bias 例：5 次都用已過期的 `resign_flag` 欄位，5/5 一致但全錯；解法是補欄位說明與正確範例
- 範例：200 題中穩定對 130、穩定錯 30、不穩定 40 → 單次 77.4%、5 次多數決 80%、天花板 85%，因為穩定錯的題投票救不回來

## 在設計中怎麼用
- 先診斷再花錢：不穩定的題多才值得做投票或 bagging（約 N 倍 token）；穩定錯的題多就先補資訊 {討論結論}
- Agent 版 bagging 的變體要有差異但每個都合理（改 prompt、改流程、放回式抽 few-shot），不要故意做爛的變體 {討論結論}
- 投票有沒有用，用同一份 golden dataset 跑單一版與投票版，看 paired bootstrap 的差異區間（[[bootstrap-confidence-interval]]）{討論結論}
- 限制：同一個 LLM 產生的候選錯誤通常相關，實際改善小於理想；每題只跑 5 次是粗估，真實 20% 答對率的題約 33% 機會 5 次全錯而被誤判成 bias；LLM 上的 bias/variance 沒有嚴格定義 {我的判斷}{討論結論}

## 相關
- [[bootstrap-confidence-interval]]：量分數晃多大、比較兩版
- [[agent-orchestration-patterns]]：多模型委員會（Pattern 4）就是 ensemble
- [[two-layer-judge-check]]：多次取樣平均是 judge 的便宜基準線
- [[error-analysis-loop]]：穩定錯的題要讀失敗、補資訊
- [[deterministic-over-llm]]：SQL 用執行結果投票

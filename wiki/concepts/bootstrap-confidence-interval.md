---
id: bootstrap-confidence-interval
title: Bootstrap 與 paired bootstrap（Bootstrap confidence interval）
type: concept
summary: 在既有成績單上放回式重抽，估計分數因題目難易組合而晃多大；比較兩版用 paired bootstrap 重抽題號，讓題目運氣對兩邊相同而抵消；不用重跑 agent
domains: [ai-new-tech]
sources: [raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#1, raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#3, raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#4, raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#5, raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#6, raw/ai-new-tech/bootstrap-and-question-difficulty-distribution.md#10]
evidence: [討論結論, 示意]
related: [golden-dataset, paired-test, ensemble-bias-variance, ai-evaluation]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# Bootstrap 與 paired bootstrap（Bootstrap confidence interval）

> 在既有成績單上放回式重抽，估計分數因題目難易組合而晃多大；比較兩版用 paired bootstrap 重抽題號，讓題目運氣對兩邊相同而抵消；不用重跑 agent

## 重點
- 手上的 80% 只是「這批題目」的結果；換一批同樣題數的題目準確率會不同 {討論結論}
- 做法：從 n 題的對錯紀錄放回式抽 n 次成一組，重複 1000 到 10000 組，去掉最低與最高各 2.5% 得 95% 區間；只在既有紀錄上重抽，不用重跑 agent {討論結論}
- 每組抽的次數必須等於總題數，而且必須放回；每組只抽 10 題量到的是「只考 10 題的不穩」{討論結論}
- 比較 A、B：重抽題號，抽到一題就同時取 A 與 B 在該題的結果；分開重抽會把題目運氣混進差異、區間變寬 {討論結論}
- 區間太寬代表題庫太小，要加題，不是調 prompt；報分數時同時報區間 {討論結論}

## 細節
- 160 對、40 錯重抽 10000 組，95% 區間約 74.5% 到 85.5%（已驗算）{示意}
- 準確率 80% 時：50 題約 ±11%、200 題約 ±5.5%、800 題約 ±2.8%；題數變 4 倍，區間約縮一半 {示意}
- 能力固定（簡單 95%、中等 75%、難 50%）的 agent，只改題庫難易組成，準確率可從 71% 到 86.5% {示意}
- 200 題（A 78%、B 85%，A 對 B 錯 8、A 錯 B 對 22）：配對式差異區間 +2.0% 到 +12.5% 不含 0；分開重抽 −0.5% 到 +14.5% 含 0 {示意}
- 兩邊都對或都錯的題差異為 0，真正影響結果的只有不一致的題；同樣資料也可用 McNemar（[[paired-test]]）{討論結論}
- Bootstrap 重抽是為了量晃動；bagging 重抽是為了減少晃動（[[ensemble-bias-variance]]）{討論結論}

## 在設計中怎麼用
- Golden dataset 特別適合：題數少所以晃得大、新題要人工確認所以貴、重跑 agent 花 token 與時間 {討論結論}
- 改版決策時報 B − A 的 paired bootstrap 區間；下界接近 0 時改善可能很小 {討論結論}
- 限制：只反映手上這批題，看不到題庫沒涵蓋的題型；測不到同一題每次答案不同的 variance（要靠每題重跑）；每題重跑多次時，重抽單位仍是「題」不是單次執行 {討論結論}

## 未解與衝突
- 尚未涵蓋：paired bootstrap 程式實作、分層抽樣（stratified bootstrap）{討論結論}

## 相關
- [[golden-dataset]]：題庫代表性與題數
- [[paired-test]]：同一份資料的檢定版本
- [[ensemble-bias-variance]]：bagging 與 bias / variance 診斷
- [[ai-evaluation]]：在評估流程中的位置

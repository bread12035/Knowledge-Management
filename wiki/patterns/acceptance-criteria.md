---
id: acceptance-criteria
title: Acceptance criteria 與 feature list
type: pattern
summary: 把「做好」拆成一條條能回答 pass / fail 的句子，存成 feature list 檔案，所有 passes 從 false 開始，由 evaluator 依證據逐條更新；對抗 agent 的規格不足與跨 session 失憶
domains: [ai-new-tech]
sources: [raw/ai-new-tech/acceptance-criteria-concepts.md#為什麼需要它（why）, raw/ai-new-tech/acceptance-criteria-concepts.md#它是什麼（what）, raw/ai-new-tech/acceptance-criteria-concepts.md#怎麼運作（how）, raw/ai-new-tech/acceptance-criteria-concepts.md#決定與規則, raw/ai-new-tech/acceptance-criteria-concepts.md#容易搞錯 / 失敗診斷]
evidence: [原文, 第三方, 使用者決定, 討論結論, 我的判斷]
related: [eval-criteria-checkers, coding-factory-flow, agent-system-memory-layers, golden-regression-gate, ai-evaluation, eval-rubric]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# Acceptance criteria 與 feature list

> 把「做好」拆成一條條能回答 pass / fail 的句子，存成 feature list 檔案，所有 passes 從 false 開始，由 evaluator 依證據逐條更新；對抗 agent 的規格不足與跨 session 失憶

## 重點
- Agent 只看得到寫下來的字；心中的「做好」和文字之間的缺口它會自己猜，猜錯就是 underspecification {原文}
- 長任務每個新 session 沒有前一個 session 的記憶；完成的定義只在對話裡，對話結束就消失，所以要存成檔案 {原文}
- 規格不足時讓 agent 能和使用者互動，表現最多進步 74%（Ambig-SWE，只讀摘要）{第三方}
- 存成檔案後所有 `passes` 從 `false` 開始；寫程式的 agent 只能改 `passes`，不能刪除或修改條目 {原文}
- 每條由 `description`（一個行為）、`steps`（怎麼測）、`checker`（`code` / `llm_rubric` / `human`）組成，細節見 [[eval-criteria-checkers]] {討論結論}

## 細節
- 使用者的決定 {使用者決定}：
  - 建立 `set-acceptance-criteria` skill，放在 grillme 之後、system design 之前；grillme 與 system design 不放進這個 skill
  - 標準分功能面與系統面，合計不超過 20 條；完成後逐條詢問 description、steps、checker，由使用者認可
  - 這個 skill 放進 `ryan-coding-skills`，位置在 grillme 之後、`plan-system-design` 之前
- 任務描述分 Goal、Context、Constraints 三塊（AM-Bench，只讀摘要）{第三方}
- Anthropic 的 claude.ai clone 例子有 200 多項標準，起始全部 failing；Opus 4.6 的版本拿掉逐 sprint 評分、只留結尾一次 {原文}{第三方}
- 範例：執行 `python forecast.py --month 2027-01`，讀 `output/forecast.csv`，確認欄位 `pred`、`low80`、`high80` 存在且無空值 {示意}

## 在設計中怎麼用
- 開工前：從 Goal、Context、Constraints 寫標準，一條一個行為；不清楚先反問再動手 {討論結論}
- 標準只寫結果，不寫「怎麼做」；技術與架構是 system design 的工作 {討論結論}
- 標準不必一次寫完：人看到結果才知道自己的標準（criteria drift）；先寫幾條、跑一次、看到結果再補 {討論結論}
- 和 [[agent-system-memory-layers]] 一樣把「完成的定義」放進檔案，新 session 只讀檔案就能接續 {我的判斷}

## 未解與衝突
- 待決：要不要有獨立、乾淨 context 的 evaluator agent；目前由同一個 agent 依證據更新 `passes`；`ryan-coding-skills` 的 1b 位置與 `passes` 更新時機是否採用 {討論結論}

## 相關
- [[eval-criteria-checkers]]：每條標準怎麼寫、怎麼檢查
- [[coding-factory-flow]]：AC 在 8 步中的位置
- [[agent-system-memory-layers]]：完成的定義存在檔案
- [[golden-regression-gate]]：通過由規則算
- [[ai-evaluation]]：AC 回答「做好了嗎」，eval 回答「新版比舊版好嗎」
- [[eval-rubric]]：feature list rubric 與 eval rubric 的差別

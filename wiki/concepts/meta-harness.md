---
id: meta-harness
title: Meta-Harness：用題庫搜尋 harness（Meta-Harness）
type: concept
summary: 凍結模型、只改 harness；Meta-Harness 在一組題目上用 dev set 的 rubric 分數挑候選，每個候選只加一個機制，最後用 held-out test 估計；修復題要升、回歸題要持平才採用
domains: [ai-new-tech]
sources: [raw/ai-new-tech/meta-harness-vs-harness2-comparison.md#為什麼需要它（why）, raw/ai-new-tech/meta-harness-vs-harness2-comparison.md#它是什麼（what）, raw/ai-new-tech/meta-harness-vs-harness2-comparison.md#怎麼運作（how）, raw/ai-new-tech/meta-harness-vs-harness2-comparison.md#與 Harness² 比較, raw/ai-new-tech/regression-tasks-vs-test-set-concepts.md#它是什麼（what）, raw/ai-new-tech/regression-tasks-vs-test-set-concepts.md#怎麼運作（how）, raw/ai-new-tech/regression-tasks-vs-test-set-concepts.md#怎麼判斷「持平」]
evidence: [原文, 討論結論, 我的判斷]
related: [harness2, golden-dataset, primary-guardrail-gate, paired-test, agent-harness-design]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# Meta-Harness：用題庫搜尋 harness（Meta-Harness）

> 凍結模型、只改 harness；Meta-Harness 在一組題目上用 dev set 的 rubric 分數挑候選，每個候選只加一個機制，最後用 held-out test 估計；修復題要升、回歸題要持平才採用

## 重點
- 模型失敗常常不是推理太弱，而是 harness 有洞：DeepSeek-V4-Pro 在 Harvey LAB 的 all-pass 是 0%，原因包括檔名錯、檔案放在暫存資料夾；judge 只讀 `output/` 最上層、檔名完全相同的檔案 {原文}
- 角色：proposer 讀執行紀錄寫出新候選（每個只加一個機制）；外圈在 dev set 重跑（每題 3 次）；judge 照 rubric 逐條打分 {原文}
- 混合分數 = 準則通過率 + 0.5 × all-pass 率 − 0.005 × 每百萬 token；候選要比現任高至少 1 分 {原文}
- 一個改動可能修好一題卻弄壞另一題：修復題（想修的題有沒有變好）要升、回歸題（本來會過的還會過嗎）要持平，再比總分；test set 只在搜尋結束後估計，不拿來做決定 {討論結論}
- 程式與穩健性修正可以跨模型，prompt playbook 跟模型綁定：19 個候選中 14 個只改 code、4 個只改 prompt {原文}

## 細節
- 最大的單一進步是檔案落地（deliverable landing）：dev 72.8% → 79.2%；`deliverable_reassembly_gate` 處理「`write` 是覆蓋不是附加」造成的只剩最後一個片段 {原文}
- 結果：dev 準則通過率 63.1% → 83.3%；test 63.4% → 80.1%；test all-pass 0% → 5.0%；dev 被反覆挑選所以偏樂觀，但 test 刻意包含最難的題，差距不能全歸因於過擬合 {原文}
- 規模：dev 24 題、held-out test 100 題、22 次評估、每次 100 題約 120 到 160 美元；遷移到同家族模型進步 14.4 點、換家族只進步 0.4 點 {原文}
- 原文的文章數字從網頁摘要讀來，引用前要對照原文 {討論結論}
- 「持平」怎麼判：20 題回歸題 b = 2、c = 1 時 McNemar p = 1.0，分不出變差還是雜訊；24 題 dev 在真實多過 10% 題目時只有約 6% 機會看出差異（已驗算）{討論結論}
- 「guardrail」三種同名不同義：Harness² 的 `guardrails.md`（agent 內部規則）、A/B 的護欄指標、回歸題 {討論結論}

**和 [[harness2]] 對照** {討論結論}：
| | Meta-Harness | Harness² |
| --- | --- | --- |
| 範圍 | 一組題目共用一個 harness | 一次一個任務 |
| 回饋 | dev set 的 rubric 分數 | 軌跡比較與文字批評 |
| 需要 | 題目加 rubric（不是每題標準解答） | 改善過程不需要答案 |
| 採用 | 分數比現任高至少 1 分 | 有具體、看得到的修復 |
| 留下 | 最後最好的 harness | 存可泛化教訓的 library |
| 最後驗證 | held-out test | 作者自報，建議再用 paired test |

## 在設計中怎麼用
- 有題庫與 rubric 就用 Meta-Harness 式搜尋；沒有就用 Harness²。兩者都先修程式與穩健性，prompt 最後才調 {我的判斷}
- 每個候選寫 `pending_eval.json`：假設、改了什麼、修復題、回歸題與證據 {原文}
- 題目少時「持平」用非劣性門檻（不得低於），不要只看顯著（[[primary-guardrail-gate]]）{我的判斷}

## 相關
- [[harness2]]：另一種 harness 改善方式
- [[golden-dataset]]：dev 與 held-out 分開
- [[primary-guardrail-gate]]：回歸題是護欄
- [[paired-test]]：回歸題與修復題的檢定
- [[agent-harness-design]]：使用者自己的 harness

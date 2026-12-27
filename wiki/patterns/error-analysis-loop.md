---
id: error-analysis-loop
title: Error analysis 回饋迴圈（Error analysis loop）
type: pattern
summary: 讀真實失敗、分類計數，再把失敗類型寫成測試並回填題庫、回歸集與 judge rubric
domains: [ai-new-tech]
sources: [raw/ai-new-tech/model-evals-product-evals.md#10, raw/ai-new-tech/structure-of-agent-system.md#4, raw/ai-new-tech/paired-test-guide.md#3, raw/ai-new-tech/error-analysis-and-red-team-pattern.md#決定與規則, raw/ai-new-tech/ai-evals-error-analysis-concepts.md#怎麼運作（how）, raw/ai-new-tech/ai-evals-error-analysis-concepts.md#和 `fail-cases-error-analysis` skill 的關係, raw/ai-new-tech/ai-evals-error-analysis-concepts.md#容易搞錯 / 失敗診斷]
evidence: [討論結論, 使用者決定, 我的判斷, 第三方]
related: [ai-evaluation, golden-dataset, grader-alignment, primary-guardrail-gate, promotion-gate, agent-system-memory-layers, red-team-eval, eval-rubric]
status: active
created: 2026-11-18
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# Error analysis 回饋迴圈（Error analysis loop）

> 讀真實失敗、分類計數，再把失敗類型寫成測試並回填題庫、回歸集與 judge rubric

## 重點
- Error analysis 是「讀真實失敗，再決定要測什麼」，是方法論不是統計檢定 {討論結論}
- 流程：約 100 筆 trace → open coding（每筆一句自由筆記，不先設檢查表）→ axial coding 成 failure taxonomy → 計數排序 → 重複到 saturation → 寫成 evals {討論結論}
- 能用 Code 判斷的失敗寫成 Code 測試，主觀的寫成 LLM judge {討論結論}
- 輸出餵給題庫、回歸測試集、judge rubric；護欄沒過時對該子群做一次 {我的判斷}
- 與使用者 agent system 一致：修好的失敗至少一個 eval 進回歸集；同類失敗第二次寫進 docs；證據模糊交人 {使用者決定}

## 細節
- 失敗的測試重跑 3 次，分辨「每次都失敗」與「有時失敗」{使用者決定}
- Saturation：先用約七成案例建立分類，再用剩下的驗證是否出現新類別 {使用者決定}
- 排序依三個面向：多常發生、多傷人、會不會被抓到；open coding 對沒問題的 trace 寫 PASS、先不修任何東西；去重是合併同類並保留次數，不是丟掉 {第三方}{討論結論}
- 課程做法與 `fail-cases-error-analysis` skill 的差別：課程自己收集問題、跑 bot、讀到不再出現新類型就停在優先順序；skill 要先有失敗案例、用約七成建分類，產出測試規格（`code`、`llm_rubric`、`human`）{討論結論}
- 每個 failure mode 接著寫成一份 [[eval-rubric]] {討論結論}
- 上線前沒有真實 trace 時，用 Red Team agent 產生失敗（[[red-team-eval]]）{討論結論}

## 在設計中怎麼用
- 什麼情況用：上線前第一次建評估、護欄沒過、線上指標退步、paired test 的 b 格（A 對 B 錯）有案例。
- 怎麼用：
  1. 抽有代表性的 trace，不是只看最糟的。
  2. 先自由描述，再歸類；類別從資料長出來。
  3. 依頻率 × 嚴重度排序修。
  4. 每個類別至少一個測試案例；修好的進回歸集，永久保留。
- 代價：要人讀；約 100 筆起。

## 相關
- [[ai-evaluation]]：貫穿整個評估流程
- [[golden-dataset]]：回填題庫
- [[grader-alignment]]：回填 rubric
- [[primary-guardrail-gate]]：回歸題是護欄
- [[promotion-gate]]：同類第二次才升級
- [[agent-system-memory-layers]]：失敗記憶層
- [[red-team-eval]]：上線前沒有失敗 trace 時的來源
- [[eval-rubric]]：failure mode 寫成判斷標準

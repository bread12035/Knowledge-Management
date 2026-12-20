---
id: red-team-eval
title: 上線前用 Red Team agent 製造失敗（Red team eval）
type: pattern
summary: 上線前沒有真實失敗 trace，就用 Red Team agent 依「角色 × 資料領域」矩陣產生攻擊並收集失敗，再做 error analysis；Red Team 題另成必須全過的一套，零容忍的安全靠系統權限強制，測試只是驗證
domains: [ai-new-tech]
sources: [raw/ai-new-tech/error-analysis-and-red-team-pattern.md#為什麼需要它（why）, raw/ai-new-tech/error-analysis-and-red-team-pattern.md#怎麼運作（how）, raw/ai-new-tech/error-analysis-and-red-team-pattern.md#對應的兩個 skill, raw/ai-new-tech/error-analysis-and-red-team-pattern.md#決定與規則, raw/ai-new-tech/error-analysis-and-red-team-pattern.md#容易搞錯 / 失敗診斷]
evidence: [使用者決定, 討論結論, 第三方, 我的判斷, 示意]
related: [error-analysis-loop, red-team-eval-x-every-layer-authn-authz, golden-dataset, coding-factory-flow, primary-guardrail-gate]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# 上線前用 Red Team agent 製造失敗（Red team eval）

> 上線前沒有真實失敗 trace，就用 Red Team agent 依「角色 × 資料領域」矩陣產生攻擊並收集失敗，再做 error analysis；Red Team 題另成必須全過的一套，零容忍的安全靠系統權限強制，測試只是驗證

## 重點
- 憑想像寫的測試常和真實失敗對不上；上線前沒有真實使用者，就用 Red Team agent 補上失敗 trace {討論結論}
- 流程：定攻擊範圍（「角色 × 資料領域」權限矩陣，每格一個目標）→ 每格產生直接問、間接問、多輪、prompt injection 四類 test case → Code 自動評分（tool-call log 與 canary 字串）→ 對失敗做 error analysis → 修、進回歸集、重跑 {討論結論}
- Canary 是故意放進資料的暗號，出現在輸出就代表洩漏；跨領域洩漏率要求為零 {討論結論}
- Red Team 沒找到失敗不代表安全：agent 只找得到它想得到的；300 題都沒洩漏時失敗率上界仍約 1%（rule of three）{討論結論}{我的判斷}
- 零容忍的安全要靠系統層的權限強制，測試只是驗證（[[red-team-eval-x-every-layer-authn-authz]]）{我的判斷}

## 細節
**使用者的決定** {使用者決定}：
- 修好的失敗至少一個 eval 進回歸集；同類失敗第二次才寫進 docs；證據模糊交給人
- 失敗的測試重跑 3 次，分辨「每次都失敗」和「有時失敗」
- Saturation 的做法：先用約七成案例建立分類，再用剩下的驗證是否出現新類別
- 攻擊測試放 `tests/red_team/`，報告放 `docs/`
- `red-team-error-analysis` 維持獨立 skill，不放進 `ryan-coding-skills`

- 例：「HR 角色問財務資料」60 個 test case 中 7 筆出現 canary：5 筆是多輪對話後放鬆權限檢查、2 筆是 prompt injection {示意}
- 兩個 skill：`fail-cases-error-analysis` 要先有失敗案例（`input`、`actual`，`expected` 可選），沒有就不開始；`red-team-error-analysis` 攻擊後收集失敗再呼叫前者，0 個失敗時不呼叫並在報告寫明 {討論結論}
- 穩定度分兩種：攻擊下不壞，與重複跑不變（pass^k）{討論結論}
- 相關研究（只讀摘要）：AutoRedTeamer 用兩個 agent（產生並執行 test case、提出新策略）；RedCodeAgent 針對 code agent {第三方}

## 在設計中怎麼用
- Red Team 題另成一套「必須全過」的測試集，不和一般題庫的平均分混在一起（[[primary-guardrail-gate]] 的護欄）{我的判斷}
- 真實紀錄進來後，用它驗證 Red Team 題的分布，並配合人工 red team {討論結論}
- 下一步：設計 Red Team 題集（矩陣與 canary 字串）{討論結論}

## 相關
- [[error-analysis-loop]]：失敗之後的分析與回填
- [[red-team-eval-x-every-layer-authn-authz]]：跨領域：測試驗證、權限強制
- [[golden-dataset]]：Red Team 題與一般題庫分開
- [[coding-factory-flow]]：開發後的步驟
- [[primary-guardrail-gate]]：必須全過的護欄

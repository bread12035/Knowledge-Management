---
id: eval-criteria-checkers
title: 一條標準 = 行為 + 檢查步驟 + 檢查者（Eval criteria and checkers）
type: pattern
summary: 標準要寫到兩位專家看同一份結果得到同一個 pass 或 fail；評分以最終狀態（outcome）為主、過程為輔；能用程式判斷就用 code，判斷意思才用 LLM rubric，主觀感受才交人
domains: [ai-new-tech]
sources: [raw/ai-new-tech/eval-criteria-and-checkers-cheatsheet.md#為什麼需要它（why）, raw/ai-new-tech/eval-criteria-and-checkers-cheatsheet.md#它是什麼（what）, raw/ai-new-tech/eval-criteria-and-checkers-cheatsheet.md#checker 怎麼檢查, raw/ai-new-tech/eval-criteria-and-checkers-cheatsheet.md#容易搞錯 / 失敗診斷]
evidence: [官方文件, 討論結論, 我的判斷, 示意]
related: [acceptance-criteria, grader-alignment, deterministic-over-llm, two-layer-judge-check, ai-evaluation, llm-judge-calibration, eval-rubric]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# 一條標準 = 行為 + 檢查步驟 + 檢查者（Eval criteria and checkers）

> 標準要寫到兩位專家看同一份結果得到同一個 pass 或 fail；評分以最終狀態（outcome）為主、過程為輔；能用程式判斷就用 code，判斷意思才用 LLM rubric，主觀感受才交人

## 重點
- 標準寫不清楚有兩種失敗：任務沒寫清楚讓 agent 無辜失敗，或 judge 的判斷不像使用者；好的 eval 能分開「agent 不行」與「任務壞了」，多次 trial 通過率都是 0% 通常是任務壞了 {討論結論}{官方文件}
- Outcome 是最終環境狀態（資料庫有沒有那筆預約），不是 agent 說了什麼；transcript（回合數、token）只當次要訊號 {官方文件}
- Reference solution 是一份已知能通過所有 grader 的輸出，用來證明任務可解、grader 設對了 {官方文件}
- grader 要看的東西（檔名、欄位、指令、門檻）全部寫進 steps；任務沒寫的東西 grader 不能檢查 {官方文件}
- 評結果不評路徑：檢查固定步驟順序會把有效的不同做法判 fail {官方文件}

## 細節
| grader | 優點 | 缺點 {官方文件} |
| --- | --- | --- |
| code（字串比對、test、靜態分析、狀態檢查） | 快、客觀、可重現 | 對合理的變化很脆弱 |
| model（rubric、自然語言斷言、兩兩比較） | 有彈性、能判斷細節 | 不穩定、要人校準 |
| human（專家審查、抽查） | 黃金標準 | 貴且慢 |

- 計分：加權（總分達門檻）、二元（全部都要過）、混合 {官方文件}
- `llm_rubric`：一個維度一份 rubric、一個 judge；每條斷言是可判斷的句子；給 Unknown 選項減少亂打分；先寫理由再判定；輸出 `{"verdict": "pass|fail|unknown", "reason": "..."}` {官方文件}{我的判斷}{示意}
- 校準：人先標一批 pass / fail 加理由（約 20 筆是示意數字）→ judge 標同一批 → 看一致率與 kappa → 不一致的理由寫回 rubric（[[grader-alignment]]）{討論結論}
- Claude 常只跑 unit test 或 `curl` 就標完成而漏掉端到端錯誤；要求它用瀏覽器自動化（Playwright）像真人一樣測試後結果變好 {官方文件}
- Evaluator 逐條跑 checker，有證據才把 `passes` 改成 `true`；`unknown` 不算通過 {我的判斷}

## 在設計中怎麼用
- 寫標準五步：`description`（一個行為一個結果）→ `steps`（輸入 → 預期輸出）→ 選 `checker` → 用 reference solution 確認可解 → 跑一次看結果 {討論結論}
- `checker` 選法：程式能判斷 → `code`（[[deterministic-over-llm]]）；要判斷意思或品質 → `llm_rubric`；視覺感受、主觀偏好 → `human` {討論結論}
- 失敗診斷：agent 做對卻 fail → grader 檢查了任務沒寫的東西，寫進 steps；上線後壞 → steps 加端到端步驟；judge 一致率高卻漏錯 → 看 kappa {官方文件}{討論結論}

## 未解與衝突
- 待決：`llm_rubric` 校準要標幾筆；下一步學怎麼挑要人工標註的案例 {討論結論}

## 相關
- [[acceptance-criteria]]：標準存成 feature list
- [[grader-alignment]]：LLM judge 的校準
- [[deterministic-over-llm]]：能用程式就用程式
- [[two-layer-judge-check]]：LLM rubric 打分的兩層設計
- [[ai-evaluation]]：在整體評估中的位置
- [[llm-judge-calibration]]：llm_rubric checker 的校準
- [[eval-rubric]]：完整版 rubric

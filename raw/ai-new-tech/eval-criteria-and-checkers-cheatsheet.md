---
source_project: AI new tech & studies
source_file: claude/eval-criteria-and-checkers-cheatsheet.md
title: Eval 與驗收標準的寫法：steps 與 checker
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: eval-criteria-and-checkers-cheatsheet
aliases: [eval 寫法, eval writing, steps 寫法, checker 檢查, grader types, llm_rubric, outcome vs transcript, reference solution, 驗收標準寫法]
date: 2026-12-10
sources: [https://claude.ai/code/session_01BNEgqAvDd3MGzZfYrpJ7Ee]
related: [[acceptance-criteria-concepts]], [[eval-standard-setting-pattern]], [[Model evals & Product evals]]
---

# Eval 與驗收標準的寫法：steps 與 checker

## 一句話版本

一條標準 = 一個行為 + 檢查步驟（steps）+ 檢查者（checker）。寫完後，兩位專家看同一份結果，要得到同一個 pass 或 fail。

## 為什麼需要它（why）

- 標準寫不清楚，會有兩種失敗：任務沒寫清楚，agent 無辜失敗；或 judge 的判斷不像你。
- 好的 eval 能分開「agent 不行」和「任務壞了」。多次 trial 的通過率都是 0%，通常代表任務壞了，不是 agent 不行。`[已查證]` [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Eval | 給 AI 一個輸入，再用評分邏輯檢查輸出，量成功與否。 |
| Task | 一件要完成的事，加上它需要的輸入。 |
| Grader | 評分邏輯。本專案的欄位叫 `checker`。 |
| Outcome | 最終的環境狀態。例如資料庫裡有沒有那筆預約。不是 agent 說了什麼。 |
| Transcript | agent 的過程記錄。只當次要訊號，例如回合數、token 用量。 |
| Reference solution | 一份已知能通過所有 grader 的輸出。證明任務可解、grader 設對了。 |

`[已查證]` 以上名詞與定義：同 Anthropic: Demystifying evals for AI agents。

三種 grader：

| 類型 | 例子 | 優點 | 缺點 |
|---|---|---|---|
| code-based | 字串比對、test、靜態分析、狀態檢查 | 快、客觀、可重現 | 對合理的變化很脆弱 |
| model-based | rubric 評分、自然語言斷言、兩兩比較 | 有彈性，能判斷細節 | 結果不穩定，要人校準 |
| human | 專家審查、抽查 | 黃金標準，用來校準 model-based | 貴、慢 |

`[已查證]` 同上。計分方式有三種：加權（總分達門檻）、二元（全部 grader 都要過）、混合。

## 怎麼運作（how）：寫一條標準

Step 1：寫 `description`。一個行為，一個結果。

Step 2：寫 `steps`。格式是「輸入 → 預期輸出」。grader 要看的東西全部寫進來：檔名、欄位、指令、門檻數字。任務沒寫的東西，grader 不能檢查。`[已查證]` 同上。

Step 3：選 `checker`。見下一節。

Step 4：確認任務可解。要有一份能通過的 reference solution。`[已查證]` 同上。

Step 5：跑一次。失敗時先問：是任務壞了，還是 agent 做錯了？

steps 要像真人一樣測：

- Claude 常只跑 unit test 或 `curl` 就標成完成，漏掉端到端的錯誤。要求它用瀏覽器自動化、像真人一樣測試後，結果變好。`[已查證]` [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- Anthropic 的 evaluator 用 Playwright 點擊執行中的 app，測 UI、API endpoint、資料庫狀態。`[已查證]` [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)

小例子 `[示意]`。格式參考 Anthropic 的 grader 清單寫法，內容是我設計的：

```yaml
task:
  id: "forecast-output_1"
  graders:
    - type: deterministic_tests
      required: [test_forecast_columns.py]
    - type: llm_rubric
      rubric: prompts/source_disclosure.md
    - type: state_check
      expect:
        output_file: {path: output/forecast.csv, exists: true}
```

- 輸入：上面的 task 定義，加上 agent 的產出。
- 輸出：三個 grader 各回 pass 或 fail。用二元計分時，三個都過，這個 task 才算 pass。

## checker 怎麼檢查

**`code`**：用腳本跑 steps，看 exit code 或欄位。能用程式判斷的，用它。Anthropic 說：寫程式的 eval，常用 unit test 查正確性，用 LLM rubric 查程式品質。`[已查證]`

**`llm_rubric`**：要判斷意思或品質時才用。

- 一個維度一份 rubric，一個維度一個 judge。`[已查證]`
- 每條斷言是一個可判斷的句子。`[已查證]`
- 給 judge 一個「Unknown」選項，減少亂打分。`[已查證]`
- 讓 judge 先寫理由，再給判定。`[建議]`

rubric 範例 `[示意]`：

```
維度：資料來源說明
Pass：報告列出每個資料來源的名稱，並寫明起訖日期。
Fail：任何一個來源缺少名稱或起訖日期。
Unknown：報告引用附件，但附件內容沒有提供給你。
輸出：{"verdict": "pass|fail|unknown", "reason": "一句話"}
```

校準四步 `[建議]`。Anthropic 只說「要用人類專家校準」`[已查證]`，四步做法是本 session 的整理：

1. 你先標一批案例：pass 或 fail，加一句理由。20 筆左右（示意數字）。
2. 讓 judge 標同一批。
3. 算一致率。要更嚴謹，用 kappa。
4. 看不一致的案例，把理由寫回 rubric。再用另一批沒看過的案例驗收。

**`human`**：視覺感受、主觀偏好。程式和 LLM 都不適合時才用。

**Evaluator 怎麼用 checker**：

- 逐條跑。有證據才把 `passes` 改成 `true`。`unknown` 不算通過。`[建議]`
- Anthropic 的 harness 對每條標準設硬門檻。任何一條低於門檻，sprint 就失敗，寫程式的一方拿到詳細回饋。`[已查證]` 同 Harness design 那篇，只讀了摘要。
- 例：合約寫「矩形填滿工具能用拖曳填滿區域」。evaluator 測出 FAIL，因為工具只在拖曳終點放 tile。`[已查證]` 同上。

## 容易搞錯 / 失敗診斷

- 症狀：agent 明明做對，卻 fail。原因：grader 檢查的東西，任務沒寫（例如檔案路徑）。修法：寫進 steps。`[已查證]`
- 症狀：有效的做法被判 fail。原因：檢查固定的步驟順序。修法：評結果，不評路徑。`[已查證]`
- 症狀：只跑 unit test 就把 `passes` 改成 `true`，上線後壞掉。原因：沒做端到端檢查。修法：steps 加端到端步驟。`[已查證]`
- 症狀：judge 一致率很高，卻漏掉人看得到的錯。原因：只看原始一致率。修法：看 kappa。數字範例見 [[eval-standard-setting-pattern]]。

## 待決與下一步

- `[待決]` `llm_rubric` 的校準要標幾筆。20 筆只是示意數字。
- 下一步：學習怎麼挑要人工標註的案例，讓題庫和標註代表真實使用者。

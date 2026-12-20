---
raw: raw/ai-new-tech/eval-criteria-and-checkers-cheatsheet.md
raw_sha256: 9ab55dd77776b1da017869c08e8cc2a56d748eaf511b9f84995562210f2db393
source: ai-new-tech
title: Eval 與驗收標準的寫法：steps 與 checker
generated: 2026-12-20
---
# Eval 與驗收標準的寫法：steps 與 checker（note）

## 一句話
一條標準 = 一個行為 + 檢查步驟（steps）+ 檢查者（checker）；寫到兩位專家看同一份結果會得到同一個 pass 或 fail。

## 主張
原文證據標記對應：[已查證]（Anthropic engineering 文章）→ {官方文件}、[建議] → {我的判斷}、[示意] → {示意}、[待決] 記在 §待決；無標記 → {討論結論}。原文沒有標為使用者決定的內容。

### §一句話版本
- 一條標準由一個行為、檢查步驟 steps、檢查者 checker 組成；標準要寫到兩位專家看同一份結果得到同一個 pass 或 fail {討論結論} (§一句話版本)

### §為什麼需要它
- 標準寫不清楚有兩種失敗：任務沒寫清楚讓 agent 無辜失敗，或 judge 的判斷不像使用者 {討論結論} (§why)
- 好的 eval 能分開「agent 不行」與「任務壞了」；多次 trial 通過率都是 0% 通常代表任務壞了 {官方文件} (§why)

### §它是什麼
- Outcome 是最終環境狀態（例如資料庫有沒有那筆預約），不是 agent 說了什麼；評分以 outcome 為主 {官方文件} (§what)
- Transcript 是 agent 的過程記錄，只當次要訊號，例如回合數、token 用量 {官方文件} (§what)
- Reference solution 是一份已知能通過所有 grader 的輸出，用來證明任務可解、grader 設對了 {官方文件} (§what)
- 本專案的 grader 欄位名稱叫 `checker` {討論結論} (§what)
- code-based grader（字串比對、test、靜態分析、狀態檢查）快、客觀、可重現，但對合理的變化很脆弱 {官方文件} (§what)
- model-based grader（rubric、自然語言斷言、兩兩比較）有彈性能判斷細節，但結果不穩定、要人校準 {官方文件} (§what)
- human grader（專家審查、抽查）是黃金標準，用來校準 model-based，但貴且慢 {官方文件} (§what)
- 計分方式有三種：加權（總分達門檻）、二元（全部 grader 都要過）、混合 {官方文件} (§what)

### §怎麼運作：寫一條標準
- 寫標準五步：`description`（一個行為一個結果）→ `steps`（輸入 → 預期輸出）→ 選 `checker` → 用 reference solution 確認可解 → 跑一次並先問是任務壞了還是 agent 做錯 {討論結論} (§how)
- grader 要看的東西（檔名、欄位、指令、門檻數字）全部寫進 steps；任務沒寫的東西 grader 不能檢查 {官方文件} (§how)
- Claude 常只跑 unit test 或 `curl` 就標完成而漏掉端到端錯誤；要求它用瀏覽器自動化像真人一樣測試後結果變好 {官方文件} (§how)
- Anthropic 的 evaluator 用 Playwright 點擊執行中的 app，測 UI、API endpoint、資料庫狀態 {官方文件} (§how)
- 範例 task 同時掛 `deterministic_tests`、`llm_rubric`、`state_check` 三個 grader，二元計分時三個都過才算 pass {示意} (§how)

### §checker 怎麼檢查
- `code`：用腳本跑 steps 看 exit code 或欄位；能用程式判斷的就用它 {討論結論} (§checker)
- 寫程式的 eval 常用 unit test 查正確性、用 LLM rubric 查程式品質 {官方文件} (§checker)
- `llm_rubric` 只在要判斷意思或品質時用 {討論結論} (§checker)
- `llm_rubric` 一個維度一份 rubric、一個維度一個 judge {官方文件} (§checker)
- rubric 每條斷言是一個可判斷的句子 {官方文件} (§checker)
- 給 judge 一個 Unknown 選項可以減少亂打分 {官方文件} (§checker)
- 讓 judge 先寫理由再給判定 {我的判斷} (§checker)
- rubric 範例格式：維度、Pass 條件、Fail 條件、Unknown 條件，輸出 `{"verdict": "pass|fail|unknown", "reason": "一句話"}` {示意} (§checker)
- Anthropic 只說 model-based grader 要用人類專家校準 {官方文件} (§checker)
- 校準四步：人先標一批（約 20 筆，示意數字）pass/fail 加理由 → judge 標同一批 → 算一致率或 kappa → 把不一致案例的理由寫回 rubric，再用沒看過的一批驗收 {我的判斷} (§checker)
- `human`：視覺感受、主觀偏好這類程式和 LLM 都不適合的才用 {討論結論} (§checker)
- Evaluator 逐條跑 checker，有證據才把 `passes` 改成 `true`，`unknown` 不算通過 {我的判斷} (§checker)
- Anthropic 的 harness 對每條標準設硬門檻，任一條低於門檻 sprint 就失敗，寫程式的一方拿到詳細回饋（原文註明只讀了摘要）{官方文件} (§checker)
- 例：合約寫「矩形填滿工具能用拖曳填滿區域」，evaluator 測出 FAIL，因為工具只在拖曳終點放 tile {官方文件} (§checker)

### §容易搞錯 / 失敗診斷
- agent 做對卻 fail：grader 檢查了任務沒寫的東西（例如檔案路徑）；修法是寫進 steps {官方文件} (§失敗診斷)
- 有效做法被判 fail：grader 檢查固定步驟順序；修法是評結果、不評路徑 {官方文件} (§失敗診斷)
- 只跑 unit test 就標 `passes: true`、上線後壞掉：沒做端到端檢查；修法是 steps 加端到端步驟 {官方文件} (§失敗診斷)
- judge 原始一致率很高卻漏掉人看得到的錯：只看原始一致率；修法是看 kappa {討論結論} (§失敗診斷)

### §待決與下一步
- 待決：`llm_rubric` 校準要標幾筆尚未決定，20 筆只是示意數字 {討論結論} (§待決)
- 下一步是學怎麼挑要人工標註的案例，讓題庫與標註代表真實使用者 {討論結論} (§待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki：grader-alignment（校準、kappa、Unknown）、golden-dataset（標註代表 User、下一步）、error-analysis-loop（失敗回填 rubric）、deterministic-over-llm（能用 code 判斷就不用 LLM）、ai-evaluation（topic）、two-layer-judge-check、golden-regression-gate、completion-marker（有明確證據才算完成）
- 本 source 原文提到但 wiki 尚無：acceptance-criteria-concepts、eval-standard-setting-pattern、Model evals & Product evals
- system-design：驗收條件（acceptance criteria / feature list）、端到端測試 vs unit test、測 outcome 不測實作細節（state-based vs interaction-based testing）、測試的 oracle 與 fixture 可解性、CI 硬門檻

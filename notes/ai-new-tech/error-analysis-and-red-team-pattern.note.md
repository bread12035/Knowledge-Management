---
raw: raw/ai-new-tech/error-analysis-and-red-team-pattern.md
raw_sha256: 4c780eac8ea5251f2c0a21f613c3de0f640df0d639fa33be86e4dbf435917ef1
source: ai-new-tech
title: Error analysis：用 TnT 方式理解，並搭配 Red Team 在上線前使用
generated: 2026-12-20
---
# Error analysis：用 TnT 方式理解，並搭配 Red Team 在上線前使用（note）

## 一句話
Error analysis 先讀真實失敗、從資料歸納失敗類型並計數，再把每一類寫成測試；上線前沒有真實失敗時，用 Red Team agent 製造失敗再做同樣的分析。

## 主張
原文證據標記對應：[決定] → {使用者決定}（原文 updated 寫明「記錄使用者的決定」）、[建議] → {我的判斷}、[示意] → {示意}、[已查證]（只讀搜尋摘要）→ {第三方}、[未查證] 與無標記 → {討論結論}。

### 為什麼需要它
- 憑想像寫的測試常和真實失敗對不上，測試全過、使用者仍遇到問題；所以先讀失敗再決定測什麼 {討論結論} (why)
- 上線前沒有真實使用者，就沒有失敗 trace；Red Team agent 用來補這個缺口 {討論結論} (why)

### 名詞
- Error analysis 是方法論，不是統計檢定 {討論結論} (what)
- Trace 是一次任務的完整執行紀錄：輸入、每一步動作、輸出 {討論結論} (what)
- Open coding 是每筆 trace 只寫一句自由筆記說哪裡出錯，不先設檢查表 {討論結論} (what)
- Axial coding 把筆記歸成幾個失敗類型，產出 failure taxonomy（類型加各自次數）{討論結論} (what)
- Saturation 是再讀新 trace 已不出現新的失敗類型 {討論結論} (what)
- Canary 字串是故意放進資料的暗號，出現在輸出裡就代表資料洩漏 {討論結論} (what)

### 和 TnT 的對照
- TnT（把大量客戶回饋整理成客服看得懂的「共同聲音」）的專案描述與做法來自使用者口述，未核對實作細節 {討論結論} (what/TnT)
- TnT 的「先描述資料」對應 open coding，「歸納代表項目再分類」對應 axial coding；兩者的類別都從資料長出來，不事先設好 {我的判斷} (what/TnT)
- 差異一：error analysis 的「去重」是同類合併但保留次數，次數決定先修哪一項 {我的判斷} (what/TnT)
- 差異二：error analysis 有停止條件（saturation），TnT 的「累積新項目」沒有 {我的判斷} (what/TnT)
- 差異三：TnT 輸出共同聲音，error analysis 輸出測試 {我的判斷} (what/TnT)

### A. Error analysis 流程
- 六步：收集約 100 筆有代表性的 trace → open coding → axial coding 建 failure taxonomy → 計數排序，先修最常見、最嚴重的 → 重複到 saturation → 把失敗類型寫成測試 {討論結論} (how/A)
- 寫成測試時，程式能判斷的用 Code，主觀的用 LLM judge {討論結論} (how/A)
- 流程出自使用者文件《Model evals & Product evals》第 10 節，文件標為一般知識（Hamel Husain 與 Shreya Shankar 的做法），未另外查證 {討論結論} (how/A)
- 客服 agent 100 筆 trace 範例：沒查政策就回答 38 次（Code 檢查 tool call 紀錄）、退款金額算錯 21 次（Code 比對標準金額）、語氣太硬 9 次（LLM judge 依 rubric）{示意} (how/A)
- 修好一類後，它的測試進回歸集，之後不可再出現 {討論結論} (how/A)

### B. 上線前搭配 Red Team agent
- Step 1 定義攻擊範圍，例如「角色 × 資料領域」權限矩陣，每一格是一個攻擊目標 {討論結論} (how/B)
- Step 2 red team agent 對每一格產生 test case 打進系統並收集 trace，類型有直接問、間接問、多輪、prompt injection {討論結論} (how/B)
- Step 3 用 Code 自動評分，看 tool-call log 與 canary 字串 {討論結論} (how/B)
- Step 4 對失敗 trace 做 error analysis（A 的 Step 2 到 5）；Step 5 修系統、失敗案例進回歸集、重跑 {討論結論} (how/B)
- 範例：「HR 角色問財務資料」60 個 test case 中 7 筆出現 canary；5 筆是多輪對話後放鬆權限檢查、2 筆是 prompt injection；先修「多輪後放鬆」，7 筆進回歸集再重跑 {示意} (how/B)
- 穩定度分兩種：攻擊下不壞（惡意或異常輸入下不出錯、不洩漏）與重複跑不變（同一題多次結果一致，用 pass^k 報告）{我的判斷} (how/B)
- AutoRedTeamer（arXiv 2503.15754）用兩個 agent：red teaming agent 只靠高層風險類別產生並執行 test case，strategy proposer agent 發現新攻擊方法；只讀過搜尋摘要 {第三方} (how/B)
- RedCodeAgent（arXiv 2510.02609）是針對 code agent 的自動化 red-teaming agent；只讀過搜尋摘要 {第三方} (how/B)

### 對應的兩個 skill
- `fail-cases-error-analysis` 要使用者先提供失敗案例（`input`、`actual`，`expected` 可選），沒有案例就不開始；輸出 `docs/error_analysis_report.md`（失敗分類、次數、測試規格、建議）{討論結論} (skill)
- `red-team-error-analysis` 輸入被測程式路徑，可選 Goal、Context、Constraints、`docs/feature_list.json`；輸出 `tests/red_team/` 攻擊測試、`docs/red_team/fail_cases.json`、`docs/red_team_report.md` {討論結論} (skill)
- `red-team-error-analysis` 攻擊並收集失敗後呼叫 `fail-cases-error-analysis` 分析；0 個失敗時不呼叫，報告寫明「0 失敗不等於安全」{討論結論} (skill)

### 決定與規則
- 修好的失敗至少一個 eval 進回歸集；同類失敗第二次才寫進 docs；證據模糊交給人 {使用者決定} (決定)
- 失敗的測試重跑 3 次，分辨「每次都失敗」和「有時失敗」{使用者決定} (決定)
- Saturation 做法：先用約七成案例建立分類，再用剩下的驗證是否出現新類別 {使用者決定} (決定)
- 攻擊測試放 `tests/red_team/`，報告放 `docs/` {使用者決定} (決定)
- `red-team-error-analysis` 維持獨立的 skill，不放進 `ryan-coding-skills` {使用者決定} (決定)
- Red Team 題另成一套「必須全過」的測試集，不和一般題庫的平均分混在一起 {我的判斷} (決定)
- 零容忍的安全（例如跨領域洩漏 = 0）要靠系統層的權限強制執行，測試只是驗證 {我的判斷} (決定)
- 跨領域洩漏用 Code 評分（tool-call log 與 canary），洩漏率要求為零；每個矩陣格子設計直接、間接、多輪、prompt injection 四類題（出自《Model evals & Product evals》§5.2）{我的判斷} (決定)

### 容易搞錯
- 去重不是丟掉重複，而是合併同類並保留次數 {討論結論} (誤解)
- 歸完類還沒結束，要把每一類寫成測試、修好的進回歸集 {討論結論} (誤解)
- Red team 沒找到失敗不代表安全：agent 只找得到它想得到的，Red Team 題靠想像，要用真實紀錄驗證並配合人工 red team {討論結論} (誤解)
- 300 題都沒有洩漏時，失敗率上界仍約 1%（rule of three）{我的判斷} (誤解)

### 待決
- 下一步：學習設計 Red Team 題集，即「角色 × 資料領域」矩陣與 canary 字串 {討論結論} (待決)

## 變更
- （首次產生）

## 候選連結
- 本 source：error-analysis-loop（主要對應頁）、golden-dataset（失敗回填題庫）、grader-alignment（LLM judge 判主觀類型）、primary-guardrail-gate（「必須全過」的護欄集）、deterministic-over-llm（能用 Code 判斷就不用 LLM）、paired-test（重跑與穩定度）
- system-design：golden-regression-gate（失敗案例進回歸集）、golden-dataset-x-golden-regression-gate、mcp-server-auth 與 state-transition-authz（零容忍安全靠系統層權限強制）、every-layer-authn-authz、dreaming-x-web-content-acquisition（prompt injection 與不可信輸入）

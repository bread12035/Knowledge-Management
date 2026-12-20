---
raw: raw/ai-new-tech/acceptance-criteria-concepts.md
raw_sha256: 057659173c3da4fafec6d4efd0f5491c5d45389f3744f777042f962ebaad120e
source: ai-new-tech
title: Acceptance criteria（驗收標準）
generated: 2026-12-20
---
# Acceptance criteria（驗收標準）（note）

## 一句話
Acceptance criteria 把「做好」拆成一條一條能回答 pass / fail 的句子，存成 feature list 檔案，所有 `passes` 從 `false` 開始，由 evaluator 依證據逐條更新；以此對抗 agent 的規格不足與跨 session 失憶。

## 主張
原文證據標記對應：`[已查證]` 且讀了全文 → {原文}；`[已查證]` 但原文註明只讀摘要或搜尋摘要 → {第三方}；`[決定]` → {使用者決定}（使用者自己 skill 的設計決定，沿用本 repo 其他 note 的對應）；`[建議]` → {我的判斷}；`[待決]` → {討論結論}，並在主張中寫明待決；`[示意]` → {示意}；無標記 → {討論結論}。原文章節沒有編號，以章節名稱標示。

### 為什麼需要它（why）
- Agent 只看得到寫下來的字；使用者心中「做好」與文字之間的缺口，agent 會自己猜，猜錯就是 underspecification（規格不足）{討論結論} (why)
- 長任務 agent 每個新 session 沒有前一個 session 的記憶；完成的定義只存在對話裡，對話結束就消失 {原文} (why)
- 規格不足時讓 agent 能與使用者互動，表現最多進步 74%（Ambig-SWE，arXiv 2502.13069，只讀摘要）{第三方} (why)

### 它是什麼（what）
- Acceptance criteria 是一條可回答 pass 或 fail 的句子；feature list 是這些句子存成檔案的清單，Anthropic 用 JSON {討論結論} (what)
- 任務描述分 Goal、Context、Constraints 三塊（AM-Bench 的分法，arXiv 2610.18090，只讀搜尋摘要）{第三方} (what)
- `checker` 是每一條標準的檢查方法，三種值：`code`（腳本）、`llm_rubric`（LLM judge）、`human`（人）{討論結論} (what)
- Evaluator 是跑所有 checker 並更新 `passes` 的角色；`passes` 是完成旗標，起始為 `false` {討論結論} (what)
- Sprint contract：開工前，寫程式的一方與 evaluator 談定「done」是什麼 {討論結論} (what)
- Anthropic 的 feature list 每項有四個欄位：`category`、`description`（一行行為）、`steps`（測試步驟）、`passes`；`checker` 欄位是本 note 範例另外加的 {原文} (what)

### 怎麼運作（how）
- Step 1 從 Goal、Context、Constraints 寫出標準，一條只寫一個行為 {討論結論} (how)
- Step 2 不清楚的地方 agent 先反問使用者，再動手 {討論結論} (how)
- Step 3 存成檔案，所有 `passes` 從 `false` 開始；寫程式的 agent 只能改 `passes`，不能刪除或修改條目 {原文} (how)
- Anthropic 的 claude.ai clone 例子有 200 多項標準，起始全部 failing {原文} (how)
- Step 4 Evaluator 逐條跑 checker，有證據才把 `passes` 改成 `true` {討論結論} (how)
- 範例條目 F01：執行 `python forecast.py --month 2027-01`，讀 `output/forecast.csv`，確認欄位 `pred`、`low80`、`high80` 存在且無空值，`checker: code`；通過後 `passes` 改 `true` {示意} (how)
- 寫標準的規則、steps 寫法、checker 選法移到 eval-criteria-and-checkers-cheatsheet；eval 標準設定的三處（題庫、grader、決策閘門）見 eval-standard-setting-pattern {討論結論} (how)

### 決定與規則
- 建立 `set-acceptance-criteria` skill，位置在 grillme 之後、system design 之前；grillme 與 system design 不放進這個 skill {使用者決定} (決定與規則)
- 標準分功能面與系統面兩部分，合計不超過 20 條；完成後逐條詢問 description、steps、checker，由使用者認可 {使用者決定} (決定與規則)
- 這個 skill 放進 `ryan-coding-skills`，位置在 grillme 之後、`plan-system-design` 之前 {使用者決定} (決定與規則)
- 在 `ryan-coding-skills` 裡做成階段 1 的第二步（1b）；`passes` 在測試與驗證階段依證據更新 {我的判斷} (決定與規則)

### 容易搞錯 / 失敗診斷
- `checker` 不等於 evaluator agent：`code` checker 只是腳本；evaluator 是跑所有 checker 的角色 {討論結論} (容易搞錯)
- Anthropic 的 harness 設計裡 evaluator 每個 sprint 評一次 {原文} (容易搞錯)
- Opus 4.6 的版本拿掉 sprint 與逐 sprint 評分，只留結尾一次評分（只讀摘要）{第三方} (容易搞錯)
- 標準不必一次寫完：人看到結果才知道自己的標準（criteria drift，標準漂移）；做法是先寫幾條、跑一次、看到失敗就加一條 {討論結論} (容易搞錯)
- 標準只寫結果，不寫「怎麼做」；技術與架構是 system design 的工作 {討論結論} (容易搞錯)

### 待決與下一步
- 待決：要不要有獨立、乾淨 context 的 evaluator agent；目前 `ryan-coding-skills` 由同一個 agent 依證據更新 `passes` {討論結論} (待決)
- 待決：對 `ryan-coding-skills` 的修改（1b 位置、`passes` 更新時機）是否採用 {討論結論} (待決)
- 下一步：學習挑選要人工標註的案例，讓題庫與標註代表真實使用者 {討論結論} (待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki：ai-evaluation（評估主題總覽）、golden-dataset（標準與題庫都要代表 User）、grader-alignment（`llm_rubric` checker 的對齊）、error-analysis-loop（看到失敗就加一條標準）、deterministic-over-llm（能用 `code` checker 就不用 LLM judge）、agent-orchestration-patterns（乾淨 context 的 evaluator，Pattern 1）、agent-harness-design（跨 session 用檔案保存完成定義）、single-writer（寫程式的 agent 只能改 `passes`、evaluator 依證據改）、golden-regression-gate（可執行的驗收條件擋退步）、progressive-disclosure（細節移到 cheatsheet 再用連結指過去）
- 本 source（尚無 wiki 頁）：eval-criteria-and-checkers-cheatsheet、eval-standard-setting-pattern、Model evals & Product evals、Structure of agent system
- system-design：Definition of Done、BDD / Given-When-Then 驗收測試、需求規格與 system design 分離（what vs how）、CI 中的 acceptance test 閘門、completion-marker（明確完成旗標而非推測）

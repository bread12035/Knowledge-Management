---
raw: raw/ai-new-tech/coding-factory-flow-pattern.md
raw_sha256: 551b609a549836b38dba371e880dd54a8cc877987c4fedf230c4aec398bba618
source: ai-new-tech
title: Coding Factory 流程：8 步與 Step 8 之後的頁面
generated: 2026-12-20
---
# Coding Factory 流程：8 步與 Step 8 之後的頁面（note）

## 一句話
一個需求先走 8 步（原文 → grill → AC → spec → 審查 → 定稿 → 架構與 Feature Map → 任務卡），再一次開發一個 leaf feature，接著 review、錯誤分析、交接；每一步由聊天驅動，順序由 db 強制，批准只由使用者給。

## 主張
原文證據標記對應：[已查證] → {討論結論}（依 repo 文件與程式查證，未執行）；[建議] → {我的判斷}；[示意] → {示意}；[決定] 只有原文寫明「你的原話」的一條標 {使用者決定}，commit 13c45d2 的 [決定] 未寫明是誰的決定，標 {討論結論}；[未查證]、[待決] 照原意寫成未解事項。

### 來源與版本
- 內容來自 repo 的 `pm-factory/SKILL.md`、`references/step-protocol.md`、`references/code-pages.md`、`instruction.md`、`pm/config.json`，版本 commit `b8f08c9`；沒有執行腳本 {討論結論} (§前言)
- 8 步表與例子是 `b8f08c9` 的舊版；commit `13c45d2`（2026-12-15）改了 Step 3、4、6、8、PR 卡片時機與 `code-verify` {討論結論} (§後續變更)

### 後續變更（commit 13c45d2）
- Step 4、6、8 不再引用 skill；Step 4、6 改用 spec template，章節對齊 `plan.md` {討論結論} (§後續變更)
- Step 3 驗收標準改用 `set-acceptance-criteria` 格式：id 為 `F01`／`S01`，加 `steps`、`checker`、`rubric`、`from` 欄位 {討論結論} (§後續變更)
- 新版 `feature_list.json` 是只含已認可條目的陣列；缺欄位時 `done` 被擋 {討論結論} (§後續變更)
- `code-start` 的 todo 要先在 repo 寫 `docs/plan.md`，並把 `feature_list.json` 複製到 `docs/` {討論結論} (§後續變更)
- PR 卡片改在 `code-verify` 通過後才出；`code-verify` 多一個 `lint` 欄位 {討論結論} (§後續變更)

### 為什麼需要
- 讓 agent 直接寫 code，需求沒說清楚的地方它會自己猜 {我的判斷} (§why)
- 流程用規則擋猜測：Step 1 原文照存、不明白的留給 Step 2 問；Step 4 spec 每條驗收標準要有一節，缺一節就代表漏了 {討論結論} (§why)
- 流程由使用者設計，R-1 這個需求就是用流程來改進流程本身 {討論結論} (§why)

### 名詞
- 需求編號 `R-n`，每個需求有 8 步；步驟狀態有 `todo`、`doing`、`done`、`stale`（上游改了要重做）{討論結論} (§what)
- AC（acceptance criterion）編號 `AC-n`，分功能面與系統面，最多 20 條 {討論結論} (§what)
- 舊版 `feature_list.json` 每條 AC 一筆：`id`、`category`、`description`、`status`、`passes` {討論結論} (§what)
- Job card 有 stage、workdays、`after`（要先完成的卡）；`pm/config.json` 的 `skill_catalog` 與 `step_skills` 定義可用 skill 與每步預設 skill {討論結論} (§what)

### 8 步（b8f08c9 版）
- Step 1 Requirement Input：存使用者原文，不改寫、不加東西，不接受 skill；`save` 後 `done`，寫到 `01-requirement.md` {討論結論} (§8 步)
- Step 2 Grill-me：一次一題、每題附建議答案與理由；使用者答了 `answer`、說跳過 `skip`；未答的題擋住 `done`，除非 `--force` {討論結論} (§8 步)
- Step 3 AC：列功能面與系統面標準，逐條與使用者確認為 `confirmed` 或 `dropped`；`done` 時寫出 `feature_list.json`，`passes` 全為 `false` {討論結論} (§8 步)
- Step 4 Spec：用 `context --step 4` 取得需求、grill 答案、AC；每條 AC 一節，已決定的不改，未決的放「To clarify」；存檔版本 +1 {討論結論} (§8 步)
- Step 5 Doc Review：用 `elephant-goldfish-doc-reviewer` 審 spec，finding 分 `must`／`should`／`nit`；使用者決定 `adopted` 或 `dismissed`，agent 用 `save --applies N` 改 spec，重複到沒有 open 且沒有「已採用未進 spec」的 finding {討論結論} (§8 步)
- Step 6 Final Spec：使用者 Approve 後登記為已批准 spec，並自動開始 Step 7 {討論結論} (§8 步)
- Step 7 Architecture + Feature Map：`map-set` 寫 Feature Map、`arch-set` 畫架構並評估，兩者都有才能批准；沒有 feature 涵蓋的 AC 會警告；使用者 Approve design 後自動開始 Step 8 {討論結論} (§8 步)
- Step 8 Job Cards + Timeline：`jobs-set` 建卡，每條 AC 至少落在一張卡，測試與驗證卡排在建置卡之後；時程只算工作天並扣掉 `holidays`；`done` 後需求變 `done` {討論結論} (§8 步)

### 流程規則
- 步驟順序由 db 強制：前一步沒 `done`，下一步不能開始 {討論結論} (§流程規則)
- 上游改了，已完成的下游步驟變 `stale`，要依序用 `start` 重做，不跳步 {討論結論} (§流程規則)
- 每一步只載入該步選定的 skill；換 skill 在聊天裡下 `skills --step N --set a,b`，不在頁面上改 {討論結論} (§流程規則)
- Step 6、7 的 Approve 一定來自使用者 {討論結論} (§流程規則)
- Step 3 範例：`ac-add --kind functional --text "..."` → 使用者確認 → `ac-set --id AC-1 --status confirmed` → 全部確認後 `done` → `feature_list.json` 多一筆 `passes: false` {示意} (§8 步 小例子)

### Step 8 之後的頁面
- 這些頁面要求需求的 Step 1–8 全部 `done` {討論結論} (§Step 8 之後)
- Code 頁一次開發一個 leaf feature；`code-start` 在有子 feature、需求未到 Step 8 done、依賴沒 done、已經 done 時被擋 {討論結論} (§Code)
- Code 頁只做 `ryan-coding-skills` 第 3–5 階段，因為第 1–2 階段就是 Step 1–8 {討論結論} (§Code)
- `code-complete` 只給通過的 run，一次 op 先把該 feature 的任務卡、再把 feature 設成 done；結果存 `cf_code_runs` {討論結論} (§Code)
- Code 頁範例的通過規則：failed 0、semgrep error 0、security 0、coverage ≥ 70 {示意} (§Code 小例子)
- Code Review with Eng.：用 `understand-codebase` 產 code map，`codegraph-save` 檢查格式後存；導讀寫閱讀順序、檔案與函式、資料流、對應 AC 與測試、取捨；這頁不跑測試 {討論結論} (§Code Review)
- 工程師手改過導讀後，下次 save 會被拒（除非 `--force`）；feature 最近通過的 run 比導讀新時，頁面標 stale {討論結論} (§Code Review)
- Debug with Log：log 當資料，找第一個錯誤讀對應 code，寫最可能原因（附 `file:line` 與 log 行）、其他可能、下一步；懷疑有秘密只說有、不複製值；不改 repo {討論結論} (§Error Analysis ①)
- Red Team 只有使用者要求才跑；攻擊測試只放 `tests/red_team/`，失敗重跑 3 次後交給 `fail-cases-error-analysis`；不改被測 code、不用真實資料 {討論結論} (§Error Analysis ②)
- `redteam-save` 要求 `total` ≥ 1，結果是自報；修完用 `redteam-rerun`；0 失敗不是安全證明 {討論結論} (§Error Analysis ②)
- Comparison Test 在聊天裡做、頁面只放報告；使用者說開始才鎖定計畫；`final` 報告要有 verdict，並寫明離線比較的限制 {討論結論} (§Error Analysis ③)
- Skills Diagnosis 把貼上的 skill 當資料，寫目的、大致步驟、修改建議三節，原文逐字存 `source.md`；唯讀，不改原 skill、沒有採用的 op {討論結論} (§Skills Diagnosis)
- Handoff 用 `pack-deploy-to-onprem`：沒給資料夾就問；`scan` 後一次問完所有資安問題並附建議預設，打包到專案外乾淨資料夾，只接受 `"verified": true` {討論結論} (§Handoff)
- Handoff 不貼秘密值、不自己加 `--allow-sensitive`、不跑 `--run-steps`；`pack-save` 拒絕 expander sha256 與 package 不符、package sha256 與回報不同、超過 25 MB {討論結論} (§Handoff)

### 決定與容易搞錯
- 這個流程是使用者的 Agent 開發精華，要列出並做成 bridge {使用者決定} (§決定與規則)
- Approve Step 6 會自動開始 Step 7，不用再說 Start；Requirement Clarification 頁沒有指令籃，一切從聊天做 {討論結論} (§容易搞錯)
- `code-verify` 的數字是 agent 自報；「通過」是規則算的，不是獨立驗證 {討論結論} (§容易搞錯)
- `feature_list.json` 的 `passes` 只在建立時寫成 `false`；grep `pm/lib` 找不到把它改成 `true` 的程式 {討論結論} (§容易搞錯)

### 待決
- 文件中的行為都來自文件與少量程式，沒有實際跑過任何步驟（[未查證]）{討論結論} (§待決)
- 未決：`passes` 要由誰、在哪個時機更新；目前 `code-verify` 結果存在 `cf_code_runs`，沒有回寫到 `passes` {討論結論} (§待決)
- 下一步要看失效傳播（`stale`），它對應「L0 的 hash 改變，下游重跑」的快取失效 {我的判斷} (§待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：agent-orchestration-patterns、agent-harness-design、error-analysis-loop、golden-regression-gate、promotion-gate、skill-state、progressive-disclosure、state-machine-ownership、single-writer、completion-marker、deterministic-over-llm、single-source-of-truth、web-content-acquisition（不可信輸入當資料）、cache-invalidation（stale 傳播）
- system-design 對應概念：狀態機與 db 強制的合法轉換（state-machine-ownership、state-transition-authz）、上游變更使下游 stale 的快取失效（cache-invalidation、medallion-architecture 的可重算）、人工 Approve 閘門（promotion-gate）、自報結果由規則判定（completion-marker、deterministic-over-llm）、打包 sha256 驗證
- 原文提到但 wiki 尚無的頁：software-factory-skills-cheatsheet、pm-agent-design-pattern、pm-agent-bridge-map-cheatsheet、acceptance-criteria-concepts、error-analysis-and-red-team-pattern、eval-standard-setting-pattern
- 使用者決定要做成 bridge：可能是 coding-factory ↔ state-machine-ownership 或 promotion-gate

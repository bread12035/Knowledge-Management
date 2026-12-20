---
raw: raw/ai-new-tech/pm-agent-bridge-map-cheatsheet.md
raw_sha256: 4c9d2eea99ed5c9851c5b99b438421b0c2f7cf0878095790a7748bb714a3be53
source: ai-new-tech
title: PM Agent bridge 表：用同一個實例連接各概念
generated: 2026-12-20
---
# PM Agent bridge 表：用同一個實例連接各概念（note）

## 一句話
把使用者自己設計、能跑的 PM 系統當共同實例：學新概念時先查 PM 的哪個編號（P1–P15、S1–S10、G1–G10）做了類似的事，「相同」是已會的，「不同」才是要學的；表是類比，不是等價。

## 主張
原文證據標記對應：[決定] → {使用者決定}、[建議] → {我的判斷}、[待決] → {OPTIONAL}、[未查證] → {我的判斷}；沒有標記的段落用 {討論結論}。原文寫明整張 Bridge 表都是 [建議]。

### 前言與版本
- 編號 P1–P15、S1–S10 的定義在 `pm-agent-design-pattern`；Step 與頁面的定義在 `coding-factory-flow-pattern` {討論結論} (前言)
- 這版依 PM repo 的 commit b8f08c9（2026-12-10）改寫：編號改為 P1–P15、S1–S10，移除 Dreaming 與 SDD 的列，新增 stale、不可信輸入、自報結果、Error Analysis 等列 {討論結論} (frontmatter updated)

### why
- 使用者決定把 PM 系統的流程與方法當作各概念（memory、orchestration、acceptance criteria、eval、error analysis）的 bridge {使用者決定} (why、決定與規則)
- 理由：project 裡的 note 各用自己的例子；PM 系統是使用者自己設計、能跑的實例，新概念可以先掛在已知的東西上 {討論結論} (why)

### Bridge 表：並行寫入與狀態
- 並行寫入：PM 的 P1 + P2 和 `content_sha256` 一樣，寫入時帶上看到的舊版本擋覆蓋，`expect` 對應 `content_sha256` {我的判斷} (Bridge 表)
- 並行寫入的差異：Anthropic 在 409 後重讀重試；PM 預設 `skip` 並回報、由使用者決定要不要重貼；PM 是單機 SQLite 單一寫入者，沒處理多 agent 並行寫入 {我的判斷} (Bridge 表)
- SKILL.state 的 state patch 對應 P2 的 `pm-changes/1`：都是 agent 只輸出增量，runtime 驗證、合併，失敗不寫入 {我的判斷} (Bridge 表)
- 差異：state patch 更新 agent 自己的工作狀態、用 `null` 刪 key；`pm-changes` 更新專案資料庫、用明確的 op，刪除要 `confirm` {我的判斷} (Bridge 表)

### Bridge 表：入口與失效
- 入口地圖與漸進揭露對應 P6（`PM_AGENT.md` 95 行、`instruction.md` 83 行、`skill_catalog`、`step_skills`）：都只放目錄與規則，skill 先看名稱與描述、要用才載入全文 {我的判斷} (Bridge 表)
- 差異：`CLAUDE.md` 是一份，PM 拆成「規則與路由」與「做法」兩份；PM 的 skill 由目前所在步驟決定，`agent_todo.load_skills` 直接告訴 agent，不是 agent 自己挑 {我的判斷} (Bridge 表)
- 快取失效對應 P10 的 `stale`：上游變了，下游就不能再信 {我的判斷} (Bridge 表)
- 差異：Structure 比對 hash 判斷（L0 hash 改變則下游重跑）；PM 在寫入時由 op 直接把下游步驟標成 `stale`、不比 hash，重做要依序 `start`，不自動重算 {我的判斷} (Bridge 表)

### Bridge 表：記憶
- Memory 五層在 PM 的對應：任務記憶 ≈ `cf_steps`、`cf_qa`、`cf_reviews`、`cf_code_runs` 與 `specs/factory/R-n/`；任務結果 ≈ `07-acceptance-mapping.md`、導讀、Red Team 報告 {我的判斷} (Bridge 表)
- 長期知識 ≈ 已批准的 Final Spec、`PM_AGENT.md`、`instruction.md`；失敗記憶 ≈ `instruction.md` 第 8 節「Things that went wrong before」與 Debug 分析；證據 ≈ `events`、`applied_batches`、`specs/debug/DL-n/log.txt` {我的判斷} (Bridge 表)
- PM 的失敗記憶多是「避免清單」，只有部分有測試擋住（例：英文檢查 `test_t45`），沒有「修好的失敗至少一個 eval 進回歸集」的升級規則 {我的判斷} (Bridge 表)
- Red Team 的攻擊測試寫進被測 repo 的 `tests/red_team/`，屬於被測專案，不是 PM 自己的回歸集 {我的判斷} (Bridge 表)
- PM 最新版已移除 `pm-dream`；agent memory 與 Dreaming 改由 PM 之外的 note-taking 與 Knowledge-Management 的 Dream 承接，PM 只留下「檔案為準」（P3）與 `events` {我的判斷} (Bridge 表)

### Bridge 表：引用、輸入、反問
- Preprocess 的反問清單對應 Step 2 的 `ask --recommend` 與 Step 3 逐條確認 AC：反問時每題附建議答案；差異是 PM 由使用者在場、一次一題，Preprocess 離線產生清單 {我的判斷} (Bridge 表)
- Pass by reference 對應 P3（db 只存路徑與 hash；Debug log 與 Code map 存成檔案）：都是拿引用不拿全文 {我的判斷} (Bridge 表)
- 差異：Structure 用引用是為了省 prompt；P3 是為了單一真實來源與可重建；Handoff 反而是 pass by value，整個 codebase 放進一份 md，因為要帶進公司網路 {我的判斷} (Bridge 表)
- 不可信輸入對應 P12：外面來的文字當資料；Anthropic 靠把它隔離在 analyzer，PM 靠規則：不執行、不複製秘密、不改 repo {我的判斷} (Bridge 表)

### Bridge 表：Orchestration pattern
- Pattern 1 建構者／分析者分離對應 Step 5 的 `elephant-goldfish-doc-reviewer`（全新 context、唯讀），審查者沒看過作者的思考過程；但只用在 spec 階段，code 階段是同一個 agent 自報（P13）{我的判斷} (Bridge 表)
- Pattern 2 獨立工作線對應 Feature Map 的 `needs`、任務卡的 `after` 與 `same_spec` 風險；`same_spec` 偵測兩條線改同一份規格的整合衝突 {我的判斷} (Bridge 表)
- 差異：PM 只排序與偵測，Code 頁一次只開發一個 feature，不並行 {我的判斷} (Bridge 表)
- Pattern 6 逐字傳達對應 Step 1 原文照存、不改寫、不加東西；差異是 Pattern 6 傳給 subagent，Step 1 是存檔、之後每一步都從這份原文出發 {我的判斷} (Bridge 表)

### Bridge 表：AC、eval、error analysis
- Acceptance criteria 對應 Step 3 的 `set-acceptance-criteria`、`feature_list.json`、`07-acceptance-mapping.md`（AC → 實作 → 測試）：位置在 grill-me 之後、system design 之前，最多 20 條、逐條確認、有 `passes` 旗標 {我的判斷} (Bridge 表)
- `feature_list.json` 沒有 `steps`、`checker` 欄位；`passes` 只在建立時寫成 `false`，沒找到會改成 `true` 的程式 {我的判斷} (Bridge 表)
- Grader 與自報結果對應 P13 `code-verify` 的通過規則：門檻是 code-based，但輸入數字是 agent 自報，沒有獨立、乾淨 context 的 evaluator {我的判斷} (Bridge 表)
- Error analysis 與 Red Team 對應 Error Analysis 頁的 Red Team 卡與 Debug with Log 卡：攻擊測試放 `tests/red_team/`、失敗重跑 3 次、失敗交給 `fail-cases-error-analysis`、0 失敗不等於安全 {我的判斷} (Bridge 表)
- 差異：Debug with Log 只針對一份 log 找原因，不做失敗分類與計數 {我的判斷} (Bridge 表)
- Eval 標準的三處對應 Comparison Test 卡：都先談設計決定再鎖計畫，準備測資 ≈ 題庫、判定 ≈ grader；頁面只放報告，題庫代表性與 grader 校準由 skill 與聊天處理，PM 沒有檢查 {我的判斷} (Bridge 表)

### 人審關卡一覽（P11 的實例）
- G1 指令籃貼上（S3）：使用者複製貼上，agent `--dry-run` 後套用 {討論結論} (人審關卡)
- G2 Step 3 的 AC：使用者逐條確認或捨棄，全部處理完才 `done` {討論結論} (人審關卡)
- G3 Step 5 的 finding：使用者標 `adopted` 或 `dismissed`，agent 改 spec 並重審 {討論結論} (人審關卡)
- G4 Step 6 Approve Final Spec 與 G5 Step 7 Approve design 只有使用者能決定；通過後分別登記 spec 並自動開始 Step 7、自動開始 Step 8 {討論結論} (人審關卡)
- G6 infra 差異（S8）：使用者看過 `infra-diff` 後 `infra.apply` 或 `infra.dismiss`；G7 `spec.expand` 草稿（S6）核准後才 `task.add` {討論結論} (人審關卡)
- G8 Red Team 要使用者要求才跑，並確認攻擊矩陣，之後才寫攻擊測試並執行 {討論結論} (人審關卡)
- G9 打包的資安問題：使用者回答秘密與 `.db` 資料怎麼處理後才 `pack`，agent 不自己加 `--allow-sensitive` {討論結論} (人審關卡)
- G10 刪除（S2、S7）：使用者 `confirm` 後才 `task.remove` 或 `feature.remove` {討論結論} (人審關卡)

### how
- 用法三步：問 PM 哪個編號做了類似的事 → 查表讀「相同」與「不同」 → 「不同」就是要學的部分 {討論結論} (how)
- 例：學 optimistic concurrency 時對到 P2 的 `expect`；相同是寫入時帶舊版本，剩下要學的只有「衝突之後怎麼重試」{示意} (how)

### 決定與規則
- 之後新 note 的 `related` 加上 `pm-agent-design-pattern`，「不同」欄用 P、S、G 編號引用 {我的判斷} (決定與規則)
- 每個類比都要寫「不同」；沒有「不同」的類比容易讓人誤以為兩者等價 {我的判斷} (決定與規則)

### 容易搞錯
- 表是類比，PM 不是 Anthropic memory 的實作 {討論結論} (容易搞錯)
- 「PM 沒有 X」只依文件與少量程式判斷，沒有掃全部腳本，其他腳本可能有 {我的判斷} (容易搞錯、待決)
- 表跟著 PM repo 版本走；repo 改了，編號與對應都可能要重做（這版就是因為 repo 移除了 SDD、DAG、Dreaming）{討論結論} (容易搞錯)

### 待決與下一步
- 待決：表中的缺口要不要補進 PM 設計——失敗升級成回歸測試的規則、獨立的 evaluator、`passes` 的回寫、對 Debug 的失敗做分類與計數 {OPTIONAL} (待決)
- 下一步：冪等與樂觀鎖（`batch_id` + `expect`）{討論結論} (待決與下一步)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：[[optimistic-concurrency]]、[[skill-state]]、[[progressive-disclosure]]、[[cache-invalidation]]、[[agent-system-memory-layers]]、[[agent-harness-design]]、[[dreaming]]、[[pass-by-reference]]、[[single-source-of-truth]]、[[single-writer]]、[[dreaming-x-web-content-acquisition]]、[[agent-orchestration-patterns]]、[[golden-regression-gate]]、[[error-analysis-loop]]、[[grader-alignment]]、[[golden-dataset]]、[[promotion-gate]]、[[injected-context-x-cache-invalidation]]、[[skill-state-x-event-log-current-state]]、[[agent-orchestration-patterns-x-partition-by-key]]、[[agent-system-memory-layers-x-saga-compensation]]、[[idempotent-consumer]]
- system-design 對應概念：版本檢查寫入（[[versioned-write]]、[[optimistic-concurrency-x-pessimistic-lock]]）、增量 patch 與 event log（[[event-log-current-state]]）、`stale` 標記與 cache 失效、P3 的單一真實來源、人審關卡與狀態機支線（[[state-transition-authz]]、[[exception-state-branch]]、[[state-machine-ownership]]）、`batch_id` + `expect` 的冪等（[[idempotent-consumer]]）、不可信輸入（[[web-content-acquisition]]）
- 可能的新頁：PM 系統當 bridge 的 decision 頁（{使用者決定}）；「類比必寫不同」可併入既有 bridge 寫法規則

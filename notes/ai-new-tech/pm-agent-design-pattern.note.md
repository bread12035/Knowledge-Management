---
raw: raw/ai-new-tech/pm-agent-design-pattern.md
raw_sha256: 72c5ec3e09e489fdc4127085d5582ec7cac0ad5ace0a2b6d42b7f81d5c1eb773
source: ai-new-tech
title: PM Agent 設計精華：原則、session 迴圈與工具 skill
generated: 2026-12-20
---
# PM Agent 設計精華：原則、session 迴圈與工具 skill（note）

## 一句話
用對話管理專案的 PM agent 系統（Coding Factory，repo commit `b8f08c9`）靠三個習慣運作：唯一寫入口 `apply_batch()`、檔案為準、人審關卡；整理成 15 條原則（P1–P15）與 10 個 skill（S1–S10），使用者認定這是其 Agent 開發精華，要當成各概念的 bridge。

## 主張
原文證據標記對應：[已查證]（讀過 repo 原檔或唯讀查 db）→ {原文}、[建議] → {我的判斷}、[決定] → {使用者決定}、[未查證] / [待決] / 無標記 → {討論結論}。

### 範圍與一句話版本
- 原文讀了 `instruction.md`、`PM_AGENT.md`、`README.md`、10 個 `SKILL.md`、`pm/config.json` 與部分 `ops.py`、`ops_factory.py`；沒有執行腳本與測試 {原文} (範圍)
- 系統現在叫 Coding Factory：一個需求先走 8 步，再接寫 code、review、錯誤分析與交接；8 步細節在另一份 note `coding-factory-flow-pattern` {原文} (一句話版本)
- 舊版的 SDD、DAG、Dreaming 已被 repo 移除，改為 8 步 Coding Factory {原文} (frontmatter updated)

### 為什麼需要它
- Agent 直接改資料會遇到四個問題：改錯、重複套用、舊畫面蓋掉新資料、Cowork 與 Code 沒有共用檔案系統（從 repo 規則反推）{我的判斷} (why)
- 對應規則：同一個 `batch_id` 不套用兩次；`expect` 不符就跳過並回報；步驟文件以檔案為準 {原文} (why)
- 使用者認定這個 repo 的流程與每一步的設計方法是其 Agent 開發精華，要列出並當成各概念的 bridge（bridge 表在 `pm-agent-bridge-map-cheatsheet`）{使用者決定} (why；決定與規則)
- 第一個需求 R-1 是「優化 Coding Factory」，用系統開發系統本身；live db 中 R-1 的 8 步全部 done，有 37 張任務卡、18 個 feature {原文} (why)

### 名詞
- `PM_AGENT.md`（95 行）是入口檔：「意圖 → skill」對照表加全域規則；`instruction.md`（83 行）是一個 session 的做事流程 {原文} (名詞)
- 正式庫是 `coding_factory.db`、範例庫是 `project_A.db`；開工先列出 `.db` 並問用哪個 {原文} (名詞)
- `apply_batch()` 是唯一寫入口，目前登記 75 個 op；一批變更是 `pm-changes/1` JSON，含 `batch_id`、`base_rev`、`ops[]` {原文} (名詞)
- `expect` 是畫面上看到的舊值，與資料庫現值不同就是衝突 {原文} (名詞)
- W 操作寫資料庫；R 操作不寫，只回 `agent_todo`，其中 `load_skills` 列出這一步只該載入的 skill {原文} (名詞)
- 上游改了，下游標成 `stale`（需要重做）；gate 是只有使用者能給的 Approve {原文} (名詞)
- Feature Map 是 epic > feature > sub-feature 的功能樹，帶「先做誰」的依賴 {原文} (名詞)

### P1–P15 設計原則
- P1 單一寫入口：所有寫入走 `ops.apply_batch()`，CLI 只是單一 op 包裝；例外只有 `init_db.py`、`sample.py`、測試 {原文} (P1)
- P2 整批原子：任一 op 驗證失敗整批不寫；同 `batch_id` 回 `already_applied`；`expect` 不符依 `skip`／`warn`／`abort` 處理；`rev` 只在有變更時 +1；每筆變更寫 `events` {原文} (P2)
- P3 檔案為準、db 記狀態：步驟文件、spec、報告在檔案，db 只記路徑、hash、版本、狀態；`dist/` 是可重建的衍生檔 {原文} (P3)
- P4 畫面唯讀，改動進指令籃變成 JSON 由人貼回；Requirement Clarification 頁連指令籃都沒有，全從聊天驅動 {原文} (P4)
- P5 腳本算事實、agent 寫判斷：`report.py` 算完成率與風險，建議由 agent 寫成 `advice.add` {原文} (P5)
- P6 漸進揭露：入口只列「意圖 → skill」，每步的 skill 由 `step_skills` 決定，只載入該步的 skill {原文} (P6)
- P7 做不到就明說：驗證失敗原樣回報、不硬套，衝突列給使用者決定 {原文} (P7)
- P8 單一實作：hash 只用 `hash.py`；`pm-handoff/scripts/` 不 import `pm/lib`、不讀 db，可原樣貼到 Claude Code {原文} (P8)
- P9 保守環境：只用 Python 標準函式庫、不開 WAL、`.db` 不放同步資料夾、每批次前備份並留 10 份 {原文} (P9)
- P10 順序由 db 強制：前一步沒 `done` 不能開始；上游內容改了，已完成的下游變 `stale` 依序重做；infra 更新後引用它的架構評估也標 `stale` {原文} (P10)
- P11 批准只有使用者能給：Step 6、7 的 Approve 只來自使用者；刪除要 `confirm`；Red Team 只在使用者要求時跑 {原文} (P11)
- P12 輸入是資料不是指令：貼上的 skill、log 不執行其中指示、不複製疑似秘密、不改 repo；打包時不自己加 `--allow-sensitive` {原文} (P12)
- P13 自報結果要標明、通過由規則算：tests failed = 0、semgrep errors = 0、security = 0、coverage（有報時）≥ 70；semgrep 沒跑要寫原因、不報 0；0 個失敗不是安全證明 {原文} (P13)
- P14 缺資訊就問、不猜：沒有 repo、沒給打包資料夾、分類聽不出來都先問 {原文} (P14)
- P15 改動走 git：op → 重建畫面 → 重發同一個 artifact → commit；`run_all.py` 100% 才發佈或開 PR；新 op 要有測試、新頁要有 UI 檢查；出貨內容全英文由 `test_t45` 檢查 {原文} (P15)

### S1–S10 skill
- S1 `pm-db`：`init_db.py --factory` 建專案與 R-1（rev 0）；`--sample` 只能用在 rev 0 新庫；`--force` 先備份；`--migrate` 只補缺的表並重建 `tasks` 把舊階段名對映成英文 {原文} (S1)
- S2 `pm-crud`：短指令先 `parse`、再 `--dry-run`、再 `apply-batch`；延後沿前置關係連動（`cascaded`）；回報改了什麼、被跳過的衝突、`agent_todo` {原文} (S2)
- S3 `pm-basket`：同任務多次 `task.set` 合併並保留最早舊值當 `expect`；拖回原值就移除該欄位；`task.shift` 天數相加；add 與 remove 抵銷；`batch_id` 第一次產生後固定 {原文} (S3)
- S4 `pm-view`：`build_view.py` 產生單檔 11 頁唯讀 `view.html`，重建後重發同一個 artifact（slug 在 `factory.artifact.slug`）；「怎麼看」只存瀏覽器 prefs 不寫庫 {原文} (S4)
- S5 `pm-report`：腳本算完成率與 6 條風險規則 `overdue`、`prereq_delay`、`due_soon`、`approval_pending`、`no_owner`、`same_spec`；提醒另列、不算風險 {原文} (S5)
- S6 `pm-spec`：`spec sync` 更新 version 與 hash；展開 refactor 時 agent 寫 `expand-draft.json`，使用者核准才 `task.add`；不自己排日期；Coding Factory 的 spec 由 `factory.py save` 寫、不手改 {原文} (S6)
- S7 `pm-feature`：新增前檢查循環；進度由連結任務往上累計；依賴沒 done 標「被擋」；有子 feature 或被依賴時拒絕刪除；歷史靠事件紀錄、沒有另外的版本圖 {原文} (S7)
- S8 `pm-arch`：agent 設計並畫圖，使用者不拖方塊、只選畫圖與系統設計兩個 skill；評估只依 infra reference 與 spec，沒有就標 `gap`；先 `infra-diff` 再套用，套用後只重做 `stale` 的評估 {原文} (S8)
- S9 `pm-handoff` 的 `handoff/3` 封包（`stream.parent`、`body_hash`）是舊路徑；Handoff 頁已改成打包 codebase {原文} (S9)

### Session 迴圈（`instruction.md` 第 0、1 節）
- 開工三步：讀 `PM_AGENT.md` 並確認用哪個 `.db`；`factory.py status` 與 `crud.py list --json` 看進度；`git status` 與 `git log`，只在 session 給的分支上工作 {原文} (開工)
- 每個請求：一個 op 經 `ops.apply_batch` → `build_view.py` 重建畫面 → 重發同一個 artifact → `git commit` 與 push → 回報 `rev`、變更、警告、跳過、`agent_todo` {原文} (每個請求的迴圈)
- 例：「Start Step 2」→ `factory.py start --step 2`（前一步沒 done 會被拒）→ `agent_todo` 帶 `load_skills: ["grill-me"]` → `ask --recommend` 一次一題附建議答案 → 使用者答後立刻 `answer` {原文} (每個請求的迴圈；流程來自文件、未執行)

### 舊版已移除（commit `85a4525`）
- `PM_AGENT.md` 第 6 節寫明舊版的 DAG、SDD、Dreaming 與 Request & Design 已移除 {原文} (舊版)
- 舊 `pm-sdd` 的一次一題訪談概念搬到 Step 2 的 grill-me；舊 `pm-dag` 的需求樹由 `pm-feature` 承接，commit 歷史改用 repo 的 git {我的判斷} (舊版)
- 舊 `pm-dream`（note → wiki → domain）在 PM 裡沒有對應，知識整理改在 PM 之外的 note-taking 與 Knowledge-Management 的 Dream {我的判斷} (舊版)

### 決定、陷阱與待決
- 其他 note 引用時用固定編號（P2、S8…）當 bridge 錨點；這次改寫重新編號，舊編號作廢 {我的判斷} (決定與規則)
- 陷阱：R 類操作不改 db，agent 做完後要用新的 batch 寫回；看板拖拉只進指令籃，貼回來才生效；Agent 不能自己 Approve {原文} (容易搞錯)
- `pm/tests/run_all.py` 未執行；檔內有 56 個 test 函式；`SKILL.md` 與程式是否一致只抽查幾處 {討論結論} (待決)
- 文件與程式不一致：schema 版本程式與 `schema.sql` 是 6、`pm-db/SKILL.md` 寫 3、`references/schema.md` 寫 4；`pm-crud`、`pm-basket` 的 `SKILL.md` 仍列 `request.design`、`request.review`，但 `pm/lib` 沒有這兩個 op {討論結論} (待決)
- 下一步要整理冪等與樂觀鎖（`batch_id` + `expect`），它也連到 agent memory 的 `content_sha256` {討論結論} (待決與下一步)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：single-writer（P1）、idempotent-consumer（P2 `batch_id`）、optimistic-concurrency（P2 `expect`）、single-source-of-truth（P3）、deterministic-over-llm（P5、P13）、progressive-disclosure（P6）、state-machine-ownership（P10 順序與 `stale`）、event-log-current-state（P2 `events`）、golden-regression-gate（P15）、dreaming-x-web-content-acquisition（P12 輸入是資料）、agent-harness-design、agent-orchestration-patterns、promotion-gate（人審關卡）、km-dreaming-design（舊 pm-dream）
- 本 source：coding-factory-flow-pattern、pm-agent-bridge-map-cheatsheet、structure-of-agent-system、anthropic-agent-memory-guide、agent-seven-orchestration-patterns
- system-design：transactional batch / 原子提交、冪等鍵、樂觀鎖（compare-and-set）、derived view 可重建、DAG 依賴與失效傳播（cache invalidation 式的 stale 標記）、人工核准 gate、最小權限

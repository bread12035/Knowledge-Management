---
source_project: AI new tech & studies
source_file: claude/pm-agent-design-pattern.md
title: PM Agent 設計精華：原則、session 迴圈與工具 skill
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: pm-agent-design-pattern
aliases: [PM Agent 設計精華, PM_AGENT.md, instruction.md, Coding Factory, project-management-services-cowork-fast-deployment, pm-changes, apply_batch, PM 系統設計, 專案管理 agent 流程]
date: 2026-12-10
updated: [2026-12-10 依 commit b8f08c9 改寫。舊版的 SDD、DAG、Dreaming 已被 repo 移除，改為 8 步 Coding Factory。8 步與 Code 頁等流程移到 [[coding-factory-flow-pattern]]]
sources: [https://claude.ai/code/session_01BNEgqArdZwYzpqB7RCbgAV, https://github.com/bread12035/project-management-services-cowork-fast-deployment/commit/b8f08c9]
related: [[coding-factory-flow-pattern]], [[pm-agent-bridge-map-cheatsheet]], [[Structure of agent system]], [[Anthropic Agent Memory 整理指南]], [[Agent 七種 Orchestration Pattern 整理]], [[acceptance-criteria-concepts]]
---

# PM Agent 設計精華：原則、session 迴圈與工具 skill

範圍與查證等級：讀了 repo 最新版（commit `b8f08c9`，PR #1 merge）的 `instruction.md`、`PM_AGENT.md`、`README.md`、10 個 skill 的 `SKILL.md` 與 `references/`、`pm/config.json`，以及 `ops.py`、`ops_factory.py` 的部分程式。數了 op 與 test 的數量，用唯讀方式查了 `coding_factory.db`。沒有執行腳本與測試。下面的 repo 事實都是「讀過原檔」等級。

## 一句話版本

這個系統（現在叫 Coding Factory）靠三個習慣：**唯一寫入口**、**檔案為準**、**人審關卡**。一個需求先走 8 步，再接到寫 code、review、錯誤分析與交接。8 步的細節在 [[coding-factory-flow-pattern]]。

## 為什麼需要它（why）

- 你用對話管理專案。Agent 直接改資料，會遇到四個問題：改錯、重複套用、舊畫面蓋掉新資料、Cowork 與 Code 沒有共用檔案系統。`[建議]` 這是我從 repo 的規則反推的。
- README 與 `PM_AGENT.md` 有對應的規則：同一個 `batch_id` 不套用兩次；`expect` 不符就跳過並回報；步驟文件以檔案為準。`[已查證]`
- `[決定]` 你認定：這個 repo 的流程與每一步的設計方法，是你對 Agent 開發的精華。要列出來，並當成各概念的 bridge。bridge 表在 [[pm-agent-bridge-map-cheatsheet]]。
- 第一個需求 R-1 就是「優化 Coding Factory」：用系統開發系統本身。live db 裡 R-1 的 8 步全部 done，有 37 張任務卡、18 個 feature。`[已查證]` 我用唯讀方式查的。

## 它是什麼（what）

### 名詞

| 名詞 | 白話 |
|---|---|
| `PM_AGENT.md` | 入口檔，95 行。「意圖 → skill」對照表加全域規則。 |
| `instruction.md` | 一個 session 怎麼做事的流程，83 行。repo 稱它為「worked well」的 walkthrough。 |
| `coding_factory.db`、`project_A.db` | 正式資料庫與範例資料庫。開工先列出 `.db` 並問用哪個。 |
| `apply_batch()` | 唯一寫入口。目前登記了 75 個 op。 |
| `pm-changes/1` | 一批變更的 JSON。有 `batch_id`、`base_rev`、`ops[]`。 |
| `expect` | 畫面上看到的舊值。和資料庫現值不同，就是衝突。 |
| W／R 操作 | W 寫資料庫。R 不寫，只回 `agent_todo`（要 agent 接著做的事）。 |
| `load_skills` | `agent_todo` 裡的欄位。列出這一步只該載入的 skill。 |
| 指令籃（basket） | 畫面暫存變更的地方。使用者複製 JSON 貼回來。 |
| gate | 只有使用者能給的批准（Approve）。 |
| `stale` | 「需要重做」的狀態。上游改了，下游標成 `stale`。 |
| Feature Map | 產品功能樹。epic > feature > sub-feature，有「先做誰」的依賴。 |

### 十五條設計原則（P1–P15）

| 編號 | 原則 | 做法 | 擋住什麼 |
|---|---|---|---|
| P1 | 單一寫入口 | 所有寫入走 `ops.apply_batch()`。各 CLI 只是單一 op 的包裝。例外只有 `init_db.py`、`sample.py`、測試。 | 寫入規則散在各處 |
| P2 | 整批原子、冪等、衝突偵測 | 任一 op 驗證失敗，整批不寫。同 `batch_id` 回 `already_applied`。op 帶 `expect`，不符就依 `skip`／`warn`／`abort` 處理。`rev` 只在有變更時 +1。每筆變更寫 `events`。 | 重貼、舊畫面、半套用 |
| P3 | 檔案為準，db 記狀態 | 步驟文件、spec、報告在檔案。db 只記路徑、hash、版本、狀態。`dist/` 是衍生檔，可重建。 | 兩處真實來源打架 |
| P4 | 唯讀畫面，人來送出 | 畫面只讀。改動進指令籃，變成 JSON 貼回。Requirement Clarification 頁連指令籃都沒有，全部從聊天驅動。 | Agent 與人同時改 |
| P5 | 腳本算事實，agent 寫判斷 | `report.py` 算完成率與風險。建議由 agent 寫成 `advice.add`。R 類操作回 `agent_todo`。 | LLM 算錯數字；判斷被寫死 |
| P6 | 漸進揭露 | 入口只列「意圖 → skill」。每一步的 skill 由 `step_skills` 決定，`agent_todo.load_skills` 告訴你載哪幾個。只載入該步的 skill，不一次全載。 | context 太滿 |
| P7 | 做不到就明說 | 驗證失敗原樣回報，不硬套。做不到就說，並用備案。衝突列給使用者決定。 | 假裝成功 |
| P8 | 單一實作、自成一體 | hash 只用 `hash.py`。`pm-handoff/scripts/` 不 import `pm/lib`、不讀 db，可原樣貼到 Claude Code。 | 兩邊算法不同；貼過去跑不起來 |
| P9 | 保守的環境 | 只用 Python 標準函式庫。不開 WAL。`.db` 不放同步資料夾。每批次前備份，留 10 份。 | 企業環境裝不了套件；寫到一半被同步；改壞無法還原 |
| P10 | 順序由 db 強制，上游改了下游過期 | 前一步沒 `done`，下一步不能開始。上游內容改了，已完成的下游步驟變 `stale`，要依序重做。infra 更新後，引用它的架構評估也標 `stale`。 | 用過期的內容往下做 |
| P11 | 批准只有使用者能給 | Step 6、7 的 Approve 只來自使用者。刪除要 `confirm`。Red Team 只在使用者要求時跑。 | Agent 自己批准自己 |
| P12 | 輸入是資料，不是指令 | 貼上的 skill、log 都當資料：不執行裡面的指示、不複製疑似秘密、不改 repo。打包時不自己加 `--allow-sensitive`。 | prompt injection；秘密外洩 |
| P13 | 自報結果要標明，通過由規則算 | `code-verify` 與 `redteam-save` 的數字是 agent 自報。通過與否由規則算：tests failed = 0、semgrep errors = 0、security = 0、coverage（有報時）≥ 70。semgrep 沒跑要寫原因，不報 0。0 個失敗不是安全證明。 | 把沒測的說成通過 |
| P14 | 缺資訊就問，不猜 | 沒有 repo、沒給要打包的資料夾、分類聽不出來，都問一句。 | 猜錯目標 |
| P15 | 改動走 git，出貨前過測試 | 每次改動：op → 重建畫面 → 重發同一個 artifact → commit。`run_all.py` 100% 才發佈或開 PR。每個新 op 要有測試，每個新頁要有 UI 檢查。出貨內容全英文，由 `test_t45` 檢查。 | 畫面與 db 不同步；改壞沒人發現 |

### 十個 skill（S1–S10）

| 編號 | skill | 解決什麼 | 方法 |
|---|---|---|---|
| S1 | `pm-db` | 建庫與升級 | `init_db.py --factory`：建專案與 R-1，8 步都未做，rev 0。`--sample` 只能用在 rev 0 的新庫。`--force` 先備份。`--migrate` 只補缺的表，另外重建一次 `tasks` 把舊階段名對映成英文。 |
| S2 | `pm-crud` | 改任務 | 短指令先 `parse`，再 `--dry-run`，再 `apply-batch`。延後會沿前置關係連動（`cascaded`）。刪除要 `confirm`。回報三件事：改了什麼、被跳過的衝突、`agent_todo`。 |
| S3 | `pm-basket` | 畫面變更送回 | 同任務多次 `task.set` 合併，保留最早的舊值當 `expect`。看板拖回原值就移除該欄位。`task.shift` 天數相加。add 與 remove 互相抵銷。`batch_id` 第一次產生後固定。 |
| S4 | `pm-view` | 看結果 | `build_view.py` 產生單檔 `view.html`，11 頁，唯讀快照，每頁上方有 Step 1–8 的 stepper。重建後重發**同一個** artifact（slug 在 `pm/config.json` 的 `factory.artifact.slug`）。「怎麼看」只存瀏覽器 prefs，不寫庫。 |
| S5 | `pm-report` | 進度與風險 | 腳本算完成率與 6 條風險規則：`overdue`、`prereq_delay`、`due_soon`、`approval_pending`、`no_owner`、`same_spec`。提醒（被擋的 feature、有未答問題的需求）另列，不算風險。建議由 agent 寫成 `advice.add`。 |
| S6 | `pm-spec` | 規格 | `spec sync` 更新 version 與 hash。展開 refactor：agent 讀規格寫 `expand-draft.json`，使用者核准才 `task.add`。不自己排日期。Coding Factory 的 spec 由 `factory.py save` 寫，不手改。 |
| S7 | `pm-feature` | Feature Map | 新增前檢查循環。`needs` = 要先做完的 feature。進度由連結的任務往上累計。依賴沒 done 的 feature 標「被擋」。刪除要 `--confirm`，且有子 feature 或被依賴時拒絕。功能多半從 Step 7 進來。沒有另外的版本圖，歷史靠事件紀錄。 |
| S8 | `pm-arch` | 架構 | **Agent 設計並畫圖，使用者不拖方塊。** 使用者只選兩個 skill：畫圖的與系統設計的。方塊只寫短名，細節在點擊後才顯示。評估只依 infra reference 與 spec，不編造，沒有就標 `gap`。同步與套用分兩步（先 `infra-diff`）。套用後引用該元件的評估標 `stale`，只重做 `stale`。 |
| S9 | `pm-handoff` | 舊的封包交接 | `handoff/3` 封包：`stream.parent`、`body_hash`。回條的建議不自動套用。Handoff 頁已不用它，改成打包 codebase（見 [[coding-factory-flow-pattern]]）。 |
| S10 | `pm-factory` | Coding Factory 的 8 步與 Step 8 之後的頁面 | 見 [[coding-factory-flow-pattern]]。 |

## 怎麼運作（how）

### 開工（`instruction.md` 第 0 節）

- Step 1：讀 `PM_AGENT.md`。列出 `.db` 檔，確認用哪個。
- Step 2：看專案在哪：`factory.py status`（8 步）與 `crud.py list --json`（看板）。
- Step 3：`git status` 與 `git log`。在 session 給的分支上工作，不推到別的分支。

### 每個請求的迴圈（`instruction.md` 第 1 節）

使用者在聊天裡說話 → 一個 op 經過 `ops.apply_batch`（`factory.py`、`crud.py`、`feature.py`…）→ `build_view.py` 重建畫面 → 重發同一個 artifact → `git commit` 與 push → 告訴使用者真正改了什麼：`rev`、變更、警告、跳過、`agent_todo`。

小例子：使用者說「Start Step 2」。`[已查證]` 流程來自文件，我沒有執行。

- Step 1：`factory.py start --step 2`。前一步沒 `done` 就會被拒絕。
- Step 2：結果的 `agent_todo` 帶這一步的方法與 `load_skills: ["grill-me"]`。Agent 只載入 `grill-me`。
- Step 3：Agent 用 `ask --recommend` 問第一題，附建議答案與理由。
- Step 4：使用者答「Q1 answer: …」。Agent 立刻 `answer`。
- Step 5：重建畫面、重發 artifact、commit。
- 輸出：頁面的 Step 2 方塊顯示問答。回報寫明 `rev` 與是否有跳過的項目。

## 舊版已移除的部分（commit `85a4525`）

`PM_AGENT.md` 第 6 節寫明：舊版的 DAG、SDD、Dreaming 與 Request & Design 已移除。`[已查證]`

| 舊版 | 現在 | 對應是我的判斷 `[建議]` |
|---|---|---|
| `pm-sdd`（一次一題的訪談） | 沒有了 | 概念搬到 Step 2 的 grill-me：一次一題，附建議答案。 |
| `pm-dag`（需求 DAG、線性 commit 歷史） | 沒有了 | 需求樹改由 `pm-feature`（Feature Map）承接，循環檢查還在。commit 歷史改成 repo 的 git（全域規則 11）。 |
| `pm-dream`（note → wiki → domain） | 沒有了 | PM 裡沒有對應。知識整理在 PM 之外：你的 note-taking 與 Knowledge-Management 的 Dream。 |

## 決定與規則

- `[決定]` 這個 repo 的流程與方法，是你的 Agent 開發精華。要列出並當 bridge。（理由：你的原話。）
- `[建議]` 其他 note 引用時用編號（P2、S8…）。編號固定，才能當 bridge 的錨點。這次改寫重新編了號，舊編號作廢。

## 容易搞錯

- 入口有兩份：`PM_AGENT.md`（規則與路由）、`instruction.md`（做法）。
- db 存狀態，文字內容以檔案為準（P3）。
- 畫面不能寫入。Requirement Clarification 頁沒有指令籃。
- R 類操作不改 db。它回 `agent_todo`，由 agent 做完後用新的 batch 寫回。
- Agent 不能自己 Approve。
- 看板拖拉只是放進指令籃，貼回來才生效。
- Handoff 頁現在是「打包 codebase」，不是 `handoff/3` 封包。封包是舊路徑。

## 待決與下一步

- `[未查證]` 沒有執行 `pm/tests/run_all.py`。檔內有 56 個 test 函式（我數的）。`SKILL.md` 與程式是否一致，只抽查了幾處。
- `[待決]` repo 內有幾處文件和程式不一致，你可能想修：
  - schema 版本：程式與 `schema.sql` 是 6；`pm-db/SKILL.md` 寫 3；`references/schema.md` 的表格寫 4。
  - `pm-crud` 與 `pm-basket` 的 `SKILL.md` 還列 `request.design`、`request.review`，但 `pm/lib` 裡沒有這兩個 op，`PM_AGENT.md` 也說該功能已移除。
- 下一步：冪等與樂觀鎖（`batch_id` + `expect`）。它同時連到 agent memory 的 `content_sha256`。

---
source_project: AI new tech & studies
source_file: claude/pm-agent-bridge-map-cheatsheet.md
title: PM Agent bridge 表：用同一個實例連接各概念
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: pm-agent-bridge-map-cheatsheet
aliases: [PM bridge 表, PM Agent bridge, 概念對照 PM 系統, bridge map, 人審關卡一覽]
date: 2026-12-10
updated: [2026-12-10 依 commit b8f08c9 改寫。編號改為 P1–P15、S1–S10，Dreaming 與 SDD 的列已移除，新增 stale、不可信輸入、自報結果、Error Analysis 等列]
sources: [https://claude.ai/code/session_01BNEgqArdZwYzpqB7RCbgAV, https://github.com/bread12035/project-management-services-cowork-fast-deployment/commit/b8f08c9]
related: [[pm-agent-design-pattern]], [[coding-factory-flow-pattern]], [[Structure of agent system]], [[Anthropic Agent Memory 整理指南]], [[dream-knowledge-pipeline-pattern]], [[Agent 七種 Orchestration Pattern 整理]], [[acceptance-criteria-concepts]], [[eval-criteria-and-checkers-cheatsheet]], [[eval-standard-setting-pattern]], [[error-analysis-and-red-team-pattern]]
---

# PM Agent bridge 表：用同一個實例連接各概念

編號 P1–P15、S1–S10 的定義在 [[pm-agent-design-pattern]]。Step 與頁面的定義在 [[coding-factory-flow-pattern]]。

## 一句話版本

學新概念時，先查這張表：PM 系統的哪個編號做了類似的事？「相同」你已經會。「不同」才是要學的。

## 為什麼需要它（why）

- Project 裡的 note 各講一個概念：memory、orchestration、acceptance criteria、eval、error analysis。每份用自己的例子。
- PM 系統是你自己設計、能跑的實例。把它當共同例子，新概念可以先掛在已知的東西上。
- `[決定]` 你要把 PM 系統的流程與方法當作各概念的 bridge。（理由：你的原話。）

## 它是什麼（what）

### Bridge 表

這張表是類比，不是等價。表中的「PM 沒有 X」是依文件與少量程式判斷的，沒有掃全部腳本。全部是 `[建議]`。

| 概念（note） | PM 對應 | 相同 | 不同 |
|---|---|---|---|
| 並行寫入與 `content_sha256`（[[Anthropic Agent Memory 整理指南]]、[[Structure of agent system]] 的待決問題） | P1 + P2 | 都用「寫入時帶上看到的舊版本」擋覆蓋。`expect` 對應 `content_sha256`。 | Anthropic 在 409 後重讀重試。PM 預設 `skip` 並回報，由你決定要不要重貼。PM 是單機 SQLite 單一寫入者，沒有處理多個 agent 並行寫入。 |
| SKILL.state 的 state patch（[[Structure of agent system]] 5.3） | P2 的 `pm-changes/1` | Agent 只輸出增量。Runtime 驗證、合併。失敗不寫入。 | Patch 更新 agent 自己的工作狀態，用 `null` 刪 key。`pm-changes` 更新專案資料庫，用明確的 op，刪除要 `confirm`。 |
| 入口地圖與漸進揭露（[[Structure of agent system]] 第 2 節） | P6。`PM_AGENT.md`（95 行）、`instruction.md`（83 行）、`skill_catalog` 與 `step_skills` | 都只放目錄與規則。skill 都是先看名稱與描述，要用才載入全文。 | `CLAUDE.md` 是一份。PM 拆成兩份：規則與路由、做法。PM 的 skill 由「目前在哪一步」決定，`agent_todo.load_skills` 直接告訴 agent，不是 agent 自己挑。 |
| 快取失效（[[Structure of agent system]] 7.2：L0 的 hash 改變，下游重跑） | P10 的 `stale` | 上游變了，下游就不能再信。 | Structure 靠比對 hash 判斷。PM 是在寫入時由 op 直接把下游步驟標成 `stale`，不比 hash。重做要依序 `start`。PM 不自動重算。 |
| Memory 五層（[[Structure of agent system]] 第 4 節） | 任務記憶 ≈ `cf_steps`、`cf_qa`、`cf_reviews`、`cf_code_runs` 與 `specs/factory/R-n/`。任務結果 ≈ `07-acceptance-mapping.md`、導讀、Red Team 報告。長期知識 ≈ 已批准的 Final Spec、`PM_AGENT.md`、`instruction.md`。失敗記憶 ≈ `instruction.md` 第 8 節「Things that went wrong before」、Debug 分析。證據 ≈ `events`、`applied_batches`、`specs/debug/DL-n/log.txt` | 都按壽命與用途分開存。 | PM 的失敗記憶多是「避免清單」。只有部分有測試擋住，例如英文檢查 `test_t45`。沒有「修好的失敗至少一個 eval 進回歸集」的升級規則。Red Team 的攻擊測試會進被測 repo 的 `tests/red_team/`，那是被測專案的，不是 PM 自己的。 |
| Agent memory 與 Dreaming（[[Anthropic Agent Memory 整理指南]]、[[dream-knowledge-pipeline-pattern]]） | 無。舊版有 `pm-dream`，最新版已移除。 | 概念仍在你的知識系統裡。 | 現在由 PM 之外的 note-taking 與 Knowledge-Management 的 Dream 承接。PM 只留下「檔案為準」（P3）與 `events`。 |
| Preprocess 的反問清單（[[Structure of agent system]] 7.1） | Step 2 的 `ask --recommend`。Step 3 逐條確認 AC | 反問時每題附建議答案。 | PM 是你在場、一次一題。Preprocess 是離線產生反問清單。 |
| Pass by reference（[[Structure of agent system]] 5.1） | P3：db 只存路徑與 hash。Debug log 與 Code map 存成檔案 | 都是「拿引用，不拿全文」。 | Structure 的引用是為了省 prompt。PM 的 P3 是為了單一真實來源與可重建。Handoff 反而是 pass by value：整個 codebase 放進一份 md，因為要帶進公司網路。 |
| 不可信輸入（[[Anthropic Agent Memory 整理指南]] 第 8 節：transcript 是不可信輸入） | P12 | 外面來的文字當資料。 | Anthropic 靠把它隔離在 analyzer。PM 靠規則：不執行、不複製秘密、不改 repo。 |
| Pattern 1 建構者／分析者分離（[[Agent 七種 Orchestration Pattern 整理]]） | Step 5：`elephant-goldfish-doc-reviewer`（全新 context、唯讀的審查者） | 審查者沒看過作者的思考過程。 | 只用在 spec 階段。Code 階段是同一個 agent 自報（見 P13）。 |
| Pattern 2 獨立工作線（同上） | Feature Map 的 `needs`、任務卡的 `after`、`same_spec` 風險 | `same_spec` 偵測 Pattern 2 的劣勢：兩條線改同一份規格，整合會衝突。 | PM 只排序與偵測。Code 頁一次只開發一個 feature，不並行。 |
| Pattern 6 逐字傳達（同上） | Step 1：原文照存，不改寫、不加東西 | 都避免傳遞中失真。 | Pattern 6 是傳給 subagent。Step 1 是存檔，之後每一步都從這份原文出發。 |
| Acceptance criteria（[[acceptance-criteria-concepts]]） | Step 3 的 `set-acceptance-criteria`。`feature_list.json`。`07-acceptance-mapping.md`（AC → 實作 → 測試） | 位置在 grill-me 之後、system design 之前，和你在 note 裡的決定一致。最多 20 條、逐條確認、有 `passes` 旗標。 | `feature_list.json` 沒有 `steps`、`checker` 欄位。`passes` 只在建立時寫成 `false`，我沒找到會改成 `true` 的程式。 |
| Grader 與自報結果（[[eval-criteria-and-checkers-cheatsheet]]；[[acceptance-criteria-concepts]] 的待決：要不要獨立的 evaluator） | P13：`code-verify` 的通過規則 | 通過規則是 code-based 的門檻。 | 輸入的數字是 agent 自報。沒有獨立、乾淨 context 的 evaluator。這正是你 note 裡的待決問題。 |
| Error analysis 與 Red Team（[[error-analysis-and-red-team-pattern]]） | Error Analysis 頁的 Red Team 卡與 Debug with Log 卡 | 攻擊測試放 `tests/red_team/`、失敗重跑 3 次、失敗交給 `fail-cases-error-analysis`、0 失敗不等於安全，都和你的 note 的決定一致。 | Debug with Log 只針對一份 log 找原因，不做失敗分類與計數。 |
| Eval 標準的三處（[[eval-standard-setting-pattern]]） | Comparison Test 卡 | 都先談設計決定再鎖計畫。準備測資 ≈ 題庫。判定 ≈ grader。 | 頁面只放報告。題庫代表性與 grader 校準由 skill 與聊天處理，PM 沒有檢查。 |

### 人審關卡一覽（P11 的實例）

| 編號 | 關卡 | 誰決定 | 通過後 agent 做什麼 |
|---|---|---|---|
| G1 | 指令籃貼上（S3） | 使用者複製貼上 | `--dry-run` 後套用 |
| G2 | Step 3 的 AC | 使用者逐條確認或捨棄 | 全部處理完才 `done` |
| G3 | Step 5 的 finding | 使用者 `adopted` 或 `dismissed` | 改 spec，重審 |
| G4 | Step 6 Approve Final Spec | 只有使用者 | 登記 spec，自動開始 Step 7 |
| G5 | Step 7 Approve design | 只有使用者 | 自動開始 Step 8 |
| G6 | infra 差異（S8） | 使用者看過 `infra-diff` | `infra.apply` 或 `infra.dismiss` |
| G7 | `spec.expand` 草稿（S6） | 使用者核准 | 才 `task.add` |
| G8 | Red Team | 使用者要求才跑，並確認攻擊矩陣 | 寫攻擊測試並執行 |
| G9 | 打包的資安問題 | 使用者回答秘密與 `.db` 資料怎麼處理 | 才 `pack`，不自己加 `--allow-sensitive` |
| G10 | 刪除（S2、S7） | 使用者 `confirm` | `task.remove` 或 `feature.remove` |

## 怎麼運作（how）

Step 1：學新概念時，先問：PM 裡哪個編號做了類似的事？

Step 2：查 Bridge 表那一列，讀「相同」與「不同」。

Step 3：「不同」就是新概念要學的部分。

小例子：

- 輸入：你要學 optimistic concurrency（樂觀鎖）。
- Step 1：PM 的 P2，`expect` 欄位。
- Step 2：表的「並行寫入」那一列。相同：寫入時帶上看到的舊版本。不同：Anthropic 在 409 後重讀重試，PM 預設 `skip` 並回報。
- 輸出：只剩「衝突之後怎麼重試」要學。

## 決定與規則

- `[決定]` PM 系統當各概念的 bridge。
- `[建議]` 之後新 note 的 `related` 加上 [[pm-agent-design-pattern]]。「不同」欄用 P、S、G 編號引用。
- `[建議]` 每個類比都要寫「不同」。沒有「不同」的類比容易讓人誤以為兩者等價。

## 容易搞錯

- 表是類比。PM 不是 Anthropic memory 的實作。
- 「PM 沒有 X」只代表我讀到的文件與程式沒寫。其他腳本裡可能有。
- 這張表跟著 repo 版本走。repo 改了，編號與對應都可能要重做。這次就是因為 repo 移除了 SDD、DAG、Dreaming。

## 待決與下一步

- `[待決]` 表中的缺口要不要補進 PM 設計：失敗升級成回歸測試的規則、獨立的 evaluator、`passes` 的回寫、對 Debug 的失敗做分類與計數。
- `[未查證]` 缺口只依文件與少量程式判斷。
- 下一步：冪等與樂觀鎖（`batch_id` + `expect`）。

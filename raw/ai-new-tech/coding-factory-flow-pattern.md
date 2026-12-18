---
source_project: AI new tech & studies
source_file: claude/coding-factory-flow-pattern.md
title: Coding Factory 流程：8 步與 Step 8 之後的頁面
first_exported: 2026-12-12
updated: 2026-12-19
---
---
name: coding-factory-flow-pattern
aliases: [Coding Factory 8 步, Requirement Clarification, pm-factory, factory.py, Step 1 到 Step 8, Code 頁, Code Review with Eng., Error Analysis 頁, Handoff pack, 8 steps]
date: 2026-12-10
updated: [2026-12-15 加上「後續變更」一節：commit 13c45d2 改了 Step 3、4、6、8、PR 卡片時機與 code-verify。下面的 8 步表仍是 b8f08c9 的舊版]
sources: [https://claude.ai/code/session_01BNEgqArdZwYzpqB7RCbgAV, https://github.com/bread12035/project-management-services-cowork-fast-deployment/commit/b8f08c9, https://github.com/bread12035/project-management-services-cowork-fast-deployment/commit/13c45d2]
related: [[software-factory-skills-cheatsheet]], [[pm-agent-design-pattern]], [[pm-agent-bridge-map-cheatsheet]], [[acceptance-criteria-concepts]], [[error-analysis-and-red-team-pattern]], [[eval-standard-setting-pattern]], [[Agent 七種 Orchestration Pattern 整理]]
---

# Coding Factory 流程：8 步與 Step 8 之後的頁面

來源是 repo 的 `pm-factory/SKILL.md`、`references/step-protocol.md`、`references/code-pages.md`、`instruction.md`、`pm/config.json`。版本 commit `b8f08c9`。沒有執行腳本。設計原則（P1–P15）與 skill 表在 [[pm-agent-design-pattern]]。

## 後續變更（commit 13c45d2，2026-12-15）

下面的表與例子是 `b8f08c9` 的版本。現在的差異如下。完整對照在 [[software-factory-skills-cheatsheet]]。

- `[決定]` Step 4、6、8 不再引用 skill。Step 4、6 用 spec template，章節對齊 `plan.md`。
- `[決定]` Step 3 的驗收標準改用 `set-acceptance-criteria` 的格式：id `F01`／`S01`，加 `steps`、`checker`、`rubric`、`from`。`feature_list.json` 是只含已認可條目的陣列。缺欄位時 `done` 被擋。
- `[決定]` `code-start` 的 todo 要先在 repo 寫 `docs/plan.md`，並複製 `feature_list.json` 到 `docs/`。
- `[決定]` PR 卡片在 `code-verify` 通過後才出。`code-verify` 多 `lint` 欄位。

## 一句話版本

一個需求先走 8 步，變成「規格 + Feature Map + 架構 + 任務卡」。之後一次開發一個 feature，再 review、做錯誤分析、交接。每一步由聊天驅動，順序由 db 強制，批准只有使用者能給。

## 為什麼需要它（why）

- 讓 agent 直接動手寫 code，需求裡沒說清楚的地方它會自己猜。`[建議]` 這是我的推論。
- repo 的規則在擋這件事：Step 1 原文照存，不明白的留給 Step 2 問；Step 4 的 spec 裡每條驗收標準要有一節，沒有那一節就代表漏了。`[已查證]`
- 流程是你設計的，R-1 就是用它來改進它自己。`[已查證]`

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Requirement `R-n` | 一個需求。每個需求有 8 個步驟。 |
| Step 狀態 | `todo`、`doing`、`done`、`stale`（上游改了，要重做）。 |
| AC | Acceptance criterion，驗收標準，`AC-n`。功能面或系統面，最多 20 條。 |
| `feature_list.json` | Step 3 的輸出。每條 AC 一筆：`id`、`category`、`description`、`status`、`passes`。 |
| Feature Map | Step 7 的輸出之一。功能樹加「先做誰」的依賴。 |
| Job card | Step 8 的輸出。一張任務卡有 stage、workdays、`after`（要先完成的卡）。 |
| `skill_catalog`、`step_skills` | `pm/config.json` 裡，可用的 skill 清單與每一步預設用哪些。 |

## 怎麼運作（how）

### 8 步

| Step | 做什麼 | skill | 結束條件 | 寫到哪 |
|---|---|---|---|---|
| 1 Requirement Input | 存使用者的原文。**不改寫、不加東西。** | 無（不接受 skill） | `save` 後 `done` | `01-requirement.md` |
| 2 Grill-me | 一次一題，每題附建議答案與理由。使用者答了就 `answer`。使用者說跳過就 `skip`。 | `grill-me` | 沒有 open 的問題，也沒有模糊處。未答的題會擋住 `done`（除非 `--force`） | `cf_qa`、`02-grill.md` |
| 3 AC | 列功能面與系統面的標準。最多 20 條。一條一條與使用者確認：`confirmed` 或 `dropped`。 | `set-acceptance-criteria` | 全部確認或捨棄。`done` 時寫出 `feature_list.json`，`passes` 都是 `false` | `cf_criteria`、`03-acceptance.md` |
| 4 Spec | `context --step 4` 取得需求、grill 答案、AC。每條 AC 一節。已決定的不改。未決的放「To clarify」。 | `ryan-coding-skills` | 存檔，版本 +1 | `04-spec.md` |
| 5 Doc Review | 審 spec。每個 finding 有嚴重度 `must`／`should`／`nit`。使用者決定 `adopted` 或 `dismissed`。Agent 改 spec（`save --applies N`）。重複到沒有 open。 | `elephant-goldfish-doc-reviewer` | 沒有 open，也沒有「已採用但還沒進 spec」的 finding | `cf_reviews`、`05-review.md` |
| 6 Final Spec | 存最終版。**使用者 Approve。** | `ryan-coding-skills` | Approve 後登記為已批准的 spec，並自動開始 Step 7 | `06-final-spec.md` |
| 7 Architecture + Feature Map | `map-set` 寫 Feature Map，`arch-set` 畫架構並評估。兩者都有才能批准。沒有 feature 涵蓋的 AC 會警告。**使用者 Approve design。** | `plan-system-design`、`diagram-design` | Approve 後自動開始 Step 8 | `features`、`feature_deps`、`arch_*` |
| 8 Job Cards + Timeline | `jobs-set`：每張卡有 stage、workdays、`after`。每條 AC 至少落在一張卡。測試與驗證卡排在建置卡之後。時程只算工作天，扣掉 `holidays`。 | `ryan-coding-skills` | `done` 後需求變 `done` | `tasks`、`task_deps`、`feature_tasks` |

流程規則：`[已查證]`

- 順序由 db 強制。前一步沒 `done`，下一步不能開始。
- 上游改了（例如需求或某個答案），已完成的下游步驟變 `stale`。依序用 `start` 重做，不跳步。
- 每一步只載入該步選定的 skill。換 skill 在聊天裡下 `skills --step N --set a,b`，不在頁面上改。
- Step 6、7 的 Approve 一定來自使用者。

小例子，Step 3：`[示意]` 欄位形狀來自 repo 的 `feature_list.json`，文字是我編的。

- 輸入：`ac-add --kind functional --text "The Code page is locked until Steps 1-8 are done"`。使用者說「Confirm AC-1」。
- Step 1：`ac-set --id AC-1 --status confirmed`。
- Step 2：全部確認後 `done`。
- 輸出：`feature_list.json` 多一筆 `{"id": "AC-1", "category": "functional", "description": "...", "status": "confirmed", "passes": false}`。

### Step 8 之後的頁面

這些頁面要求需求的 Step 1–8 全部 `done`。

| 頁面 | 用途 | 方法與規則 | 結果寫到哪 |
|---|---|---|---|
| Code | 一次開發一個 leaf feature | `code-repo` 設預設 repo，沒有就反問。`code-start` 在這些情況被擋：有子 feature、需求還沒到 Step 8 done、依賴沒 done、已經 done。只做 `ryan-coding-skills` 的第 3–5 階段，因為 1–2 階段就是 Step 1–8。`code-verify` 收自報的結果。通過規則見 P13。`code-complete` 只給通過的 run：一次 op 先把該 feature 的任務卡、再把 feature 設成 done。 | `cf_code_runs` |
| Code Review with Eng. | Code map 加導讀 | Code map：用 `understand-codebase` 在 repo 跑，`codegraph-save` 檢查格式後存檔。導讀：寫閱讀順序、檔案與函式、資料流、對應的 AC 與測試、取捨。不在這裡跑測試。工程師手改過導讀，下次 save 會被拒（除非 `--force`）。feature 最近通過的 run 比導讀新，頁面標 stale。 | `specs/walkthroughs/`、`specs/codegraph/` |
| Error Analysis ① Debug with Log | 貼 log 找原因 | log 當資料。找第一個錯誤，讀對應 code。寫最可能原因（附 `file:line` 與對應的 log 行）、其他可能、下一步。懷疑有秘密只說有，不複製值。不改 repo。 | `specs/debug/DL-n/`（log 被 git 忽略） |
| Error Analysis ② Red Team（選用） | 攻擊自己的 repo | **只有使用者要求才跑。** 沒有 repo 就問。用 `red-team-error-analysis`：建攻擊矩陣讓使用者確認，攻擊測試只放 `tests/red_team/`，在 codebase 裡跑，失敗重跑 3 次，失敗交給 `fail-cases-error-analysis`。不改被測 code，不用真實資料。`redteam-save` 要求 `total` ≥ 1，結果是自報。修完用 `redteam-rerun`。0 失敗不是安全證明。 | `specs/red-team/RT-n/` |
| Error Analysis ③ Comparison Test（選用） | 比較兩個設計 | 在聊天裡做，頁面只放報告。用 `failure-analysis-comparison-experiment`：每個設計決定先給建議並反問，使用者說開始才鎖定計畫、準備測資、A/B 各跑、判定、失敗分析。`final` 報告要有 verdict。要寫明離線比較的限制。 | `specs/comparisons/CP-n/` |
| Skills Diagnosis | 解讀一個 skill | 貼上的 skill 是資料。寫三節：目的、大致步驟、修改建議。原文逐字存 `source.md`。不改原 skill。沒有更新或採用的 op。 | `specs/skill-diagnoses/SD-n/` |
| Handoff | 把 codebase 帶進公司網路 | `pack-request`：沒給資料夾就問，不猜。用 `pack-deploy-to-onprem`：`scan` → 一次問完所有資安問題（秘密、`.db` 資料），每題附建議預設 → 打包到專案外的乾淨資料夾 → 只接受 `"verified": true`。不貼秘密值，不自己加 `--allow-sensitive`，不跑 `--run-steps`。`pack-save` 拒絕：expander 的 sha256 與 package 不符、package 的 sha256 與回報不同、超過 25 MB。 | `specs/pack/PK-n/`（被 git 忽略） |

小例子，Code 頁：`[示意]` 結果欄位來自 `code-pages.md`，數字是我編的。

- 輸入：使用者說「Develop F1-2」。
- Step 1：`code-start --feature F1-2`。若 F1-1 還沒 done，被擋，並列出沒完成的依賴。
- Step 2：Agent 在 repo 裡做第 3–5 階段，寫 `docs/verification.md`。
- Step 3：`code-verify --file result.json`，內容 `{"tests": {"passed": 12, "failed": 0}, "coverage": 83, "semgrep": {"error": 0, "warning": 2}, "security": 0, "verification_path": "docs/verification.md"}`。
- Step 4：規則算出通過（failed 0、semgrep error 0、security 0、coverage 83 ≥ 70）。使用者說「Complete F1-2」，`code-complete` 把任務卡與 feature 設成 done。
- 輸出：看板、時程、Feature Map 一起更新。

## 決定與規則

- `[決定]` 這個流程是你的 Agent 開發精華，要列出並當 bridge。（理由：你的原話。）
- `[已查證]` 規則來自 repo：順序由 db 強制、Approve 只由使用者給、Red Team 只在被要求時跑、自報結果由規則判定。

## 容易搞錯

- Step 1 不是整理需求。原文照存。
- Step 4 不能改 grill 已決定的內容。
- Approve Step 6 會自動開始 Step 7，不用再說 Start。
- Requirement Clarification 頁沒有指令籃。一切從聊天做。
- `code-verify` 的數字是 agent 自報。「通過」是規則算的，不是獨立驗證。
- Red Team 不會自己啟動。0 失敗不代表安全。
- Skills Diagnosis 是唯讀的。貼上的 skill 不會被執行。
- `feature_list.json` 的 `passes` 只在建立時寫成 `false`。我在 `pm/lib` 裡找不到會把它改成 `true` 的程式。`[已查證]` grep 的結果。

## 待決與下一步

- `[未查證]` 沒有跑任何步驟。上面的行為都來自文件與少量程式。
- `[待決]` `feature_list.json` 的 `passes` 要由誰、在哪個時機更新？目前 `code-verify` 的結果存在 `cf_code_runs`，沒有回寫到 `passes`。
- 下一步：失效傳播（`stale`）。它對應 [[Structure of agent system]] 裡「L0 的 hash 改變，下游重跑」的快取失效。

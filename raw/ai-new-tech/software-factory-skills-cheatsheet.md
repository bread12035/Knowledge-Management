---
source_project: AI new tech & studies
source_file: claude/software-factory-skills-cheatsheet.md
title: Software Factory：有哪些 skill、各做什麼、怎麼一起工作
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: software-factory-skills-cheatsheet
aliases: [Software Factory skills 速查, skills 對照表, 開發流程 cheat sheet, pm-factory skills map, 流程總覽, 哪一步用哪個 skill]
date: 2026-12-15
sources: [Claude Code session「Software Factory 開發流程整理」, 2026-12-15, https://claude.ai/artifact/QehYtUDJtC5WpXEB5ZeAuG, https://github.com/bread12035/project-management-services-cowork-fast-deployment/commit/13c45d2]
related: [[coding-factory-flow-pattern]], [[pm-agent-design-pattern]], [[pm-agent-bridge-map-cheatsheet]], [[acceptance-criteria-concepts]], [[error-analysis-and-red-team-pattern]], [[eval-criteria-and-checkers-cheatsheet]]
---

# Software Factory：有哪些 skill、各做什麼、怎麼一起工作

目前狀態：repo commit `13c45d2`（`dev` 與 `main`）。這份是查詢用的速查表。每一步的細節在 [[coding-factory-flow-pattern]]。視覺版在 Artifact「Software Factory 開發流程」。

## 一句話版本

`pm-factory` 決定「現在是哪一步」。skill 負責那一步的內容。使用者在兩個閘門核准。檔案放內容，資料庫只記狀態。

## 為什麼需要它（why）

- 流程有 16 個已註冊 skill，加上 repo 內的 `pm-*` 驅動層。不查表，很難記得誰管哪一步。
- 兩個流程會交會：`pm-factory`（管步驟）和 `ryan-coding-skills`（管寫程式的五階段）。要知道交接點在哪。

## 它是什麼（what）

### A. 三種東西，不要混在一起

| 種類 | 是什麼 | 例子 |
|---|---|---|
| 已註冊 skill | 在你帳號裡的 skill，做某件事的方法 | `grill-me`、`ryan-coding-skills` |
| `pm-*` 驅動層 | repo 內建，不是已註冊 skill。管順序、資料庫、畫面 | `pm-factory`、`pm-view` |
| 內建指令 | Claude 自帶 | `/security-review` |

### B. 16 個已註冊 skill

| skill | 負責 | 在哪裡用 | 產出 |
|---|---|---|---|
| `grill-me` | 需求訪談：決策樹、每題附推薦答案、事實自己查 | Step 2 | `02-grill.md` |
| `set-acceptance-criteria` | 功能面與系統面驗收標準，最多 20 條 | Step 3；ryan 階段 1b | `feature_list.json` |
| `elephant-goldfish-doc-reviewer` | 全新 context、唯讀的 Goldfish 審文件 | Step 5 | `05-review.md` |
| `plan-system-design` | 設計原則：鎖、重送、單一真實來源、cache、排程 | Step 7；ryan 階段 2、5 | 架構與 Feature Map 的依據 |
| `diagram-design` | 畫架構圖 | Step 7 | `arch/diagrams/` |
| `flow-chart-drawing` | 格狀流程圖（可改選） | Step 7 | 流程圖 |
| `ryan-coding-skills` | 五階段：需求、設計、開發、測試、驗證 | Code 頁用階段 3–5 | 程式、`docs/verification.md` |
| `code-sanity-security-check` | 產生 unit test、跑 lint、安全檢查 | 階段 4（test）、階段 5（verify） | 測試檔、`verification.md` |
| `pr-diff-review` | PR job card：左右 diff 加白話說明 | code verify 通過後 | 一張 PR 卡片 |
| `understand-codebase` | 解析 Python codebase，畫 import 圖 | Code Review 頁 | `code-graph.json` |
| `red-team-error-analysis` | 上線前攻擊自己的程式（使用者要求才做） | Error Analysis | 報告、失敗案例 |
| `fail-cases-error-analysis` | 對失敗案例做 error analysis | 紅軍之後 | 失敗分類、建議 |
| `failure-analysis-comparison-experiment` | 比較兩個設計方案（A/B） | Error Analysis（選用） | 比較報告 |
| `pack-deploy-to-onprem` | 攤平成單一 md，到內網展開部署 | Handoff 頁 | 打包檔 |
| `wait-what` | 看不懂時，用更白話重講 | 任何時候 | — |
| `wait-why` | 不懂目的時，回到目的層重建 | 任何時候 | — |

repo 的 `arch/skills/` 放了其中 12 個的完整副本（不含 `failure-analysis-comparison-experiment`、`pack-deploy-to-onprem`、`wait-what`、`wait-why`）。`[已查證]`

## 怎麼運作（how）

### 流程總覽：哪一步用誰

| 步驟 | 用什麼 | 誰核准 |
|---|---|---|
| Step 1 需求 | 無 skill，原文照存 | — |
| Step 2 Grill | `grill-me` | — |
| Step 3 驗收標準 | `set-acceptance-criteria` | 使用者逐條認可 |
| Step 4 Spec | 無 skill，只用 spec template | — |
| Step 5 Doc Review | `elephant-goldfish-doc-reviewer`（卡住時 `wait-what`／`wait-why`） | 使用者決定採納或駁回 |
| Step 6 Final Spec | 無 skill，同一份模板 | ★ 閘門 ①：Approve Final Spec |
| Step 7 架構 + Feature Map | `plan-system-design` + `diagram-design` | ★ 閘門 ②：Approve design |
| Step 8 Job Cards | 無 skill，照 `step-protocol.md` | — |
| Code 頁 | `ryan-coding-skills` 階段 3–5 → `code-verify` → `/pr-diff-review` | 使用者批准 PR |
| 選用頁 | `understand-codebase`、紅軍、比較、Handoff | 紅軍只在被要求時 |

### 控制怎麼流動（Step 1 → 3）

1. `pm-factory` 回 `agent_todo`，裡面有 `load_skills`：這一步只載入這幾個 skill。
2. 你和 skill 一起做這一步，結果用 `factory.py` 存進檔案與資料庫。
3. 資料庫強制順序：前一步沒 `done`，下一步不能開始。上游被改，下游變 `stale`。

### 檔案怎麼交接

| 檔案 | 誰寫 | 誰讀 |
|---|---|---|
| `01`–`06` 步驟文件 | 各步 | 下一步 |
| `feature_list.json` | Step 3 | Step 4、7、8；code-start 複製到 repo |
| `docs/plan.md` | code-start 的 todo：由 Final Spec 轉成（章節相同，加 `## 設計`） | ryan 階段 3–5、`code-sanity-security-check` |
| `docs/feature_list.json` | 同上，複製過去 | 階段 4：只改 `passes` |
| `docs/verification.md` | 階段 4、5 | `code-verify`、PR 卡片 |

### 階段 4、階段 5、code verify 的差別

| | 階段 4 測試 | 階段 5 驗證 | code verify |
|---|---|---|---|
| 問 | 程式行為對不對 | 能不能安全部署 | 數字達標沒 |
| 做 | 需求清單、unit test、改壞確認會失敗、更新 `passes` | 讀 `deploy/`、部署一致性、Ruff、`pip-audit`、`/security-review` | agent 自報 JSON，pm 套規則 |
| 通過條件 | — | — | tests failed = 0、lint errors = 0、semgrep errors = 0、security blockers = 0、coverage ≥ 70（有報時） |

### 小例子：新需求 R-2

- 輸入：貼需求。Step 1 存原文。
- Step 3 輸出：`F01`「報表含預測欄位」，`checker: code`，`steps` 三行。
- Step 6 輸出：`06-final-spec.md`，章節是狀態、目標、範圍…。你說 Approve。
- Code 頁：`code-start F1-1` → 寫 `docs/plan.md` → 階段 3–5 → `code-verify` 通過 → `/pr-diff-review` 出卡 → 你批准。

## 決定與規則

- `[決定]` Step 4、6、8 不引用任何 skill。Step 4、6 只用 spec template，章節對齊 `plan.md`。模板放 `pm/config.json` 的 `factory.spec_template`，沒有就用內建英文版。（理由：`ryan-coding-skills` 在這三步沒有流程，實際做法在 `step-protocol.md`。）
- `[決定]` 驗收標準以 `set-acceptance-criteria` 的格式為主：id `F01`／`S01`，欄位 `steps`、`checker`、`rubric`、`from`。缺欄位時 Step 3 `done` 被擋。
- `[決定]` PR 卡片只在 code verify 通過後才出，用 `/pr-diff-review`。階段 3 結束時不出卡。
- `[決定]` `code-verify` 多一個 `lint` 欄位（工具、error、warning）。
- `[決定]` 流程用到的已註冊 skill 放進 repo 的 `arch/skills/`，不再是 stub，也不寫 Cowork。
- `[決定]` 這次的修改直接更新 `dev` 與 `main`（平常是 feature → dev → main）。
- `[已查證]` repo 測試 60/60 通過（我在這個 session 跑過）。`dev`、`main` 都在 `13c45d2`。

## 容易搞錯

- 「code verify」有兩個意思：ryan 的階段 4、5（做檢查），和 pm 的門檻（看數字）。放行看的是後者。
- `code-verify` 的數字是 agent 自報，pm 不重跑。通過是規則算的，不是獨立驗證。
- `ryan-coding-skills` 的階段 1–2 被 Step 1–8 取代。Code 頁只做階段 3–5。
- `plan.md` 的標題是中文（`## 狀態`）。repo 要求英文，所以中文模板放在設定檔。
- R-1 是舊資料：`AC-n` 條目沒有 `steps`、`checker`，`feature_list.json` 是舊格式。
- `wait-what`、`wait-why` 是你用來釐清回答的 skill，不是流程的一步。

## 待決與下一步

- `[待決]` `ryan-coding-skills` 與 `pr-diff-review` 的修改卡，需要你按儲存。沒儲存前，已註冊版仍在階段 3 出卡。
- `[待決]` R-1 要不要重跑 Step 3，統一成新格式。
- `[待決]` pm 這邊的 `feature_list.json` 的 `passes` 由誰更新。舊 note 查過沒有程式會改成 `true`，這次沒有重查。`[未查證]`
- `[建議]` 對照企業 SDLC，值得補的 4 項：驗證結果實跑留證據、需求層級的整合測試與驗收簽核、變更管理（Change Request）、上線與維運檢查表。我建議先做前兩項。你還沒選。次要 3 項：設計階段先做風險盤點、追溯矩陣、AI 功能接評估關卡。
- 下一步：學「驗證結果實跑留證據」，也就是怎麼讓 `code-verify` 不再只靠自報。

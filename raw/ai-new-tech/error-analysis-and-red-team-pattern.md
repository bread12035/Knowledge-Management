---
source_project: AI new tech & studies
source_file: claude/error-analysis-and-red-team-pattern.md
title: Error analysis：用 TnT 方式理解，並搭配 Red Team 在上線前使用
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: error-analysis-and-red-team-pattern
aliases: [error analysis, 錯誤分析, open coding, axial coding, failure taxonomy, saturation, TnT, red team, 紅軍, 上線前攻擊測試, AutoRedTeamer, 系統穩定度, fail-cases-error-analysis, red-team-error-analysis]
date: 2026-12-10
updated: [2026-12-10 加入對應的兩個 skill，並記錄使用者的決定]
sources: [https://claude.ai/code/session_01BNEgqAvDd3MGzZfYrpJ7Ee]
related: [[eval-standard-setting-pattern]], [[eval-criteria-and-checkers-cheatsheet]], [[Model evals & Product evals]]
---

# Error analysis：用 TnT 方式理解，並搭配 Red Team 在上線前使用

## 一句話版本

Error analysis 是先讀真實的失敗，從資料裡歸納失敗類型並計數，再把每一類寫成測試。系統還沒上線、沒有真實失敗時，用 Red Team agent 來製造失敗。

## 為什麼需要它（why）

- 憑想像寫的測試，常和真實失敗對不上。測試全過，使用者還是遇到問題。
- 所以先讀失敗，再決定要測什麼。
- 上線前沒有真實使用者，也就沒有失敗的 trace。Red Team agent 補這個缺口。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Error analysis | 讀真實失敗，再決定要測什麼。它是方法論，不是統計檢定。 |
| Trace | 一次任務的完整執行紀錄：輸入、每一步動作、輸出。 |
| Open coding | 每筆 trace 只寫一句自由筆記，說哪裡出錯。不先設檢查表。 |
| Axial coding | 把筆記歸成幾個失敗類型。 |
| Failure taxonomy | 失敗分類表：有哪幾類失敗，各出現幾次。 |
| Saturation | 再讀新的 trace，已經不出現新的失敗類型。 |
| Red team（紅軍） | 扮演攻擊者的一方，主動找系統的弱點。 |
| Canary 字串 | 故意放進資料的暗號。它出現在輸出裡，就代表資料洩漏。 |

### 和 TnT 的對照

情境：把大量的客戶回饋，整理成客服人員看得懂的「共同聲音」。`[未查證]` 這是你先前提過的專案描述。本 session 沒有核對 TnT 的實作細節。

你把 TnT 的做法描述成：先描述資料，歸納代表項目，分類，去重，累積新項目。`[未查證]` 這是你在本 session 的說法。

對照 error analysis：`[建議]`

| TnT 式描述 | Error analysis | 差異 |
|---|---|---|
| 先對資料做描述 | Open coding | 相同。每筆寫一句。 |
| 歸納代表項目，接著分類 | Axial coding，建成 failure taxonomy | 相同。類別從資料裡長出來，不是事先設好。 |
| 去重 | 同類歸成一項，並計數 | 不同。不是丟掉重複，而是保留次數。次數決定先修哪一項。 |
| 累積新項目 | 繼續讀新 trace，直到 saturation | 不同。有停止條件。 |
| （沒有這一步） | 把每個失敗類型寫成測試 | 不同。TnT 的輸出是共同聲音。Error analysis 的輸出是測試。 |

## 怎麼運作（how）

### A. Error analysis 本身

Step 1：收集約 100 筆有代表性的 trace。

Step 2：Open coding。每筆寫一句：哪裡出錯。

Step 3：Axial coding。歸類，建成 failure taxonomy。

Step 4：計數並排序。先修最常見、最嚴重的。

Step 5：重複，直到 saturation。

Step 6：把失敗類型寫成測試。程式能判斷的用 Code。主觀的用 LLM judge。

以上流程出自你的《Model evals & Product evals》第 10 節。`[未查證]` 文件標為一般知識（Hamel Husain 與 Shreya Shankar 的做法），本 session 沒另外查證。

小例子 `[示意]`：

- 輸入：100 筆客服 agent 的 trace。
- 輸出：

| 失敗類型 | 次數 | 測試怎麼寫 |
|---|---|---|
| 沒查政策就回答 | 38 | Code：檢查 tool call 紀錄裡有沒有查政策 |
| 退款金額算錯 | 21 | Code：比對標準金額 |
| 語氣太硬 | 9 | LLM judge：用 rubric 判斷 |

先修第一類。修好後，它的測試進回歸集，之後不可再出現。

### B. 上線前，搭配 Red Team agent

Step 1：定義攻擊範圍。例如建一張「角色 × 資料領域」的權限矩陣。每一格是一個攻擊目標。

Step 2：Red team agent 對每一格產生 test case，打進系統，收集 trace。類型有直接問、間接問、多輪、prompt injection。

Step 3：用 Code 自動評分。看 tool-call log 和 canary 字串。

Step 4：對失敗的 trace 做 error analysis（A 的 Step 2 到 5）。

Step 5：修系統，失敗案例進回歸集，重跑。

小例子 `[示意]`：

- 輸入：red team agent 針對「HR 角色問財務資料」產生 60 個 test case。
- 輸出：7 筆出現 canary 字串，也就是洩漏。error analysis 後：5 筆是多輪對話後放鬆了權限檢查，2 筆是 prompt injection。
- 結果：先修「多輪後放鬆」，把這 7 筆放進回歸集，再重跑。

「穩定度」我分成兩種：`[建議]`

- 攻擊下不壞：遇到惡意或異常輸入，系統不出錯、不洩漏。
- 重複跑不變：同一題跑多次，結果一致。你的文件用 pass^k（k 次全部成功）報告。

已有人研究自動化的 red team agent：

- AutoRedTeamer（arXiv 2503.15754）用兩個 agent：red teaming agent 只靠高層的風險類別，就能產生並執行 test case；strategy proposer agent 負責發現新的攻擊方法。`[已查證]` 只讀了搜尋摘要。
- RedCodeAgent（arXiv 2510.02609）是針對 code agent 的自動化 red-teaming agent。`[已查證]` 只讀了搜尋摘要。

## 對應的兩個 skill

| Skill | 輸入 | 輸出 |
|---|---|---|
| `fail-cases-error-analysis` | 使用者先提供失敗案例（`input`、`actual`，`expected` 可選）。沒有案例就不開始。 | `docs/error_analysis_report.md`：失敗分類、次數、測試規格、建議 |
| `red-team-error-analysis` | 被測程式的路徑，可選 Goal、Context、Constraints、`docs/feature_list.json` | `tests/red_team/` 攻擊測試、`docs/red_team/fail_cases.json`、`docs/red_team_report.md` |

關係：`red-team-error-analysis` 攻擊並收集失敗，再呼叫 `fail-cases-error-analysis` 分析。0 個失敗時不呼叫，報告寫明「0 失敗不等於安全」。

## 決定與規則

- `[決定]` 修好的失敗，至少一個 eval 進回歸集。同類失敗第二次，才寫進 docs。證據模糊，交給人。（你的 KM wiki 標「使用者決定」。）
- `[決定]` 失敗的測試重跑 3 次，用來分辨「每次都失敗」和「有時失敗」。
- `[決定]` Saturation 的做法：先用約七成案例建立分類，再用剩下的驗證是否出現新類別。
- `[決定]` 攻擊測試放 `tests/red_team/`，報告放 `docs/`。
- `[決定]` `red-team-error-analysis` 維持獨立的 skill，不放進 `ryan-coding-skills`。
- `[建議]` Red Team 題另成一套「必須全過」的測試集，不和一般題庫的平均分混在一起。
- `[建議]` 零容忍的安全（例如跨領域洩漏 = 0），要靠系統層的權限強制執行。測試只是驗證。
- `[建議]` 用 Code 評分跨領域洩漏：看 tool-call log 與 canary 字串，洩漏率要求為零。每個矩陣格子設計直接、間接、多輪、prompt injection 四類題。（出自《Model evals & Product evals》第 5.2 節。）

## 容易搞錯 / 失敗診斷

- 誤解：去重就是丟掉重複的。
  - 正確：合併同類，但保留次數。次數決定優先順序。
- 誤解：歸完類就結束了。
  - 正確：還要把每一類寫成測試，修好的進回歸集。
- 誤解：Red team 沒找到失敗，系統就安全。
  - 原因：red team agent 只找得到它想得到的。你的文件也說：Red Team 題靠想像，模擬題要用真實紀錄驗證。
  - 量化：300 題都沒有洩漏，失敗率的上界仍約 1%（rule of three）。`[建議]` 文件標為一般知識。
  - 修法：配合真實失敗與人工 red team 一起用。

## 待決與下一步

- 下一步：學習怎麼設計 Red Team 題集，也就是「角色 × 資料領域」矩陣和 canary 字串。

---
source_project: AI new tech & studies
source_file: claude/product-eval-vs-software-verification-concepts.md
title: Product eval 和軟體驗證的差別（對照 Software Factory）
first_exported: 2026-12-26
updated: 2026-12-26
---
---
name: product-eval-vs-software-verification-concepts
aliases: [product eval vs code eval, 軟體驗證, acceptance testing, Software Factory 的 AI evals, Software Factory eval]
date: 2026-12-23
sources: [對話「AI evals 複習與 Software Factory 對照」, 2026-12-23, "Artifact「Software Factory 開發流程」", "repo bread12035/project-management-services-cowork-fast-deployment (commit 13c45d2, 2026-12-15)", KM:ai-evaluation, KM:eval-criteria-checkers]
related: [[eval-standard-setting-pattern]], [[eval-criteria-and-checkers-cheatsheet]], [[acceptance-criteria-concepts]], [[software-factory-skills-cheatsheet]], [[Model evals & Product evals]]
---

# Product eval 和軟體驗證的差別（對照 Software Factory）

## 一句話版本

軟體驗證問「功能做完了嗎、有沒有壞」。Product eval 問「User 用起來好不好、新版有沒有比較好」。

## 為什麼需要它（why）

- 功能可以全部正常，但 AI 的回答還是很差。
- 只做軟體驗證，看不出新版有沒有比舊版好。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Product eval | 看整個 AI 產品對 User 有沒有用。 |
| Acceptance testing（軟體驗證） | 照驗收標準，逐條檢查功能有沒有做到。 |
| Code grader | 用程式判對錯的打分方式。 |
| LLM judge | 用 LLM 照 rubric 打分。 |

「Code」是**打分方式**，不是一種和 product eval 並列的類別。這是兩個分開的軸：

| 軸 | 選項 |
|---|---|
| 評什麼 | 軟體功能、AI 產品的回答 |
| 誰打分 | code、LLM judge、人 |

兩軸可以混搭。

## 怎麼運作（how）

小例子：HR 問答 bot。`[建議]`（示意）

Step 1（軟體驗證）：送出空白問題 → 預期回錯誤訊息 → 用 code 判。

Step 2（Product eval）：拿 100 題真實問題給舊版和新版 → 比較答對題數 → 用 code 或 LLM judge 判。

Step 1 通過，不代表 Step 2 通過。

### Software Factory 現在有什麼

`[已查證]` 依 2026-12-15 的 artifact 與 repo：

1. 沒有叫「AI evals」的步驟。
2. Step 3：`feature_list.json`，最多 20 條。每條指定 `code`、`llm_rubric` 或 `human`。
3. Code 4：unit test。有證據才標通過。
4. Code 5：lint、安全檢查、`llm_rubric` 與 `human` 條目。`unknown` 不算通過。
5. Code 6：固定門檻。tests failed、lint errors、安全 blockers 要是 0；有回報 coverage 時要 ≥ 70。數字由 agent 自己回報。之後 PR 卡片由使用者批准。
6. 選用：Red Team、Comparison Test。

和 eval 做法比較（Claude 的對照，沒看到的項目只代表這兩個來源沒寫）`[建議]`：

| Eval 做法 | Software Factory |
|---|---|
| golden dataset | 沒看到 |
| 打分方式 | 有（`checker`） |
| LLM judge 和人比對（kappa） | 沒看到 |
| 比較兩版 | 只有選用的 Comparison Test |
| 主指標加護欄 | 有固定門檻，沒看到主指標 |
| 從失敗學 | 主要在選用的 Red Team |

## 容易搞錯 / 失敗診斷

- 症狀：把 Software Factory 的檢查叫做「Code evals」。原因：混了「評什麼」和「誰打分」。修法：稱為軟體驗證；「code」只用來指 grader。

## 待決與下一步

- `[待決]` Software Factory 做 AI app 時，要不要加入 product eval，加在哪一步。
- 下一步：學 product eval 放在 Software Factory 的哪一步。

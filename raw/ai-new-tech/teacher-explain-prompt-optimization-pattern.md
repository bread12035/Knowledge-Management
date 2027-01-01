---
source_project: AI new tech & studies
source_file: claude/teacher-explain-prompt-optimization-pattern.md
title: 範例解釋法：用「帶範例的老師」改進 prompt
first_exported: 2027-01-02
updated: 2027-01-02
---
---
name: teacher-explain-prompt-optimization-pattern
aliases: [範例解釋法, 老師解釋法, teacher explanation prompt optimization, prompt 版 SDFT, instruction induction]
date: 2026-12-31
sources: ["SDFT 與 prompt 改進對話, 2026-12-31"]
related: [[meta-harness-vs-harness2-comparison]] [[regression-tasks-vs-test-set-concepts]] [[ai-evals-error-analysis-concepts]]
---

# 範例解釋法：用「帶範例的老師」改進 prompt

## 一句話版本
模型看範例答對後解釋原因。從多個解釋整理通用規則，寫進 prompt。模型權重不動。

## 為什麼需要它（why）
- 範例不能無限放進 prompt。
- 通用規則比一堆範例短，也可能適用到新題。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Prompt optimization | 改 prompt 來提升答案品質，不改權重 |
| 老師 | 現有 prompt 加正確範例 |
| 學生 | 只有 prompt，沒有範例 |
| Held-out set | 調整時完全不看的題目 |
| SDFT | Self-Distillation Fine-Tuning。用帶示範的模型當老師，更新學生的權重 |

## 怎麼運作（how）
- Step 1：範例加 prompt，老師回答。先確認答案正確。
- Step 2：老師解釋為什麼這樣答。
- Step 3：從多個解釋整理通用規則。
- Step 4：拿掉範例，只用新 prompt 跑。
- Step 5：新題分數變好，舊題沒變差，才留下規則。
- Step 6：換不同範例重複。定期合併、刪除規則，刪完重測。

小例子：
- 解釋（輸入）：「我先給天數，因為使用者問的是數字。」
- 規則（輸出）：「問數量時，先回答數字。」
- 測試：換成加班費、病假的問題。有效才留。

## 決定與規則
- `[決定]` 把這個方法記下來，並加進 skill `agent-harness-training-meta-square`，一開始先解釋、再問要不要用。
- `[建議]` 老師看的範例不能是要測的那一題。否則只是照抄。
- `[建議]` 每修好一個失敗，就加進舊題組。
- `[建議]` 另留一組 held-out set，偶爾驗收。

## 容易搞錯 / 失敗診斷
| 症狀 | 原因 | 修法 |
|---|---|---|
| 解釋合理，但新題沒變好 | 解釋可能是事後編的 | 解釋只當假設，用重跑當證據 |
| prompt 越來越長，規則衝突 | 只加不刪 | 合併、刪除後重測 |
| 舊題都過，實際卻退步 | 舊題沒測到，或過度貼合舊題 | 補失敗案例，看 held-out set |
| 加範例後仍答錯 | 多半缺資料、缺工具或能力不夠 | 停止改措辭，改查資料或工具 |

- 「能持續變好」不保證。分數會遇到上限。
- 和 SDFT 不同：SDFT 比每個 token 的機率、改權重，過程不寫任何指令。`[已查證]` https://arxiv.org/html/2601.19897
- 和「發現問題再改」差別不大。差在用老師的好答案來找差距。

## 待決與下一步
- `[待決]` 要用多少範例、多少舊題與 held-out 題。
- `[未查證]` 本方法在內部系統的效果，還沒實測。
- 下一步：GEPA。它讓模型讀執行紀錄、用文字檢討、再提出並測試 prompt 修改。`[已查證]`（只核對摘要）https://arxiv.org/abs/2507.19457

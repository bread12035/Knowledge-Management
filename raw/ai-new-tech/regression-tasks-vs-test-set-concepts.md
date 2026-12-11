---
source_project: AI new tech & studies
source_file: claude/regression-tasks-vs-test-set-concepts.md
title: 修復題、回歸題、護欄與 test set
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: regression-tasks-vs-test-set-concepts
aliases: [修復題, 回歸題, fix tasks, regression tasks, regression slice, guardrail 與回歸題, held-out test 與回歸題]
date: 2026-12-11
sources: [https://claude.ai/code/session_01BNEgq9TXUiTiDBPNFHeBCD]
related: [[meta-harness-vs-harness2-comparison]], [[Paired test 概念與範例指南]], [[Model evals & Product evals]], [[agent evaluation: Harness 2 & AB test 指南]]
---

# 修復題、回歸題、護欄與 test set

## 一句話版本

修復題看「有沒有修好」。回歸題看「有沒有弄壞」。護欄指標看「指標有沒有超線」。Test set 最後估計沒看過的題目的表現。

## 為什麼需要它（why）

改一個地方，可能修好一題，卻弄壞另一題。評估改動時，要同時看這兩邊。

## 它是什麼（what）

| 名詞 | 單位 | 問題 |
|---|---|---|
| Fix tasks（修復題） | 題目 | 這個改動想修好的題目，有沒有變好？ |
| Regression tasks（回歸題） | 題目 | 本來會過的題目，還會過嗎？ |
| Guardrail metrics（護欄指標） | 指標 | 成本、延遲、幻覺率有沒有超過門檻？ |
| Test set | 一整份題目 | 沒看過的題目，整體表現如何？ |
| Harness guardrail | 程式規則 | 執行時，擋住或修正壞輸出 |

注意：「guardrail」有三種意思，名字一樣，用途不同。

- Harness² 的 `guardrails.md`：agent 內部的規則。
- A/B 的護欄指標：評估用的指標。
- Meta-Harness 裡的 `deliverable_landing_gate` 這類程式：執行期的規則。

兩個關係：回歸題和護欄指標都在說「不能變差」。你的《Model evals & Product evals》把回歸題列為一種護欄。Harness guardrail 是被改出來的東西。回歸題與護欄指標是用來確認它沒有造成傷害。

定義的來源：上表的定義是常見的用法。文章沒有逐字定義 regression slice。`[未查證]`

## 怎麼運作（how）

- Step 1：提案者寫 `pending_eval.json`，記下假設、改了什麼、修復題、回歸題和證據。`[已查證]`
- Step 2：把候選放到兩組題目上跑。
- Step 3：修復題要升，回歸題要持平。之後再比較總分。

小例子（`deliverable_reassembly_gate`，live A/B）：

- 輸入：舊 harness 和新候選，各跑修復題與回歸題。
- 輸出：修復題 0.801 → 0.914。回歸題 0.810 → 0.805，文章稱為持平。
- 解讀：修好了問題，沒有明顯的副作用。`[已查證]`

**回歸題 vs test set：**

| | 回歸題 | Test set |
|---|---|---|
| 用途 | 擋住副作用，決定採用這個改動 | 最後估計沒看過的題目的表現 |
| 何時用 | 每個候選都跑 | 搜尋結束後 |
| 可以拿來做決定嗎 | 可以 | 不可以 |

為什麼分開：dev set 被反覆用來挑選，分數會偏樂觀。這篇文章：dev 63.1% → 83.3%（+20.2），test 63.4% → 80.1%（+16.7）。部分差距可能來自挑選。但文章說 test 刻意包含最難的題，所以不能全部歸因於過度擬合。`[已查證]`

## 怎麼判斷「持平」：paired test 與 power analysis

完整說明見《Paired test 概念與範例指南》。這裡只記這次新增的驗算。

小例子（20 題回歸題，McNemar exact test）：

- b = 2（舊過新沒過），c = 1：p = 1.0。分不出是變差還是雜訊。
- b = 1，c = 9：p ≈ 0.021。不太可能只是雜訊。`[已查證]` 已用程式驗算。

題數（顯著水準 0.05，power 80%，公式近似）：

| δ（想看出的差異） | ψ（結果不同的比例） | 題數 |
|---|---|---|
| 0.20 | 0.20 | 約 37 |
| 0.10 | 0.10 | 約 76 |
| 0.10 | 0.20 | 約 155 |
| 0.10 | 0.40 | 約 312 |
| 0.05 | 0.20 | 約 626 |

`[已查證]` 已用程式驗算。

套到文章的 24 題 dev set：我用模擬驗算，如果真的多過 10% 的題目（ψ = 0.2），24 題只有約 6% 的機會看出來。155 題的實際檢定力約 75%，不是 80%，所以公式的結果是最低值。`[已查證]`

限制：文章的分數是每題多條準則的通過率，不是每題單純對或錯。這個公式只能當粗略的參考。`[建議]`

## 容易搞錯

- 回歸題 vs 護欄指標：單位不同。回歸題看題目，護欄指標看指標。兩者可以重疊：把「回歸題平均分不得低於 X」設成一個護欄指標。
- 定義在不同文件間略有不同。你的《Model evals & Product evals》把回歸題寫成「已修好的 bug 題集」。這裡是「本來會過的題」。使用時先寫清楚是哪一種。
- p 值不顯著，不等於沒變差。題目太少時，小的退步測不出來。

## 待決與下一步

- `[未查證]` 回歸題取自 dev 還是其他題目。文章沒有明說。依 held-out 的意思，test 題不會在搜尋中拿來做決定。
- `[待決]` 內部系統題目少時，要怎麼評估。
- `[建議]` 樣本少時用「不得低於」的門檻，不要只看顯著。見《Model evals & Product evals》第 8.2 節的非劣性做法。
- 下一步：題數不夠時，怎麼用門檻加失敗案例累積。

## 來源

- [Don't Train the Model, Evolve the Harness（HF Space）](https://joelniklaus-harness-optimization.hf.space/)
- 本 session 內的程式驗算（McNemar exact test、題數公式、模擬檢定力）

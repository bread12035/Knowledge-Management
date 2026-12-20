---
raw: raw/ai-new-tech/regression-tasks-vs-test-set-concepts.md
raw_sha256: 8d6473bcecb76d16ce503cc800fb3c14fc532c90f46076cd83b2d3c6a16df084
source: ai-new-tech
title: 修復題、回歸題、護欄與 test set
generated: 2026-12-20
---
# 修復題、回歸題、護欄與 test set（note）

## 一句話
評估一個改動時同時看兩邊：修復題看有沒有修好、回歸題看有沒有弄壞、護欄指標看有沒有超線；test set 只在搜尋結束後估計沒看過的題目的表現，不拿來做決定。

## 主張
原文證據標記對應：`[已查證]` 指文章內容 → {原文}；`[已查證]` 指 session 內程式驗算 → {討論結論}（已驗算）；`[未查證]`、`[建議]` → {我的判斷}；無標記 → {討論結論}。原文沒有標為使用者決定的內容。

### §為什麼需要它
- 一個改動可能修好一題卻弄壞另一題，所以評估改動要同時看修好與弄壞兩邊 {討論結論} (§why)

### §它是什麼
- Fix tasks（修復題）以題目為單位，問「這個改動想修好的題目有沒有變好」{討論結論} (§what)
- Regression tasks（回歸題）以題目為單位，問「本來會過的題目還會過嗎」{討論結論} (§what)
- Guardrail metrics（護欄指標）以指標為單位，問成本、延遲、幻覺率有沒有超過門檻 {討論結論} (§what)
- Test set 是一整份題目，估計沒看過的題目的整體表現 {討論結論} (§what)
- 「guardrail」有三種同名不同義的用法：Harness² 的 `guardrails.md`（agent 內部規則）、A/B 的護欄指標（評估用指標）、Meta-Harness 的 `deliverable_landing_gate` 這類程式（執行期擋住或修正壞輸出的規則）{討論結論} (§what)
- 回歸題與護欄指標都在說「不能變差」；《Model evals & Product evals》把回歸題列為一種護欄 {討論結論} (§what)
- Harness guardrail 是被改出來的東西，回歸題與護欄指標是用來確認它沒造成傷害的評估工具 {討論結論} (§what)
- 上述定義是常見用法；文章沒有逐字定義 regression slice {我的判斷} (§what)

### §怎麼運作
- 提案者寫 `pending_eval.json`，記下假設、改了什麼、修復題、回歸題與證據 {原文} (§how Step 1)
- 候選版本放到修復題與回歸題兩組上跑；判準是修復題要升、回歸題要持平，之後才比較總分 {討論結論} (§how Step 2–3)
- `deliverable_reassembly_gate` live A/B：修復題 0.801 → 0.914，回歸題 0.810 → 0.805，文章稱為持平，解讀為修好問題且沒有明顯副作用 {原文} (§how)
- 回歸題每個候選都跑、用來擋副作用並決定是否採用；test set 在搜尋結束後才跑、只估計表現，不可拿來做決定 {討論結論} (§how 回歸題 vs test set)
- dev set 被反覆用來挑選，分數會偏樂觀；文章中 dev 63.1% → 83.3%（+20.2），test 63.4% → 80.1%（+16.7）{原文} (§how)
- dev 與 test 的差距部分可能來自挑選，但文章說 test 刻意包含最難的題，不能全部歸因於過度擬合 {原文} (§how)

### §怎麼判斷「持平」：paired test 與 power analysis
- 20 題回歸題用 McNemar exact test：b = 2（舊過新沒過）、c = 1 時 p = 1.0，分不出變差還是雜訊 {討論結論}（已驗算）(§持平)
- 同樣 20 題，b = 1、c = 9 時 p ≈ 0.021，不太可能只是雜訊 {討論結論}（已驗算）(§持平)
- 顯著水準 0.05、power 80% 的近似題數：δ = 0.20、ψ = 0.20 約 37 題；δ = 0.10、ψ = 0.10 約 76 題；δ = 0.10、ψ = 0.20 約 155 題；δ = 0.10、ψ = 0.40 約 312 題；δ = 0.05、ψ = 0.20 約 626 題 {討論結論}（已驗算）(§持平)
- 模擬驗算：文章的 24 題 dev set 在真實多過 10% 題目（ψ = 0.2）時，只有約 6% 的機會看出差異 {討論結論}（已驗算）(§持平)
- 155 題的模擬檢定力約 75% 而非 80%，所以公式算出的題數是最低值 {討論結論}（已驗算）(§持平)
- 文章的分數是每題多條準則的通過率，不是單純對錯，這個題數公式只能當粗略參考 {我的判斷} (§持平)

### §容易搞錯
- 回歸題看題目、護欄指標看指標，單位不同；兩者可重疊，例如把「回歸題平均分不得低於 X」設成一個護欄指標 {討論結論} (§容易搞錯)
- 回歸題的定義在不同文件間不同：《Model evals & Product evals》寫成「已修好的 bug 題集」，本文是「本來會過的題」；使用時要先寫清楚是哪一種 {討論結論} (§容易搞錯)
- p 值不顯著不等於沒變差；題目太少時，小的退步測不出來 {討論結論} (§容易搞錯)

### §待決與下一步
- 回歸題取自 dev 還是其他題目，文章沒有明說；依 held-out 的意思，test 題不會在搜尋中拿來做決定 {我的判斷} (§待決)
- 內部系統題目少時要怎麼評估，仍待決 {討論結論} (§待決)
- 樣本少時用「不得低於」的非劣性門檻，不要只看顯著（見《Model evals & Product evals》§8.2）{我的判斷} (§待決)
- 下一步：題數不夠時，用門檻加失敗案例累積來評估 {討論結論} (§待決)

## 變更
- （首次產生）

## 候選連結
- [[paired-test]]：McNemar exact test、ψ 與所需題數（本文只補驗算）
- [[primary-guardrail-gate]]：主指標加「不能變差」護欄指標；回歸題可作為其中一個護欄
- [[golden-dataset]]：dev 與 held-out 分開、test 不拿來做決定
- [[harness2]]：`guardrails.md` 這種 guardrail 用法
- [[ai-evaluation]]：離線題庫擋壞版本的主題總覽
- [[error-analysis-loop]]：失敗回填回歸集；題數不夠時用失敗案例累積
- [[bootstrap-confidence-interval]]：小題庫下估計分數晃動的另一種做法
- [[golden-dataset-x-golden-regression-gate]]：AI 回歸題 ↔ 系統設計 golden regression gate 的既有 bridge
- system-design 對應概念：[[golden-regression-gate]]（改規則前先跑固定案例、結果變了就擋）；回歸測試（regression test）與 CI gate；非劣性門檻 ↔ SLO 式的「不得低於」閾值
- 可能的新頁：Meta-Harness（`deliverable_landing_gate`、`pending_eval.json`）、guardrail 三種意思的辨析

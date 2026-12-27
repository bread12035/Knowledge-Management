---
raw: raw/ai-new-tech/paired-test-flow-pattern.md
raw_sha256: 83e8372bf0c93e1bbc7fedc39d0048dec138aedfc21d7d99fc5f9b3ce2ca788c
source: ai-new-tech
title: Paired test 分階段流程（格狀流程圖）
generated: 2026-12-27
---
# Paired test 分階段流程（格狀流程圖）（note）

## 一句話
Paired test 的完整流程是：事先寫規則 → 準備題庫 → 校準 judge → 分段測試 → 配對執行 → 主檢定（只看 b 與 c）→ 護欄 → 讀不一致題並回填題庫，形成一個迴圈。

## 主張
原文證據標記對應：原文多數段落無標記 → {討論結論}；原文 §1 說方塊名稱、環境、負責人是示意，因此格狀表中的方塊與負責人 → {示意}；§4 小例子的輸入數字 → {示意}，其中 `[已查證]`（session 內用 scipy 驗算 p 值）→ {討論結論}（已驗算）；§5 元件說明的比喻 → {示意}；§7 `[待決]`（要與負責人確認）→ {OPTIONAL}；`[未查證]` → {我的判斷}。原文沒有標為使用者決定的內容。

### §1 背景
- 這份是 11 頁投影片的文字版；統計概念細節在另一份文件 paired-test-statistic-concepts-cheatsheet，這裡不重複 {討論結論} (§1)
- 流程圖中的方塊名稱、環境、負責人是示意，不是實際系統規格 {討論結論} (§1)

### §2 流程
- 流程順序：Step 0 事先寫規則 → Step 1 準備題庫 → Step 2 校準 judge → Step 3 分段測試 → Step 4 配對執行 → Step 5 主檢定 → Step 6 護欄 → Step 7 看不一致題，再回填到 Step 1 {討論結論} (§2)
- 流程圖中虛線代表查詢，Step 7 回到 Step 1 的回填也是虛線 {討論結論} (§2)

### §3 格狀表（四階段）
- 流程分四個階段：階段 1 規則與題庫、階段 2 judge 校準、階段 3 配對執行與檢定、階段 4 護欄與回填 {示意} (§3)
- 階段 1：先由人寫規則，再由評估程式從真實流量紀錄做分層抽樣（1a）、對照分布（1b）、分帶與鑑別（1c）後存入題庫 {示意} (§3)
- 階段 2：人標一批（2a）、LLM judge 標同一批（2b）、評估程式算一致率（2c）；不夠準就由人修 rubric（2d）後重跑 {示意} (§3)
- 階段 3：Agent A 與 B 同題各跑（4a）、對齊成績單（4b）、統計程式做 2×2 表取出 b 與 c（5a）、選檢定並出報告（5b）{示意} (§3)
- 階段 4：評估程式逐項做護欄檢查（6a、6b）；全過才採用 B（6c），沒過就不採用並先查原因（6d）；採用後仍要讀不一致題（7a），新案例回填題庫（7b）並回到階段 1 {示意} (§3)
- 負責分工：人負責寫規則、人工標註、修 rubric、做採用決定與讀不一致題；評估程式與統計程式負責抽樣、算一致率、護欄與檢定 {示意} (§3)

### §4 小例子
- 例子輸入是 200 題 held-out 題庫與 A、B 兩個版本，每題 A、B 各跑一次得到對或錯 {示意} (§4)
- 例子中 b（A 對 B 錯）= 8、c（A 錯 B 對）= 22；B 比 A 高 7%，95% 信賴區間約 +1.7% 到 +12.3% {示意} (§4)
- 以 b = 8、c = 22 做 exact McNemar，p ≈ 0.016，已在 session 中用 scipy 驗算 {討論結論} (§4)
- 護欄全過才採用 B；之後讀 b 格（A 對 B 錯）的題目，新失敗案例回填 dev 集 {討論結論} (§4)

### §5 元件說明
- Golden dataset 是一組有標準答案的題，要涵蓋真實使用情況，並隨流量更新，不像考題可以用很多年 {討論結論} (§5)
- Paired test 是同一題讓兩個版本各答一次；因為 agent 每次回答可能不同，要重跑或多數決 {討論結論} (§5)
- Guardrail 是主指標變好時不能變差的指標；門檻事先定，不看結果再調 {討論結論} (§5)
- 三個元件的比喻：golden dataset 像駕照考題、paired test 像同一位學生考兩份卷子、guardrail 像加速時還要看油表 {示意} (§5)

### §6 設計理由
- 規則放在最前面，是為了避免事後挑有利的結果 {討論結論} (§6)
- Judge 校準放在主測試前，因為 judge 不準時後面的分數都不可信 {討論結論} (§6)
- 分段測試放在配對前，先知道哪一段壞，再比版本 {討論結論} (§6)
- 主檢定只看 b 與 c，因為兩邊都對或都錯的題沒有資訊 {討論結論} (§6)
- 護欄放在檢定後，因為主指標贏了仍可能在子群輸 {討論結論} (§6)
- 回填題庫讓下一輪題庫更像真實使用 {討論結論} (§6)

### §7 待確認
- Artifact 要提供哪些計算功能（McNemar、paired bootstrap 等）尚未決定，要與負責人確認 {OPTIONAL} (§7)
- Artifact 前端樣式與互動尚未決定 {OPTIONAL} (§7)
- 進階概念要不要收（IRT、PSI/KS、Krippendorff's alpha、Pareto frontier、mixed-effects、sequential testing）尚未決定 {OPTIONAL} (§7)
- 上述進階方法的細節沒有逐一查證 {我的判斷} (§7)

### §8 下一步
- 下一個要學的概念是 item discrimination（鑑別度），對應流程中的 1c 分帶與鑑別 {討論結論} (§8)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：paired-test（本文是它的流程版）、ai-evaluation（主題總覽）、golden-dataset（分層抽樣、對照分布、回填）、grader-alignment（2a–2d judge 校準）、primary-guardrail-gate（Step 6 護欄）、error-analysis-loop（Step 7 讀不一致題、回填）、bootstrap-confidence-interval（paired bootstrap、信賴區間）、two-layer-judge-check、golden-dataset-x-golden-regression-gate
- 原文提到但 wiki 尚無對應頁：paired-test-statistic-concepts-cheatsheet、ai-evals-component-level-concepts（分段測試）、eval-standard-setting-pattern、item discrimination（鑑別度）
- system-design：golden-regression-gate（事先固定、失敗回填）、CI 中的評估閘門（門檻事先定、測試中不改）、格狀流程圖的負責人分工（對應 single-writer、state-machine-ownership 的「每步一個負責者」）

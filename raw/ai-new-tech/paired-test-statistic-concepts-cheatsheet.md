---
source_project: AI new tech & studies
source_file: claude/paired-test-statistic-concepts-cheatsheet.md
title: Paired test 統計概念與速查表（AI evals 方法地圖）
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: paired-test-statistic-concepts-cheatsheet
aliases: [paired test cheat sheet, paired test statistic concepts, 配對檢定速查表, AI evals 方法地圖, evals methods map, 分階段 paired test 流程]
date: 2026-12-16
updated: [2026-12-16 把整個四階段流程放進 how]
sources: [「paired test / AI evals artifact 方法清單討論」, AI new tech & studies Project, 2026-12-16]
related: [[Paired test 概念與範例指南]], [[Model evals & Product evals]], [[Bootstrap 與題目難易度分布]], [[ai-evals-component-level-concepts]], [[ai-evals-llm-judge-concepts]], [[ai-evals-error-analysis-concepts]], [[ai-evals-rubric-concepts]], [[error-analysis-and-red-team-pattern]], [[eval-standard-setting-pattern]], [[paired-test-flow-pattern]]
---

# Paired test 統計概念與速查表（AI evals 方法地圖）

## 一句話版本

Paired test 讓「同一題，A 和 B 各答一次」，只用成對的結果判斷 B 是不是真的比 A 好。它前面要接題庫與 judge，後面要接護欄與 error analysis。

## 為什麼需要它（why）

- 只看平均分，分不出「真的變好」和「題目運氣」。
- 改善 A 的時候，B、C、D 可能變差。
- 題庫太簡單、不像真實使用者，或 judge 不像人，結論都不可信。
- 名詞很多，容易忘。這份是速查表。細節在 `related` 的 note。

## 它是什麼（what）

「狀態」欄：`已有` = Project 已有 note 講過。`新增` = 這次討論補的，`[未查證]`（憑一般知識，沒查來源）。

### A. 題庫（第 2、4、5 點）

| 名稱 | 一句話 | 狀態 |
|---|---|---|
| Stratified sampling（分層抽樣） | 依「角色 × 任務 × 難度」分層，每層照真實比例抽 | 已有 |
| Question distribution + TVD（題目分布對照） | 算題庫比例與真實流量的差距。0 = 一樣，1 = 完全不同 | 已有 |
| Weighting（加權） | 權重 = 流量比例 ÷ 題庫比例。小層雜訊會被放大，要補題 | 已有 |
| Difficulty banding（難度分帶） | 用舊版跑 k 次的通過率分易、中、難 | 已有 |
| Saturation（飽和） | 全是易題，所有版本都滿分，看不出差異 | 已有 |
| Item discrimination（鑑別度） | 一題能不能分開好版本與壞版本。全對或全錯的題沒有資訊 | 新增 |
| IRT, Item Response Theory（題目反應理論） | 每題兩個數字：難度與鑑別度 | 新增（進階） |
| Persona generation（角色生成題目） | 用 LLM 扮演不同使用者出題，要拿真實紀錄驗證 | 已有 |
| Dimension tuples（維度組合生成） | 先列維度與值，再用組合出題，比「生成 100 題」更不偏 | 新增（進階） |
| Dev / held-out split | 調整用 dev，決定採用才用 held-out | 已有 |
| Drift detection, PSI / KS（母體漂移偵測） | 題庫放久了，與真實流量不再一樣 | 新增（進階） |

### B. Judge 貼近母體（第 4 點）

| 名稱 | 一句話 | 狀態 |
|---|---|---|
| Cohen's kappa | 扣掉運氣後，judge 與人的一致率 | 已有 |
| TPR / TNR | 好的判好、壞的判壞，各抓對多少 | 已有 |
| Rogan-Gladen correction | 用 TPR 與 TNR 把 judge 通過率修回真實值 | 已有 |
| McNemar（judge vs 人） | 不一致時偏哪邊：偏鬆或偏嚴 | 已有 |
| Mutation test / Order-swap / Bias probes | 故意改錯、對調順序、加長答案，測 judge 的盲區與偏差 | 已有 |
| PPI, Prediction-Powered Inference | 少量人標加大量 judge，修正整體估計 | 已有 |
| Krippendorff's alpha / ICC | 多人標註時，人與人之間一致多少，是 judge 的上限 | 新增（進階） |

### C. Error analysis 與不一致題（第 3、6 點）

| 名稱 | 一句話 | 狀態 |
|---|---|---|
| Open coding → Failure taxonomy | 讀軌跡寫筆記，聚合成問題類型，計數排序 | 已有 |
| Rubric / Acceptance criteria | 每種問題類型寫評分方案，餵給 LLM judge | 已有 |
| Discordant pairs（b、c 格） | A 對 B 錯是退步，A 錯 B 對是進步，兩邊都讀 | 已有 |
| pass@k / pass^k | k 次至少對一次，與 k 次全對。碰巧答對的題在 pass^k 會掉 | 已有 |
| Theoretical saturation（停止條件） | 再讀 20 筆沒有新類型，就可以停 | 新增（進階） |
| Process / trace grading（過程評分） | 答案對但過程錯，也要抓出來 | 新增（必收） |
| Perturbation test（擾動測試） | 換說法、換選項順序、加干擾資訊。答案變了，就是碰巧答對 | 新增（必收） |
| Guess-rate baseline（猜測基線） | 是非題亂猜就 50%，要扣掉 | 新增（進階） |

### D. 主檢定：依每題結果型態選

| 每題結果 | 檢定 | Python |
|---|---|---|
| 對 / 錯 | McNemar（exact 版） | `scipy.stats.binomtest` |
| 連續分數 | Paired t-test | `scipy.stats.ttest_rel` |
| 等級，或有極端值 | Wilcoxon signed-rank | `scipy.stats.wilcoxon` |
| 勝 / 負 | Sign test | `scipy.stats.binomtest` |

這四種與 Paired bootstrap、Power analysis / MDE、CUPED 都是「已有」。「新增（進階）」：Permutation test（不假設分布）、Effect size（差異大小，不只看 p）、Clustered / mixed-effects（同一份文件的多題不獨立）。

### E. Guardrail 護欄（第 1 點）

| 名稱 | 一句話 | 狀態 |
|---|---|---|
| Slice floor（子群底線） | 每個子群不可低於門檻 | 已有 |
| Non-inferiority（非劣性） | 問「變差有沒有超過 margin」。信賴區間下界要大於 −margin | 已有 |
| 成本、延遲、過度拒答、回歸題 | 主指標變好時，這些不能變壞 | 已有 |
| Rule of three | n 次 0 失敗，失敗率上界約 3/n | 已有 |
| Bonferroni | 護欄越多，越要修正顯著水準 | 已有 |
| Holm / Benjamini-Hochberg | 比 Bonferroni 不保守，護欄多時更實用 | 新增（必收） |
| Simpson's paradox（辛普森悖論） | 總分變好，但加權或分群後變差，原因是題目比例不同 | 新增（必收） |
| Pareto frontier（多目標前緣） | 品質、成本、延遲一起看，新版有沒有被舊版全面壓過 | 新增（進階） |

### F. 分段測試（Component-level evals）

| 段落 | 要問 | 做法 |
|---|---|---|
| Retrieval（檢索） | 找到對的文件了嗎？ | Code 評分：hit rate@k、recall@k、MRR |
| Generation（生成） | 答案有照文件說嗎？ | Groundedness：逐一對照說法與文件 |
| Tool call（工具呼叫） | 呼叫對了嗎？ | 對的工具、對的參數、最後狀態 |

先查前面的段落。前面錯了，後面再好也沒用。細節見 [[ai-evals-component-level-concepts]]。Retrieval metrics 與 Groundedness 還在待學。

### G. 線上對照（只列名）

Shadow mode、Arena + Bradley-Terry、offline-online gap：已有。Sequential testing（提早看結果也不灌水）：新增（進階）。

## 怎麼運作（how）

### 整體流程：四個階段、八個步驟

流程圖在投影片 https://claude.ai/artifact/N9CDjqVeKSfw3asQFowfuM （11 頁，頁 2 是總覽）。格狀表與元件說明在 [[paired-test-flow-pattern]]。

```
階段 1 規則與題庫    Step 0 事先寫規則 → Step 1 準備題庫
階段 2 judge 與分段  Step 2 校準 judge → Step 3 分段測試
階段 3 配對與檢定    Step 4 配對執行 → Step 5 主檢定
階段 4 護欄與回填    Step 6 護欄 → Step 7 看不一致題 ⇢ 回填 Step 1
```

| 步驟 | 誰做 | 輸入 | 輸出 | 用到的概念 |
|---|---|---|---|---|
| 0 事先寫規則 | 你 | 目標與風險 | 主指標、檢定、護欄門檻、α | E、D |
| 1 準備題庫 | 評估程式 | 真實流量紀錄（沒有就用 persona） | Golden dataset（dev 與 held-out） | A |
| 2 校準 judge | 你 + judge + 評估程式 | 人標一批、judge 標同一批 | kappa、TPR、TNR。不夠準就修 rubric 重跑 | B |
| 3 分段測試 | 評估程式 | 題庫與系統軌跡 | 壞的是哪一段：檢索、生成、工具 | F |
| 4 配對執行 | Agent A、B | held-out 題庫 | 成績單：每題一個值 | D（彙整） |
| 5 主檢定 | 統計程式 | 成績單 | 2×2 表（b、c）、差異、信賴區間、p | D |
| 6 護欄 | 評估程式 + 你 | 主檢定結果、事先寫的門檻 | 全過：採用 B。沒過：不採用，先查原因 | E |
| 7 看不一致題 | 你 | b 格與碰巧答對的題 | 失敗類型、新 rubric、新案例回填題庫 | C |

- `[決定]` 流程分四個階段、八個步驟，以這個順序畫成投影片（使用者確認大綱）。
- `[示意]` 各步驟的輸入、輸出與負責人是示意，不是實際系統規格。
- 順序理由：規則先於結果，judge 先於主測試，分段先於配對，護欄在檢定之後，回填讓下一輪題庫更像真實使用。

### 步驟細節

Step 0：事先寫規則。主指標、用哪個檢定、護欄門檻、α。測試中不改。
Step 1：準備題庫。分 dev 與 held-out，分層，看難度分帶與鑑別度。
Step 2：校準 judge。算 kappa、TPR、TNR。
Step 3：分段測試。分開看檢索、生成、工具，找出哪一段壞。
Step 4：配對執行。同題 A、B 各跑；多次重跑要先彙整成每題一個值。
Step 5：主檢定。報告差異、信賴區間、p-value、b 與 c。
Step 6：護欄。非劣性、子群底線、成本與延遲。任一沒過就不採用。
Step 7：讀不一致題與碰巧答對的題，做 error analysis。新失敗案例回填題庫。

小例子 `[示意][已驗算]`（scipy 重算）：200 題，A 對 B 錯 b = 8，A 錯 B 對 c = 22。

- 輸入：b = 8，c = 22，n = 200。
- 輸出：B 比 A 高 +7%。95% 信賴區間約 +1.7% 到 +12.3%（Wald 近似）。McNemar exact p ≈ 0.016。
- 下一步：讀那 8 題「A 對 B 錯」，找 B 退步的類型。

## 決定與規則

- `[決定]` 方法清單的範圍：A 題庫、B judge、C error analysis、D 主檢定、E 護欄，加上 F 分段測試。G 線上對照只列名。
- `[決定]` 新增項目中，必收五項：鑑別度 / IRT、Simpson's paradox、Perturbation test、Process grading、Holm / BH。其餘當進階。
- `[決定]` 每個方法的欄位：名稱、一句話、解決什麼問題、小例子（輸入與輸出）、對應第幾點。
- `[決定]` 資料處理：使用者在使用 artifact 時，把資料上傳到 chat session。Claude 在 sandbox 操作。
- `[決定]` AI evals 要補上分段測試（見 F）。
- `[決定]` 整個流程用 flow-chart-drawing 的格狀畫法（X 軸是步驟，Y 軸是環境與負責人）畫成 11 頁投影片。

## 容易搞錯 / 失敗診斷

- 症狀：平均變好，某個子群變差。
  - 原因：題庫比例和真實流量不同。
  - 修法：看子群分數，依流量加權，小層要補題。
- 症狀：p 很小，但差異很小。
  - 原因：只看 p-value。
  - 修法：同時報告差異大小與信賴區間。
- 症狀：同一題重跑 5 次，p 變得很小。
  - 原因：5 次被當成 5 題。
  - 修法：先把每題彙整成一個值。
- 症狀：護欄很多，總有一個沒過。
  - 原因：比較次數多，誤報變多。
  - 修法：減少護欄，或用 Holm / BH。
- 症狀：分數很高，換個說法就錯。
  - 原因：碰巧答對。
  - 修法：Perturbation test、pass^k、Process grading。

## 待決與下一步

- `[待決]` artifact 的前端樣式與互動。使用者說流程完成後再補充，到時要反問。
- `[待決]` artifact 要提供哪些計算（例如貼上 A、B 結果，算 McNemar 與 paired bootstrap）。
- `[未查證]` 標「新增」的方法，說明來自一般知識，沒有查來源。
- 流程圖已完成（見 how）。下一個要學的概念是 Item discrimination（鑑別度）。

---
raw: raw/ai-new-tech/paired-test-statistic-concepts-cheatsheet.md
raw_sha256: 335470957b2ff8bb1ddc518cf797947b798684d903f3ecb62f5693ac482697c4
source: ai-new-tech
title: Paired test 統計概念與速查表（AI evals 方法地圖）
generated: 2026-12-27
---
# Paired test 統計概念與速查表（AI evals 方法地圖）（note）

## 一句話
Paired test 讓同一題由 A、B 各答一次，只用成對結果判斷 B 是否真的比 A 好；前面要接題庫與 judge 校準，後面要接護欄與 error analysis，整體是四階段、八步驟的流程。

## 主張
原文證據標記對應：原文「狀態」欄 `已有`（Project 已有 note 講過）與未另外標記的段落 → {討論結論}；`新增`（原文註明 `[未查證]`，憑一般知識、沒查來源）與 `[未查證]` → {我的判斷}；`[決定]` → {使用者決定}；`[示意]`（含 `[示意][已驗算]`，scipy 重算過但仍是教學例子）→ {示意}；`[待決]` → {OPTIONAL}。原文說各步驟的輸入、輸出與負責人只是示意，不是實際系統規格。

### 為什麼需要它（why）
- 只看平均分，分不出「真的變好」和「題目運氣」，所以要用成對比較 {討論結論} (why)
- 改善 A 的時候，B、C、D 等其他面向可能變差，所以主檢定之後還要護欄 {討論結論} (why)
- 題庫太簡單、不像真實使用者，或 judge 不像人，paired test 的結論都不可信 {討論結論} (why)

### A. 題庫
- Stratified sampling：依「角色 × 任務 × 難度」分層，每層照真實流量比例抽題 {討論結論} (§A)
- Question distribution + TVD：算題庫比例與真實流量的差距，0 = 一樣，1 = 完全不同 {討論結論} (§A)
- Weighting：權重 = 流量比例 ÷ 題庫比例；小層的雜訊會被放大，要補題而不是只靠加權 {討論結論} (§A)
- Difficulty banding：用舊版跑 k 次的通過率把題目分成易、中、難 {討論結論} (§A)
- Saturation：題庫全是易題時，所有版本都滿分，看不出差異 {討論結論} (§A)
- Item discrimination（鑑別度）：一題能否分開好版本與壞版本；全對或全錯的題沒有資訊 {我的判斷} (§A)
- IRT（Item Response Theory）給每題兩個數字：難度與鑑別度（進階） {我的判斷} (§A)
- Persona generation：用 LLM 扮演不同使用者出題，必須拿真實紀錄驗證 {討論結論} (§A)
- Dimension tuples：先列維度與值、再用組合出題，比直接「生成 100 題」更不偏（進階） {我的判斷} (§A)
- Dev / held-out split：調整時用 dev，決定是否採用時才用 held-out {討論結論} (§A)
- Drift detection（PSI / KS）偵測題庫放久後與真實流量不再一致（進階） {我的判斷} (§A)

### B. Judge 貼近母體
- Cohen's kappa 衡量扣掉運氣後 judge 與人的一致率 {討論結論} (§B)
- TPR / TNR 分別衡量好的判成好、壞的判成壞各抓對多少 {討論結論} (§B)
- Rogan-Gladen correction 用 TPR 與 TNR 把 judge 通過率修回真實值 {討論結論} (§B)
- McNemar 用在 judge vs 人時，看不一致的方向是偏鬆還是偏嚴 {討論結論} (§B)
- Mutation test、order-swap、bias probes（故意改錯、對調順序、加長答案）用來測 judge 的盲區與偏差 {討論結論} (§B)
- PPI（Prediction-Powered Inference）用少量人標加大量 judge 標註修正整體估計 {討論結論} (§B)
- Krippendorff's alpha / ICC 衡量多人標註時人與人之間的一致度，這是 judge 一致度的上限（進階） {我的判斷} (§B)

### C. Error analysis 與不一致題
- Open coding → failure taxonomy：讀軌跡寫筆記、聚合成問題類型、計數排序 {討論結論} (§C)
- 每種問題類型寫成 rubric / acceptance criteria，再餵給 LLM judge {討論結論} (§C)
- Discordant pairs：b 格（A 對 B 錯）是退步、c 格（A 錯 B 對）是進步，兩邊都要讀 {討論結論} (§C)
- pass@k 是 k 次至少對一次，pass^k 是 k 次全對；碰巧答對的題在 pass^k 會掉 {討論結論} (§C)
- Theoretical saturation 作為停止條件：再讀 20 筆沒有新類型就可以停（進階） {我的判斷} (§C)
- Process / trace grading 要抓出「答案對但過程錯」的情況（必收） {我的判斷} (§C)
- Perturbation test：換說法、換選項順序、加干擾資訊後答案改變，代表原本是碰巧答對（必收） {我的判斷} (§C)
- Guess-rate baseline：是非題亂猜就有 50%，評分時要扣掉（進階） {我的判斷} (§C)

### D. 主檢定（依每題結果型態選）
- 每題結果為對 / 錯時用 McNemar exact 版，Python 用 `scipy.stats.binomtest` {討論結論} (§D)
- 每題結果為連續分數時用 paired t-test，Python 用 `scipy.stats.ttest_rel` {討論結論} (§D)
- 每題結果為等級或有極端值時用 Wilcoxon signed-rank，Python 用 `scipy.stats.wilcoxon` {討論結論} (§D)
- 每題結果為勝 / 負時用 sign test，Python 用 `scipy.stats.binomtest` {討論結論} (§D)
- Paired bootstrap、power analysis / MDE、CUPED 也屬主檢定工具組 {討論結論} (§D)
- 進階補充：permutation test 不假設分布；effect size 報告差異大小而非只看 p；clustered / mixed-effects 處理同一份文件多題不獨立 {我的判斷} (§D)

### E. Guardrail 護欄
- Slice floor：每個子群的分數不可低於門檻 {討論結論} (§E)
- Non-inferiority 問「變差有沒有超過 margin」：信賴區間下界要大於 −margin {討論結論} (§E)
- 主指標變好時，成本、延遲、過度拒答、回歸題不能變壞 {討論結論} (§E)
- Rule of three：n 次 0 失敗時，失敗率上界約 3/n {討論結論} (§E)
- Bonferroni：護欄越多，越要修正顯著水準 {討論結論} (§E)
- Holm / Benjamini-Hochberg 比 Bonferroni 不保守，護欄多時更實用（必收） {我的判斷} (§E)
- Simpson's paradox：總分變好，但加權或分群後變差，原因是題目比例不同（必收） {我的判斷} (§E)
- Pareto frontier：品質、成本、延遲一起看，檢查新版是否被舊版全面壓過（進階） {我的判斷} (§E)

### F. 分段測試（Component-level evals）
- Retrieval 段問「找到對的文件了嗎」，用 code 評分：hit rate@k、recall@k、MRR {討論結論} (§F)
- Generation 段問「答案有照文件說嗎」，用 groundedness 逐一對照說法與文件 {討論結論} (§F)
- Tool call 段問「呼叫對了嗎」，檢查工具、參數與最後狀態 {討論結論} (§F)
- 先查前面的段落：前段錯了，後段再好也沒用 {討論結論} (§F)
- Retrieval metrics 與 groundedness 仍在待學 {討論結論} (§F)

### G. 線上對照
- Shadow mode、Arena + Bradley-Terry、offline-online gap 只列名、不展開 {討論結論} (§G)
- Sequential testing 讓提早看結果也不灌水顯著性（進階） {我的判斷} (§G)

### 怎麼運作（how）
- 流程分四個階段、八個步驟（Step 0–7），以此順序畫成投影片 {使用者決定} (how)
- 階段 1 規則與題庫（Step 0 事先寫規則、Step 1 準備題庫）；階段 2 judge 與分段（Step 2 校準 judge、Step 3 分段測試）；階段 3 配對與檢定（Step 4 配對執行、Step 5 主檢定）；階段 4 護欄與回填（Step 6 護欄、Step 7 看不一致題並回填 Step 1） {使用者決定} (how)
- 順序理由：規則先於結果、judge 先於主測試、分段先於配對、護欄在檢定之後、回填讓下一輪題庫更像真實使用 {討論結論} (how)
- Step 0 事先寫好主指標、檢定方法、護欄門檻與 α，測試中不改 {討論結論} (how)
- Step 4 同題 A、B 各跑；多次重跑要先彙整成每題一個值 {討論結論} (how)
- Step 5 報告差異、信賴區間、p-value，以及 b 與 c {討論結論} (how)
- Step 6 檢查非劣性、子群底線、成本與延遲，任一沒過就不採用 B，先查原因 {討論結論} (how)
- Step 7 讀 b 格與碰巧答對的題做 error analysis，產出失敗類型、新 rubric，新失敗案例回填題庫 {討論結論} (how)
- 各步驟的負責人、輸入、輸出（例：Step 2 由人 + judge + 評估程式產出 kappa、TPR、TNR）只是示意，不是實際系統規格 {示意} (how)
- 例：200 題，b = 8、c = 22 → B 比 A 高 +7%，95% 信賴區間約 +1.7% 到 +12.3%（Wald 近似），McNemar exact p ≈ 0.016；下一步讀那 8 題 A 對 B 錯找退步類型 {示意} (how)

### 決定與規則
- 方法清單的範圍是 A 題庫、B judge、C error analysis、D 主檢定、E 護欄，加上 F 分段測試；G 線上對照只列名 {使用者決定} (決定與規則)
- 新增項目中必收五項：鑑別度 / IRT、Simpson's paradox、perturbation test、process grading、Holm / BH；其餘當進階 {使用者決定} (決定與規則)
- 每個方法的欄位固定為：名稱、一句話、解決什麼問題、小例子（輸入與輸出）、對應第幾點 {使用者決定} (決定與規則)
- 資料處理方式：使用者使用 artifact 時把資料上傳到 chat session，Claude 在 sandbox 操作 {使用者決定} (決定與規則)
- AI evals 要補上分段測試（component-level evals） {使用者決定} (決定與規則)
- 整個流程用 flow-chart-drawing 的格狀畫法（X 軸是步驟、Y 軸是環境與負責人）畫成 11 頁投影片 {使用者決定} (決定與規則)

### 容易搞錯 / 失敗診斷
- 平均變好但某子群變差，原因是題庫比例和真實流量不同；修法是看子群分數、依流量加權、小層補題 {討論結論} (失敗診斷)
- p 很小但差異很小，原因是只看 p-value；修法是同時報告差異大小與信賴區間 {討論結論} (失敗診斷)
- 同一題重跑 5 次後 p 變得很小，原因是 5 次被當成 5 題；修法是先把每題彙整成一個值 {討論結論} (失敗診斷)
- 護欄很多、總有一個沒過，原因是比較次數多、誤報變多；修法是減少護欄或用 Holm / BH {討論結論} (失敗診斷)
- 分數很高但換個說法就錯，原因是碰巧答對；修法是 perturbation test、pass^k、process grading {討論結論} (失敗診斷)

### 待決與下一步
- artifact 的前端樣式與互動待決；使用者說流程完成後再補充，到時要反問 {OPTIONAL} (待決)
- artifact 要提供哪些計算（例如貼上 A、B 結果算 McNemar 與 paired bootstrap）待決 {OPTIONAL} (待決)
- 標「新增」的方法說明來自一般知識，沒有查證來源 {我的判斷} (待決)
- 下一個要學的概念是 item discrimination（鑑別度） {討論結論} (待決)

## 變更
- （首次產生）

## 候選連結
- 既有 wiki 頁：paired-test（主檢定、McNemar、b/c 格）、ai-evaluation（主題總覽）、golden-dataset（分層抽樣、dev / held-out、TVD、persona）、grader-alignment（kappa、TPR/TNR、Rogan-Gladen、mutation test）、two-layer-judge-check（order-swap、judge 校準）、error-analysis-loop（open coding、failure taxonomy、回填）、primary-guardrail-gate（主指標 + 護欄、non-inferiority、slice floor）、bootstrap-confidence-interval（paired bootstrap）、cuped、red-team-eval、eval-criteria-checkers（rubric / acceptance criteria）、golden-regression-gate（回歸題）、retrieval-sufficiency-evaluator 與 hybrid-search-rrf（retrieval 分段測試）、acceptance-criteria
- 原文提到但 wiki 尚無對應頁：paired-test-flow-pattern、ai-evals-component-level-concepts、ai-evals-llm-judge-concepts、ai-evals-error-analysis-concepts、ai-evals-rubric-concepts、error-analysis-and-red-team-pattern、Paired test 概念與範例指南、Bootstrap 與題目難易度分布、Model evals & Product evals、item discrimination / IRT
- system-design：A/B 測試與 CI 評估閘門（事先寫門檻、測試中不改）、回歸測試、多重比較與告警誤報（護欄過多 ≈ 告警過多）、資料漂移監控（PSI / KS ≈ data freshness watchdog）、分段觀測（retrieval / generation / tool 的 tracing）、Pareto 取捨（品質、成本、延遲）

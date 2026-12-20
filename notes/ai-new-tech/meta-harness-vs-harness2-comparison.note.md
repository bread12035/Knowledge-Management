---
raw: raw/ai-new-tech/meta-harness-vs-harness2-comparison.md
raw_sha256: 3fe7ebae1b9f6a40176c244e918cb0e34559e7bb8e4dfd20b2dacbef950044e1
source: ai-new-tech
title: Meta-Harness：Don't Train the Model, Evolve the Harness（與 Harness² 比較）
generated: 2026-12-20
---
# Meta-Harness：Don't Train the Model, Evolve the Harness（與 Harness² 比較）（note）

## 一句話
凍結模型，只改模型外面的 harness（程式與 prompt）；Meta-Harness 在一組題目上用 dev set 的 rubric 分數挑候選，Harness² 一次改一個任務、看軌跡，改善過程不需要答案。

## 主張
原文證據標記對應：[已查證] → {原文}（來源為 HF Space 文章、Stanford meta-harness repo、arXiv）、[建議] → {我的判斷}、[未查證] → {我的判斷}、[待決] → {討論結論}（列為未決）；無標記 → {討論結論}。原文沒有標為使用者決定的內容。

### 為什麼需要它（why）
- 模型失敗常常不是推理太弱，而是 harness 有洞 {原文} (why)
- DeepSeek-V4-Pro 在 Harvey 的 Legal Agent Benchmark（LAB）all-pass 是 0%，原因包括檔名錯、檔案放在暫存資料夾、沒寫出檔案 {原文} (why)
- LAB 的 judge 只讀 `output/` 最上層、檔名完全相同的檔案 {原文} (why)
- 手動調 harness 很慢，而且調出來的結果只適用一個模型 {原文} (why)

### 它是什麼（what）
- Meta-Harness 是自動改寫 harness 的搜尋迴圈，原始框架在 Stanford IRIS Lab 的 meta-harness repo {原文} (what)
- 角色分工：proposer 讀執行紀錄寫出新候選 harness；judge 照 rubric 逐條打分；rubric 每題有多條準則 {原文} (what)
- 題目分兩份：dev set 在搜尋時反覆使用，held-out test 搜尋時不看、最後才算分 {原文} (what)

### 怎麼運作（how）
- Step 1：proposer（Claude Opus 4.8）讀執行紀錄，複製目前最好的 harness，每個候選只加一個機制 {原文} (how)
- Step 2：普通的 Python 外圈在 dev set 上重跑候選，每題 3 次，judge（claude-sonnet-4-6）逐條 rubric 打分 {原文} (how)
- Step 3：混合分數 = 準則通過率 + 0.5 × all-pass 率 − 0.005 × 每百萬 token（成本扣分）；候選要比現任至少高 1 分才被採用 {原文} (how)
- `deliverable_reassembly_gate`：`write` 是覆蓋不是附加，分多次寫同一份文件會只剩最後一個無標題片段；程式收集所有寫入區塊，以最後一個有 H1 的區塊開頭接上後續區塊，重組後長度至少是原檔 3 倍才啟動，不花額外 model token {原文} (how)
- 檔案落地（deliverable landing）是最大的單一進步，dev 通過率 72.8% → 79.2% {原文} (how)
- `toolcall_json_repair` 修復被服務商弄壞的工具呼叫 JSON {原文} (how)
- Loop breaking 打斷重複迴圈；文章沒給具體規則 {原文} (how)
- `matter_audit_allwork` 偵測寫錯案件的草稿並強迫重寫，搭配小型 best-of-N {原文} (how)
- Prompt playbook 改分析、起草、修訂的方法；後期只改 prompt 的候選沒有打敗以程式為主的候選 {原文} (how)
- 19 個候選中 4 個只改 prompt、14 個只改 code、1 個兩者都改 {原文} (how)
- 規模：LAB 公開題 1,251 題，dev 24 題，held-out test 100 題；22 次評估；每次 100 題測試約 120–160 美元 {原文} (how)
- 結果：dev 準則通過率 63.1% → 83.3%；test 準則通過率 63.4% → 80.1%；test all-pass 0% → 5.0% {原文} (how)
- 遷移：原封不動搬到同家族 DeepSeek V4 Flash 進步 14.4 點，搬到 Nemotron-3 Ultra 只進步 0.4 點 {原文} (how)
- 程式與穩健性修正可以跨模型，prompt playbook 跟模型綁定 {原文} (how)

### 與 Harness² 比較
- 範圍：Meta-Harness 是一組題目共用一個 harness；Harness² 一次一個任務 {討論結論} (比較)
- 回饋：Meta-Harness 用 dev set 的 rubric 分數；Harness² 用軌跡比較與文字批評 {討論結論} (比較)
- 採用規則：Meta-Harness 要分數比現任高至少 1 分；Harness² 要有具體、看得到的修復 {討論結論} (比較)
- 留下什麼：Meta-Harness 留最後一個最好的 harness；Harness² 留第二層 library，存可泛化的教訓 {討論結論} (比較)
- 改什麼：Meta-Harness 以程式為主也改 prompt；Harness² 改八個元件（system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins）{討論結論} (比較)
- 需要答案：Meta-Harness 要題目與 rubric；Harness² 改善過程不需要 {討論結論} (比較)
- 最後驗證：Meta-Harness 用 held-out test；Harness² 是作者自報，建議再用 paired test 驗收 {討論結論} (比較)
- 共同點：都凍結模型，都有 solver（被改善的模型）、proposer、judge 三個角色 {討論結論} (比較)

### 容易搞錯
- Meta-Harness 需要的是題目加 rubric，不是每題的標準解答 {討論結論} (容易搞錯)
- 兩種方法都不更新模型權重；Harness² 的「學習」是把教訓存進 library {討論結論} (容易搞錯)
- 分數來自 judge，不是 proposer；採用與否由 Python 外圈照分數規則決定 {討論結論} (容易搞錯)
- 文章只有 dev 與 held-out test 兩份，沒有 train/val/test 三份 {討論結論} (容易搞錯)
- SFT / RLHF 類比不合（兩者都改權重）；較合適的類比是 Meta-Harness 像超參數搜尋或演化搜尋，Harness² 像自我反思加經驗庫 {我的判斷} (容易搞錯)
- 真的有 RL 的是另一類論文，例如 HarnessX（arXiv:2606.14249）：改 harness 時留下的軌跡也拿來訓練模型 {原文} (容易搞錯)
- 被改的「檢查」是 agent 執行時的檢查；judge 與打分規則看起來不在改動範圍，但文章沒有明說 {我的判斷} (容易搞錯)

### 待決與下一步
- 本份原文的文章數字取自網頁的摘要式讀取，不是逐字全文，引用前要對照原文 {我的判斷} (待決)
- proposer 能編輯哪些檔案，文章沒有明列 {我的判斷} (待決)
- 未決：內部系統題目少、dev set 可能只有幾十題時要怎麼評估 {討論結論} (待決)
- 題數少時不追求顯著，改用「不得低於」門檻加失敗案例累積來決定採用 {我的判斷} (待決)

## 變更
- （首次產生）

## 候選連結
- 本 source：harness2（Harness² 本體，比較表另一側）、agent-harness-design（harness 元件與檔案處理）、golden-dataset（dev / held-out 分割）、paired-test（Harness² 驗收建議）、primary-guardrail-gate（「不得低於」門檻）、error-analysis-loop（失敗案例累積）、grader-alignment（judge 依 rubric 打分）、ai-evaluation（topic）、deterministic-over-llm（`deliverable_reassembly_gate` 用程式修、不花 token）
- 原文 related 提到 regression-tasks-vs-test-set-concepts：wiki 中目前沒有同名頁
- system-design：golden-regression-gate（固定題庫擋退步）、hyperparameter / 演化搜尋的「一次只改一個變因」變更管理、CI 評估閘門、idempotent / 覆蓋式寫入陷阱（write 覆蓋 vs append）、build-vs-buy（程式修正可跨模型重用）

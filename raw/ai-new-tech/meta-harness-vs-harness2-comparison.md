---
source_project: AI new tech & studies
source_file: claude/meta-harness-vs-harness2-comparison.md
title: Meta-Harness：Don't Train the Model, Evolve the Harness（與 Harness² 比較）
first_exported: 2026-12-12
updated: 2026-12-12
---
---
name: meta-harness-vs-harness2-comparison
aliases: [Meta-Harness, Don't Train the Model Evolve the Harness, harness evolution, 凍結模型改 harness, Meta-Harness 與 Harness² 比較, LAB harness 優化]
date: 2026-12-11
sources: [https://claude.ai/code/session_01BNEgq9TXUiTiDBPNFHeBCD]
related: [[agent evaluation: Harness 2 & AB test 指南]], [[regression-tasks-vs-test-set-concepts]]
---

# Meta-Harness：Don't Train the Model, Evolve the Harness（與 Harness² 比較）

## 一句話版本

凍結模型，只改模型外面的 harness（程式與 prompt）。Meta-Harness 用 dev set 的分數挑候選。Harness² 一次改一個任務，看軌跡，改善過程不需要答案。

## 為什麼需要它（why）

- 模型失敗，常常不是推理太弱，而是 harness 有洞。`[已查證]`
- 例：DeepSeek-V4-Pro 在 Harvey 的 Legal Agent Benchmark（LAB）上，all-pass 是 0%。失敗原因包括：檔名錯、檔案放在暫存資料夾、或根本沒寫出檔案。judge 只讀 `output/` 最上層、檔名完全相同的檔案。`[已查證]`
- 手動調 harness 很慢，而且只適用一個模型。`[已查證]`

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Harness | 模型外面的程式與 prompt：工具、檔案處理、流程控制 |
| Meta-Harness | 自動改寫 harness 的搜尋迴圈。原始框架在 Stanford 的 meta-harness repo |
| Proposer（提案者） | 讀執行紀錄，寫出新候選 harness 的模型 |
| Judge（評分者） | 照 rubric 逐條打分的模型 |
| Rubric | 評分標準。每題有多條準則 |
| Dev set | 搜尋時反覆使用的題目 |
| Held-out test | 搜尋時不看，最後才算分的題目 |

來源：Hugging Face Space，2026-07-01。`[已查證]`

## 怎麼運作（how）

- Step 1：提案者（Claude Opus 4.8）讀執行紀錄，複製目前最好的 harness。每個候選只加一個機制。
- Step 2：普通的 Python 外圈在 dev set 上重跑候選，每題 3 次。judge（claude-sonnet-4-6）逐條 rubric 打分。
- Step 3：候選的混合分數比現任至少高 1 分，才被採用。分數 = 準則通過率 + 0.5 × all-pass 率 − 0.005 × 每百萬 token。最後一項是成本扣分。`[已查證]`

**小例子（`deliverable_reassembly_gate`）：**

- 輸入：模型分多次 `write` 同一份文件。`write` 是覆蓋，不是附加。前面的區塊被蓋掉。最後只剩一個沒有標題的片段。
- 處理：程式收集所有寫入區塊，取最後一個有 H1 標題的區塊當開頭，再接上後續區塊。只有在重組後長度至少是原檔 3 倍時才啟動。
- 輸出：完整文件落在正確檔名。不花任何額外 model token。`[已查證]`

**改的是哪些東西：**

- 檔案落地（deliverable landing）：最大的單一進步。dev 通過率 72.8% → 79.2%。
- 工具呼叫修復（`toolcall_json_repair`）：修復被服務商弄壞的 JSON。
- 迴圈中斷（loop breaking）：打斷重複迴圈。文章沒給規則。
- 案件比對（`matter_audit_allwork`）：偵測寫錯案件的草稿，強迫重寫，搭配小型 best-of-N。
- Prompt playbook：分析、起草、修訂的方法。後期只改 prompt 的候選沒有打敗以程式為主的候選。

19 個候選中：4 個只改 prompt，14 個只改 code，1 個兩者都改。`[已查證]`

**規模與結果：**

| 項目 | 數字 |
|---|---|
| 題庫 | LAB 公開題 1,251 題；dev 24 題；held-out test 100 題 |
| 迭代 | 22 次評估 |
| 成本 | 每次 100 題測試約 120–160 美元 |
| Dev 通過率（準則） | 63.1% → 83.3% |
| Test 通過率（準則） | 63.4% → 80.1% |
| Test all-pass | 0% → 5.0% |

遷移：原封不動搬到同家族的 DeepSeek V4 Flash，進步 14.4 點。搬到 Nemotron-3 Ultra 只進步 0.4 點。程式與穩健性修正可跨模型，prompt playbook 跟模型綁定。`[已查證]`

## 與 Harness² 比較

| | Meta-Harness（HF 這篇） | Harness²（見相關文件） |
|---|---|---|
| 範圍 | 一組題目共用一個 harness | 一次一個任務 |
| 回饋 | dev set 的 rubric 分數 | 軌跡比較與文字批評 |
| 採用規則 | 分數比現任高至少 1 分 | 要有具體、看得到的修復 |
| 留下什麼 | 最後一個最好的 harness | 第二層 library，存可泛化的教訓 |
| 改什麼 | 以程式為主，也改 prompt | 八個元件：system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins |
| 需要答案嗎 | 要題目與 rubric | 改善過程不需要 |
| 最後驗證 | held-out test | 作者自報；建議再用 paired test 驗收 |

兩者共同點：凍結模型。有三個角色：solver（被改善的模型）、提案者、judge。

## 容易搞錯

- 「有 golden dataset」：Meta-Harness 需要的是題目加 rubric，不是每題的標準解答。
- 「讓模型學習」：兩種方法都不更新模型權重。被改的是 harness。Harness² 的「學習」是把教訓存進 library。
- 「提案者打分數」：不是。分數來自 judge。採用與否由 Python 外圈照分數規則決定。
- 「train/val/test 三份」：文章只有 dev 和 held-out test 兩份。
- SFT / RLHF 類比：不合。SFT 與 RLHF 都改權重。較合適的類比是：Meta-Harness 像超參數搜尋或演化搜尋，Harness² 像自我反思加經驗庫。`[建議]`
- 真的有 RL 的是另一類論文，例如 HarnessX：改 harness 時留下的軌跡，也拿來訓練模型。`[已查證]` arXiv:2606.14249
- 被改的「檢查」是 agent 執行時的檢查。judge 與打分規則看起來不在改動範圍，但文章沒有明說。`[未查證]`

## 待決與下一步

- `[未查證]` 本 note 的文章數字取自網頁的摘要式讀取，不是逐字全文。引用前建議對照原文。
- `[未查證]` 提案者能編輯哪些檔案。文章沒有明列。
- `[待決]` 內部系統題目少，dev set 可能只有幾十題。要怎麼做評估？
- `[建議]` 不追求顯著。用「不得低於」的門檻，加上失敗案例累積。
- 下一步：題數不夠時，怎麼用門檻加失敗案例累積來決定要不要採用改動。

## 來源

- [Don't Train the Model, Evolve the Harness（HF Space）](https://joelniklaus-harness-optimization.hf.space/)
- [Meta-Harness（Stanford IRIS Lab）](https://github.com/stanford-iris-lab/meta-harness)
- [HarnessX（arXiv:2606.14249）](https://arxiv.org/pdf/2606.14249)

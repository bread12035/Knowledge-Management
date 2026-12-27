---
id: ai-evaluation
title: AI 評估總覽（AI evaluation）
type: topic
summary: 離線題庫加 paired test 擋壞版本、線上 A/B 證明更好；前提是題庫與 grader 都代表 User，決策過主指標與護欄兩關
domains: [ai-new-tech]
sources: [raw/ai-new-tech/ab-test-ai-evaluation-guide.md#1, raw/ai-new-tech/ab-test-ai-evaluation-guide.md#2.4, raw/ai-new-tech/model-evals-product-evals.md#0, raw/ai-new-tech/model-evals-product-evals.md#2, raw/ai-new-tech/model-evals-product-evals.md#11, raw/ai-new-tech/reflection-qa-qq-retrieval-rerank-evaluator-plan.md#6, raw/ai-new-tech/evaluator-reflection-qa-few-shot-plan.md#7, raw/ai-new-tech/eval-standard-setting-pattern.md#它是什麼（what）, raw/ai-new-tech/eval-standard-setting-pattern.md#容易搞錯 / 失敗診斷, raw/ai-new-tech/ai-evals-why-hard-to-evaluate-concepts.md#它是什麼（what）, raw/ai-new-tech/ai-evals-for-ai-agent-system-overview.md#怎麼運作（how）：五個主題的關係, raw/ai-new-tech/ai-evals-for-ai-agent-system-overview.md#決定與規則]
evidence: [討論結論, 第三方, 我的判斷, 使用者決定]
related: [paired-test, cuped, golden-dataset, grader-alignment, primary-guardrail-gate, error-analysis-loop, harness2, retrieval-sufficiency-evaluator, reflection-qa, bootstrap-confidence-interval, two-layer-judge-check, acceptance-criteria, eval-criteria-checkers, red-team-eval, meta-harness, eval-rubric, component-level-evals, llm-judge-calibration]
status: active
created: 2026-11-18
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# AI 評估總覽（AI evaluation）

> 離線題庫加 paired test 擋壞版本、線上 A/B 證明更好；前提是題庫與 grader 都代表 User，決策過主指標與護欄兩關

## 重點
- 主線：離線評估（題庫 + LLM 評審 + [[paired-test]]）擋掉壞的 → 小流量線上 A/B 證明真的更好 → 事先寫好的規則決定 {第三方}
- 兩個代表性：題庫代表 User 的需求（[[golden-dataset]]）、grader 代表 User 的評斷（[[grader-alignment]]）；User 難接觸是限制條件不是目標 {我的判斷}
- Model evals 比哪個版本強，Product evals 看 User 用起來好不好；前者是後者的零件 {我的判斷}
- 能用 Code 評分就用 Code，LLM judge 只用在 Code 做不到的地方 {討論結論}
- 決策兩關：主指標顯著變好，且護欄都沒變差（[[primary-guardrail-gate]]）{討論結論}
- 標準分三處、事先各定一次：題庫定「測什麼」、grader 定「怎麼打分」、決策閘門定「多好才採用」；error analysis 把失敗回填題庫。Acceptance criteria 回答「功能做完沒有」，eval 回答「新版比舊版好嗎」（[[acceptance-criteria]]）{我的判斷}
- AI 系統難評估的三個原因：輸出不固定（同一 prompt 在 temperature 0 跑 1,000 次約 80 種回答）、沒有唯一正解、壞掉不報錯（silent failure：回答流暢、logs 沒錯、答案卻錯）；所以看很多案例、算比例，每案例跑多次 {第三方}

## 細節
**評分對象** {討論結論}：agent 看最終狀態加過程規則（tool-call log），報 pass@k 或 pass^k；retrieval 看 gold passage（recall@k、MRR、nDCG）；system 看標準答案加引用。

**線上 A/B 的關鍵步驟** {討論結論}：一次只改一個變因；事先算樣本（基準 60%、偵測 +6% 每組約 1,000 人；差異減半樣本約 4 倍）；以使用者為單位 hash 分組、兩組同時跑；先 5% 灰度；跑滿 1 到 2 週；先檢查 SRM；分群只當探索。

**Peeking 與 sequential testing** {討論結論}：A/A 模擬中看 5 次誤判率 14.1%、10 次 19.3%。要中途看就事先定檢查點，預設 O'Brien-Fleming（5 次門檻 0.00001、0.0013、0.0084、0.023、0.041）。提早停會高估效果。離線題庫一次跑完不需要。
**常見失敗** {我的判斷}：一致率高但 kappa 低（只看原始一致率）；系統學著寫長答案（grader 偏好長度，要檢查長度偏差並順序交換）；criteria drift（rubric 加版本、定期拿舊案例重問）。Checker 的寫法見 [[eval-criteria-checkers]]，上線前的失敗來源見 [[red-team-eval]]。


**沒有標準答案時**：行為 proxy 指標、成對偏好比較（sign test）、[[harness2]] 這類行為比對；但都要回到有答案的驗收 {討論結論}{我的判斷}
**學習順序（使用者決定）**：為什麼難評估 → error analysis → rubric（[[eval-rubric]]）→ 分段測試（[[component-level-evals]]）→ LLM judge（[[llm-judge-calibration]]）；資料流是失敗類型 → 每類一份 rubric → 人標一批 → 分段定位 → judge 大量標並以 TPR、TNR 驗證 {使用者決定}{討論結論}


**分階段落地** {我的判斷}：
1. Code 評分、冷啟動題庫與分布對照、dev / held-out、一次 [[error-analysis-loop]]、3 到 5 個護欄
2. 分層標註、judge 的 kappa / McNemar / mutation test、順序交換、手動修 grader、Red Team
3. PPI 與 [[cuped]]、GEPA、被動訊號對照、Arena

## 在設計中怎麼用
- 每次實驗前填實驗計畫表：假設、離線結果、主要與護欄指標、樣本、中途檢查、CUPED、決策規則（事先寫、不改）。
- 失敗案例一律回到題庫，由 [[error-analysis-loop]] 驅動。

## 相關
- [[paired-test]]、[[cuped]]：統計方法
- [[golden-dataset]]：目標 A
- [[grader-alignment]]：目標 B
- [[primary-guardrail-gate]]：決策
- [[error-analysis-loop]]：回饋迴圈
- [[harness2]]：沒有答案時的改善方法
- [[reflection-qa]]：agentic RAG 分段量測（檢索、rerank、evaluator、端到端）
- [[retrieval-sufficiency-evaluator]]：evaluator 本身的評估與 few-shot
- [[bootstrap-confidence-interval]]：分數的信賴區間與 paired bootstrap
- [[two-layer-judge-check]]：judge 的兩層設計與驗證方式
- [[acceptance-criteria]]：功能做完沒有 vs 新版好不好
- [[eval-criteria-checkers]]：checker 與 grader 的三類
- [[red-team-eval]]：上線前製造失敗
- [[meta-harness]]：有 golden dataset 時的 harness 搜尋
- [[eval-rubric]]：一種失敗一份 rubric
- [[component-level-evals]]：先找出哪一段壞了
- [[llm-judge-calibration]]：judge 的 TPR、TNR 校準

---
source_project: AI new tech & studies
source_file: claude/openviking-l0-l1-improvement-pattern.md
title: 用錯題改善 OpenViking 的 L0/L1：提案
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: openviking-l0-l1-improvement-pattern
aliases: [OpenViking L0 L1 改善, 錯誤驅動改寫 L0 L1, error analysis 轉 JSON key, contextualize L0 L1, L0 L1 改善提案]
date: 2026-12-16
sources: [OpenViking 檢索與 L0/L1 改善提案討論, 2026-12-16; SKILL.state 論文 arXiv 2608.26263（摘要見專案文件 Structure of agent system）]
related: [[openviking-concepts]], [[openviking-retrieval-concepts]], [[Contextualize 加常問問題的索引方案]], [[error-analysis-and-red-team-pattern]], [[ai-evals-error-analysis-concepts]], [[ai-evals-rubric-concepts]], [[ai-evals-llm-judge-concepts]], [[Paired test 概念與範例指南]], [[Structure of agent system]]
---

# 用錯題改善 OpenViking 的 L0/L1：提案

## 一句話版本

先用 error analysis 找出檢索錯在哪類題目。每種錯誤類型對應一個 JSON key。依 key 產生文字，寫回 L0 與 L1。最後用 paired test 驗證有沒有變準。

這是使用者的提案，尚未實作。

## 為什麼需要它（why）

- 現況：L0 與 L1 資訊不足。用 agent 寫 note，通常只從一個設定好的角度寫。
- 使用者認為，這讓檢索不準。
- `[待決]` 這還是假設。檢索錯也可能是：根本沒找到目錄、agent 讀完 L0 就不往下讀、intent 分析拆錯。要先驗證。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| error analysis | 看錯題，分類失敗原因 |
| JSON key | 每種錯誤類型對應的一個欄位名稱 |
| SKILL.state | Google 與 Purdue 的論文（arXiv 2608.26263）。每一步只給 agent 三樣東西：程序規格、結構化狀態 JSON、最新觀察。論文只測 single-agent。本提案只借「先定 schema，再填欄位」的想法。`[已查證]` |
| Contextualize | 為內容補上文脈與常問問題。見 [[Contextualize 加常問問題的索引方案]] |
| paired test | 同一批題目前後各跑一次，比較每題的結果 |
| dev / test | dev 題組用來分析與設計。test 題組只在最後驗證 |

## 怎麼運作（how）

Step 1：切出 dev 與 test 題組。對 baseline 跑兩次，看 LLM 每次產生 note 的波動。
Step 2：檢查錯誤來源。對每個錯題，只看正確目錄的 L0/L1，能不能判斷「該讀這個目錄」？再用 `find` 指定 `level` 為 L0、L1 各查一次。
Step 3：做 error analysis。用「題型 × 失敗原因」分類。失敗原因例如：用詞不一致、抽象層級不符、細節題、跨文件。
Step 4：每種錯誤類型對應一個 JSON key。agent 為每個目錄填一次 JSON。
Step 5：JSON 轉成文字。L0 不超過 256 字元，L1 不超過 4000 字元。寫回 `.abstract.md` 與 `.overview.md`。
Step 6：驗證。主指標是檢索結果：正確目錄有沒有進 top-k。rubric 與 LLM judge 當輔助。在 test 題組上做 paired test，看「變對」與「變錯」的題。再逐個 key 拿掉，看效果掉多少。

小例子（示意）：
- 錯誤：使用者問「token 過期怎麼處理」。目錄 `auth/` 的 L0 與 L1 沒有這個詞。
- 對應的 key：`aliases`、`questions`。
- agent 填出的 JSON：

```json
{
  "what": "API 驗證指南：OAuth 2.0、JWT、API key 的簽發、更新與撤銷",
  "aliases": ["token 過期", "credential expiry"],
  "questions": ["token 過期怎麼處理", "如何更新登入憑證"]
}
```

- 轉出的 L0（約 70 字元）：「API 驗證指南：OAuth 2.0、JWT、API key 的簽發、更新與撤銷。常見問題：token 過期怎麼處理、如何更新登入憑證。」

## 決定與規則

使用者的原始提案有四步：從錯誤出發 → error analysis 找出易錯題型 → 每個題型轉成 JSON key，再寫成文字 → 用 rubric、LLM judge、paired test 驗證。

以下是 Claude 的調整建議，使用者還沒選定：

- `[建議]` JSON 只當來源檔。L0/L1 用轉出來的文字。理由：L0/L1 是 md 檔，256 字元很擠。JSON 符號也可能干擾向量比對，這點 `[未查證]`。可加一組實驗：JSON 直接當 L0，對照轉成句子。
- `[建議]` key 要從錯誤類型長出來，不憑空想角度。角度要同時有文件側（`what`）與查詢側（`aliases`、`questions`）。
- `[建議]` `not_for`（不含什麼）只放 L1，並單獨測。向量模型通常不擅長處理否定，可能反而拉近那個查詢。`[未查證]`
- `[建議]` 單位是目錄，不是文件。
- `[建議]` 先做小實驗：挑幾個錯題，手動在正確目錄的 L0 補上別名與常問問題，重跑這些題，看召回有沒有變好。

證據都是間接的：
- 補常問問題的消融實驗（arXiv 2508.09755）見 [[Contextualize 加常問問題的索引方案]]。那是多跳問答的答題分數，不是檢索指標。本次沒有重新驗證。`[未查證]`
- Anthropic 自述 contextual retrieval 最多降低 67% 的失敗檢索。據我所知，單用 contextual embedding 約 35%。廠商自述，沒有獨立驗證。`[未查證]`

## 容易搞錯

- SKILL.state 不是 subagent 溝通方法，是 agent 每一步的狀態。論文只測 single-agent。
- 「寫更多」不等於變長。L0 只有 256 字元，要挑更對的內容。
- rubric 高分，不等於檢索變準。要先確認兩者有關。
- 洩漏：用錯題寫出來的 `questions`，不能拿同一批題當 test。
- 過度擬合：只補少數錯題，換一批題可能沒用。

## 待決與下一步

- `[待決]` 補寫的內容要插在產生流程的哪一步。L0 由檔案摘要與子目錄的 L0 由下往上產生。是改檔案摘要，還是改目錄摘要？
- `[待決]` L1 有沒有被索引。
- `[待決]` key 清單。要等 error analysis 的結果。
- `[待決]` 轉換規則：哪些 key 進 L0，哪些只進 L1。
- 下一步：做上面的小實驗。

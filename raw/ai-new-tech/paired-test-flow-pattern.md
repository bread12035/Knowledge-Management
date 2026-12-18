---
source_project: AI new tech & studies
source_file: claude/paired-test-flow-pattern.md
title: Paired test 分階段流程（格狀流程圖）
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: paired-test-flow-pattern
aliases: [paired test 流程圖, paired test 四階段, paired test flow]
date: 2026-12-16
sources: [paired test / AI evals artifact 流程圖討論, 2026-12-16]
related: [[paired-test-statistic-concepts-cheatsheet]], [[ai-evals-component-level-concepts]], [[eval-standard-setting-pattern]]
---

# Paired test 分階段流程（格狀流程圖）

## 1. 背景
- 這份是 11 頁投影片的文字版。概念細節在 [[paired-test-statistic-concepts-cheatsheet]]，這裡不重複。
- 方塊名稱、環境、負責人是示意，不是實際系統規格。

## 2. 流程（文字版，虛線 = 查詢）
Step 0 事先寫規則 → Step 1 準備題庫 → Step 2 校準 judge → Step 3 分段測試 → Step 4 配對執行 → Step 5 主檢定 → Step 6 護欄 → Step 7 看不一致題 ⇢（回填）Step 1

## 3. 格狀表（步驟 × 負責人 × 方塊 × 出去的箭頭動作）
| 階段 | 方塊 | 負責人 | 出去的箭頭 |
|---|---|---|---|
| 1 | 0. 事先寫規則 | 你 | 定義層 |
| 1 | 真實流量紀錄（資料） | 題庫與紀錄 | 取紀錄（虛線）、比流量（紅虛線） |
| 1 | 1a. 分層抽樣 | 評估程式 | 分層題 |
| 1 | 1b. 對照分布 | 評估程式 | 對齊後 |
| 1 | 1c. 分帶與鑑別 | 評估程式 | 存入 |
| 2 | 2a. 人標一批 | 你 | 同一批 |
| 2 | 2b. 評審標同批 | LLM judge | 兩份標註 |
| 2 | 2c. 算一致率 | 評估程式 | 夠準（紅）、不夠準 |
| 2 | 2d. 修 rubric | 你 | 重跑（虛線） |
| 3 | 4a. 同題各跑 | Agent A / B | 每題結果 |
| 3 | 4b. 成績單（資料） | 題庫與成績單 | 對齊後 |
| 3 | 5a. 2×2 表 | 統計程式 | b 與 c（紅） |
| 3 | 5b. 選檢定 | 統計程式 | 出報告 |
| 4 | 6a. 護欄檢查 | 評估程式 | 逐項比 |
| 4 | 6b. 全過？ | 評估程式 | 全過、沒過 |
| 4 | 6c. 採用 B / 6d. 不採用 | 你 / 評估程式 | 仍要讀、先查（紅） |
| 4 | 7a. 看不一致題 | 你 | 新案例 |
| 4 | 7b. 回填題庫（資料） | 題庫 | 回到階段 1 |

## 4. 步驟與小例子
輸入：200 題 held-out 題庫、A 與 B 兩個版本。
- Step 4：每題 A、B 各跑一次，得到每題對或錯。
- Step 5：數 b（A 對 B 錯）= 8，c（A 錯 B 對）= 22。
- 輸出：B 比 A 高 7%，95% 信賴區間約 +1.7% 到 +12.3%，exact McNemar p ≈ 0.016 `[已查證]`（已用 scipy 算過）。
- Step 6：護欄全過才採用 B。Step 7：讀 b 格的 8 題，新失敗案例回填 dev。

## 5. 元件說明
- **Golden dataset**：一組有標準答案的題。像駕照考題，但要涵蓋真實路況。不同處：考題會用很多年，這份題庫要隨流量更新。
- **Paired test**：同一題兩個版本各答一次。像同一位學生考兩份卷子。不同處：這裡的「學生」每次回答可能不同，要重跑或多數決。
- **Guardrail**：主指標變好時不能壞的指標。像開車加速時還要看油表。不同處：門檻事先定，不看結果再調。

## 6. 設計理由
| 元件 | 為什麼放這裡 |
|---|---|
| 規則放最前面 | 先寫規則，才不會事後挑有利的結果 |
| judge 校準在主測試前 | judge 不準，後面的分數都不可信 |
| 分段測試在配對前 | 先知道哪一段壞，再比版本 |
| 只看 b 與 c | 兩邊都對或都錯的題沒有資訊 |
| 護欄在檢定後 | 主指標贏了，仍可能在子群輸 |
| 回填題庫 | 新失敗案例讓下一輪題庫更像真實使用 |

## 7. 與負責人確認
- `[待決]` artifact 要提供哪些計算功能（McNemar、paired bootstrap 等）。
- `[待決]` artifact 前端樣式與互動。
- `[待決]` 進階概念要不要收（IRT、PSI/KS、Krippendorff's alpha、Pareto frontier、mixed-effects、sequential testing）。
- `[未查證]` 進階方法的細節沒有逐一查證。

## 8. 下一步
下一個要學的概念：Item discrimination（鑑別度）。

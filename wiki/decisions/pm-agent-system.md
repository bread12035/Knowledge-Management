---
id: pm-agent-system
title: 使用者的 PM agent 系統（Coding Factory）當 bridge
type: decision
summary: 使用者自己設計、能跑的 PM agent 系統靠唯一寫入口 apply_batch()、檔案為準、人審關卡運作；使用者決定把它當成 memory、orchestration、AC、eval、error analysis 等概念的共同實例
domains: [ai-new-tech]
sources: [raw/ai-new-tech/pm-agent-design-pattern.md#它是什麼（what）, raw/ai-new-tech/pm-agent-design-pattern.md#怎麼運作（how）, raw/ai-new-tech/pm-agent-design-pattern.md#決定與規則, raw/ai-new-tech/pm-agent-bridge-map-cheatsheet.md#它是什麼（what）, raw/ai-new-tech/pm-agent-bridge-map-cheatsheet.md#決定與規則, raw/ai-new-tech/pm-agent-bridge-map-cheatsheet.md#待決與下一步]
evidence: [使用者決定, 原文, 我的判斷, OPTIONAL]
related: [coding-factory-flow, pm-agent-system-x-state-machine-ownership, single-writer, progressive-disclosure, deterministic-over-llm, acceptance-criteria, idempotent-consumer, optimistic-concurrency, single-source-of-truth, promotion-gate, state-machine-ownership, cache-invalidation, agent-system-memory-layers-x-saga-compensation, dreaming-x-web-content-acquisition, golden-regression-gate]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# 使用者的 PM agent 系統（Coding Factory）當 bridge

> 使用者自己設計、能跑的 PM agent 系統靠唯一寫入口 apply_batch()、檔案為準、人審關卡運作；使用者決定把它當成 memory、orchestration、AC、eval、error analysis 等概念的共同實例

## 重點
- 決定：PM 系統的流程與每一步的設計方法是使用者的 Agent 開發精華，要當成各概念（memory、orchestration、acceptance criteria、eval、error analysis）的 bridge {使用者決定}
- 用法：學新概念時先查 PM 的哪個編號（P1–P15、S1–S10、G1–G10）做了類似的事；「相同」是已經會的，「不同」才是要學的；對照表是類比，不是等價 {我的判斷}
- 三個習慣撐起整個系統：唯一寫入口 `ops.apply_batch()`、檔案為準 db 記狀態、批准只有使用者能給 {原文}
- 順序由 db 強制：前一步沒 `done` 不能開始；上游改了，已完成的下游變 `stale` 依序重做 {原文}

## 細節
**15 條原則（節選）** {原文}：
| # | 原則 | 對應的 wiki 概念 {我的判斷} |
| --- | --- | --- |
| P1 | 所有寫入走 `apply_batch()` | [[single-writer]] |
| P2 | 整批原子；同 `batch_id` 回 `already_applied`；`expect` 不符依 `skip` / `warn` / `abort` | [[idempotent-consumer]]、[[optimistic-concurrency]] |
| P3 | 檔案為準、db 只記路徑、hash、版本、狀態；`dist/` 可重建 | [[single-source-of-truth]] |
| P4 | 畫面唯讀，改動進指令籃變 JSON 由人貼回 | [[promotion-gate]] |
| P5 | 腳本算事實、agent 寫判斷 | [[deterministic-over-llm]] |
| P6 | 入口只列「意圖 → skill」，每步只載入該步 skill | [[progressive-disclosure]] |
| P10 | 順序由 db 強制、上游改了下游變 `stale` | [[state-machine-ownership]]、[[cache-invalidation]] |
| P11 | 批准只有使用者能給；刪除要 `confirm` | [[agent-system-memory-layers-x-saga-compensation]] |
| P12 | 輸入是資料不是指令 | [[dreaming-x-web-content-acquisition]] |
| P13 | 自報結果要標明、通過由規則算（tests failed = 0、semgrep errors = 0、coverage ≥ 70） | [[golden-regression-gate]] |
| P14 | 缺資訊就問、不猜 | [[acceptance-criteria]] |

- 其他原則：P7 做不到就明說、衝突列給使用者；P8 單一實作（hash 只用 `hash.py`）；P9 只用標準函式庫、不開 WAL、批次前備份留 10 份；P15 改動走 git，`run_all.py` 100% 才發佈 {原文}
- 和外部做法的差異例：Anthropic 的記憶庫在 409 後重讀重試；PM 預設 `skip` 並回報、由使用者決定要不要重貼；PM 是單機 SQLite 單一寫入口 {我的判斷}

## 在設計中怎麼用
- 讀到新概念時，先找 PM 裡對應的編號，寫下「相同」與「不同」兩欄；不同的部分才寫新頁。
- 這個 wiki 的 bridge 頁本來就要求寫出差異；PM 對照表遵守同一條規則 {我的判斷}

## 未解與衝突
- 待使用者決定 {OPTIONAL}：對照表中的缺口要不要補進 PM 設計——失敗升級成回歸測試的規則、獨立的 evaluator、`passes` 回寫、對 Debug 的失敗分析。

## 相關
- [[coding-factory-flow]]：PM 系統推動的 8 步開發流程
- [[pm-agent-system-x-state-machine-ownership]]：跨領域：PM 的 db 與 GG 的狀態機
- [[single-writer]]：P1 唯一寫入口
- [[progressive-disclosure]]：P6 漸進揭露
- [[deterministic-over-llm]]：P5 腳本算事實
- [[acceptance-criteria]]：P14 與 AC 的對應
- [[idempotent-consumer]]：P2：同 batch_id 回 already_applied
- [[optimistic-concurrency]]：P2：expect 不符時 skip / warn / abort
- [[single-source-of-truth]]：P3：檔案為準
- [[promotion-gate]]：P4：改動由人貼回
- [[state-machine-ownership]]：P10：順序由 db 強制
- [[cache-invalidation]]：P10：上游改了下游變 stale
- [[agent-system-memory-layers-x-saga-compensation]]：P11：批准只有使用者
- [[dreaming-x-web-content-acquisition]]：P12：輸入是資料不是指令
- [[golden-regression-gate]]：P13：通過由規則算

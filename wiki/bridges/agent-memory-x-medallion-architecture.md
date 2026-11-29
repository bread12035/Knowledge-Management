---
id: agent-memory-x-medallion-architecture
title: 記憶四層 ↔ Medallion 的 bronze / silver / gold
type: bridge
summary: 兩邊都是「最底層原樣保留、往上逐層整理、上層可從下層重算」；差別是 medallion 的轉換是確定性程式，記憶層的轉換是 LLM，所以要定期對照下層校正
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/anthropic-agent-memory-guide.md#2, raw/ai-new-tech/anthropic-agent-memory-guide.md#6, raw/ai-new-tech/dream-knowledge-pipeline-pattern.md#5, raw/system-design/medallion-architecture-vs-ssot-comparison.md#Part 1:Medallion Architecture(獎牌架構), raw/system-design/medallion-architecture-vs-ssot-comparison.md#Part 3:兩者比較]
evidence: [原文, 討論結論, 我的判斷]
related: [agent-memory, medallion-architecture, dreaming, llm-wiki, deterministic-over-llm, single-source-of-truth]
status: active
created: 2026-11-29
last_dreamed: 2026-11-29
review_count: 0
next_review: 2026-12-06
---
# 記憶四層 ↔ Medallion 的 bronze / silver / gold

> 兩邊都是「最底層原樣保留、往上逐層整理、上層可從下層重算」；差別是 medallion 的轉換是確定性程式，記憶層的轉換是 LLM，所以要定期對照下層校正

## 對照
| | AI new tech：[[agent-memory]] | System design：[[medallion-architecture]] |
| --- | --- | --- |
| 解決的問題 | session 看不到之後需要什麼，原始紀錄太大不能每次重讀 {原文} | 原始資料不能直接用，清理邏輯會改 {討論結論} |
| 機制 | Transcripts → Notes → Wiki → Injected context；這個 repo 是 `raw/` → `notes/` → `wiki/` → `PRIMER.md` {原文}{我的判斷} | bronze（原樣）→ silver（清理）→ gold（業務聚合）{討論結論} |
| 代價 / 限制 | 表示層要持續運算維護，否則累積錯誤或幻覺 {原文} | 多存一份原始資料；重跑要冪等 {討論結論} |

## 共同原理
- 最底層原樣保留、不改：raw 只有 producer 寫、consumer 不動；bronze 不修改、不刪除 {討論結論}
- 單向流動，上層從下層產生，人不直接改上層：算錯就改邏輯重跑（gold 從 bronze 重算；note 在 raw 變更時整份重產）{討論結論}
- 越往上越小、越貼近使用方式：gold 是業務聚合，injected context 是每個 session 都讀的少量規則 {原文}{討論結論}
- 最底層是「收到了什麼」的 SSOT，不一定是事實的 SSOT：bronze 不保證業務正確，transcript 也可能記錄了錯的推論（[[single-source-of-truth]]）{討論結論}{我的判斷}

## 差異
- Medallion 的每一步是確定性程式，同樣輸入一定得到同樣輸出；記憶層由 LLM 整理，同一份 raw 可能每次寫出不同 note，錯誤也可能在整理時產生 {我的判斷}
- 所以 medallion 靠 data quality 檢查與重跑；記憶層還需要 [[dreaming]] 定期回到原文核對（revisit）{原文}{我的判斷}
- Medallion 的 gold 通常比 silver 小但仍是資料；記憶的最上層要小到放進每個 session 的 context（PRIMER ≤ 4,096 字元）{我的判斷}

## 在設計中怎麼用
- 設計 LLM 知識管線時直接套 medallion 的三條規則：底層不改、單向產生、錯了重跑不手改。
- 能用程式做的轉換（變更偵測、目錄、lint）照 medallion 做成確定性步驟；只有理解與摘要交給 LLM（[[deterministic-over-llm]]）。
- 因為 LLM 轉換不穩定，每一層都要帶回到下層的來源指標（wiki 的 `sources`、note 的 `raw_sha256`），才能核對與重建。

## 相關
- [[agent-memory]]、[[medallion-architecture]]：兩端的細節
- [[dreaming]]：LLM 層的定期校正
- [[llm-wiki]]：wiki 層
- [[deterministic-over-llm]]：哪些轉換交給程式
- [[single-source-of-truth]]：「收到什麼」與「事實」的 SSOT 不同

---
id: postgres-hub
title: 預設一個 Postgres（Postgres as the default hub）
type: decision
summary: 規模小時一個 PostgreSQL 加 extensions 同時當 relational、向量、queue、排程，不為每個需求另養服務
domains: [system-design, ai-new-tech]
sources: [raw/system-design/postgres-hub-hybrid-search-peer-spaced-repetition-pattern.md#為什麼採用這些技術, raw/system-design/postgres-sag-alias-golden-eval-pattern.md#為什麼採用這些技術, raw/system-design/transactional-outbox-lease-reaper-idempotent-consumer-pattern.md#為什麼採用這些技術, raw/system-design/rag-methods-comparison.md#和 SAG 比較, raw/ai-new-tech/structure-of-agent-system.md#6, raw/system-design/case-study-3c-recycling-service-db-selection.md#1, raw/system-design/btree-vs-lsm-tree-db-selection.md#6]
evidence: [使用者決定, 討論結論, 我的判斷]
related: [lease-reaper, hybrid-search-rrf, knowledge-retrieval-design, single-source-of-truth, transactional-outbox, gg-recycling-decisions, btree-vs-lsm, build-vs-buy, read-replica]
status: active
created: 2026-11-18
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 預設一個 Postgres（Postgres as the default hub）

> 規模小時一個 PostgreSQL 加 extensions 同時當 relational、向量、queue、排程，不為每個需求另養服務

## 重點
- 預設用一個 PostgreSQL 加 extensions 同時當 relational / jsonb、pgvector、queue、排程，不為每個需求另外申請服務 {使用者決定}
- 個人知識庫量小（幾千筆），多養 Redis、向量 DB、排程器的維運成本大於收益 {討論結論}
- 事件量不大時用 Postgres queue 不另養 Kafka / Redis：一個 DB、一個備份，事件與業務資料可共用 transaction（[[transactional-outbox]]）{討論結論}
- SAG 檢索的 event、entity、alias、向量、全文都放同一個 Postgres，資料量幾萬筆不另養 graph DB {討論結論}
- 規模到百萬筆、多人時才考慮拆出專用向量 DB 或獨立 queue {我的判斷}

## 細節
- 對應工具：queue 用 `FOR UPDATE SKIP LOCKED`（[[lease-reaper]]）、全文用 `tsvector`、向量用 `pgvector`（HNSW / IVFFlat）、排程用 `pg_cron` {討論結論}{我的判斷}
- 選 DB 先列設計依賴的保證（CAS、多筆同 transaction、唯一鍵、領單佇列、跨表查詢），比比較功能清單更準（[[gg-recycling-decisions]]）{討論結論}
- 寫入量大才考慮 LSM 系（Cassandra、RocksDB），先避開它的 compaction 調參成本（[[btree-vs-lsm]]）{討論結論}
- B-tree 只處理相等與大小比較；embedding 相似度要 pgvector 的索引 {討論結論}

## 在設計中怎麼用
- 新服務先問「Postgres 做得到嗎」；需要拆出去時，寫下觸發條件（資料量、併發寫入、多機存取）。
- 與使用者 agent system 的 scale-out 一致：先 SQLite、再共用 DB、最後外部 DB，並行寫入變多是升級訊號。

## 相關
- [[lease-reaper]]、[[transactional-outbox]]：Postgres 當 queue
- [[hybrid-search-rrf]]、[[knowledge-retrieval-design]]：Postgres 當檢索
- [[single-source-of-truth]]：Postgres 當 SSOT
- [[gg-recycling-decisions]]：案例決定主資料用 Postgres 加 `jsonb`，依賴 CAS、SKIP LOCKED、同 transaction 多表
- [[btree-vs-lsm]]：什麼時候才需要 LSM 系
- [[build-vs-buy]]：Postgres 能做的先用 Postgres
- [[read-replica]]：讀變成瓶頸時的下一步

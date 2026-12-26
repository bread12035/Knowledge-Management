---
source_project: system design & code style
source_file: claude/index.md
title: index：system design & coding style 文件目錄
first_exported: 2026-12-27
updated: 2026-12-27
---
# index：system design & coding style 文件目錄

更新日期：2026-12-24。共 94 份文件（不含本檔）。

## 怎麼用
- Step 1：依問題找分類。
- Step 2：只打開相關的文件。
- Step 3：找不到，再用搜尋。
- 新增、修改、合併筆記時，同步改這份目錄。一份文件一行，只放一個分類。

格式：`檔名`：解決什麼問題。
檔名省略 `.md`。除非寫出完整路徑，檔案都在 `claude/`。
「整合範例」是把幾個舊概念合成一個實作的文件。

## 常見問題從哪裡開始
- 事件不要丟、不要重做：第 2 類的 `reliable-event-delivery-…`。
- 兩個人改同一份資料：第 5 類的 `pessimistic-lock-vs-occ-cas-comparison`。
- 到時間才做事：第 3 類的 `event-trigger-cronjob-vs-db-polling-…`。
- 選哪個元件或工具：第 1 類的 `system-design-component-cheatsheet`。
- 完整案例從頭看：第 13 類的 `…system-design-catalog`。

## 1. 總覽與教材
- `system-design-component-cheatsheet`：需要某個元件時，用什麼現成方案、要不要自建。
- `designed-to-scale-outline.md`（根目錄）：Designed to Scale 課程的 40 課標題，只有前兩課有重點。
- `designed-to-scale-part1.md`（根目錄）：擴充、快取、資料庫、交易、通訊、事件。
- `designed-to-scale-part2.md`（根目錄）：安全、測試、部署、HLD/LLD、經典設計題。
- `designed-to-scale-part3.md`（根目錄）：症狀對照表（什麼壞了、為什麼、怎麼修）、設計面試步驟。

## 2. 事件可靠傳遞（outbox、去重、重送、補償）
- `reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern`：上游不丟、下游只生效一次，整條鏈。
- `transactional-outbox-lease-reaper-idempotent-consumer-pattern`：outbox 加 lease、reaper、去重的整合範例。
- `outbox-separate-table-vs-business-table-flag-comparison`：outbox 用獨立表，還是業務表加欄位。
- `case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time`：DB 和 queue 不能同時成功（dual write）。
- `webhook-idempotent-worker-outbox-pattern`：整合範例。收外部 webhook：驗簽章、用事件 ID 去重、傳輸與業務分開。它的「只在 Gateway 驗證」已被第 9 類的每層驗證決定取代。
- `saga-vs-transaction-compensation-comparison`：Saga 入門。跨多個 DB 時用補償代替 rollback，代價是別人看得到中間狀態。
- `saga-outbox-idempotent-escalation-checkout-pattern`：整合範例。結帳流程中補償、重送、補償失敗通知人。

## 3. 事件驅動架構與觸發方式
- `event-driven-mediator-vs-broker-topology-comparison`：誰決定下一步。
- `mediator-progress-reply-queue-vs-task-table-comparison`：mediator 派工收結果，走 queue 還是 task table。
- `pubsub-vs-nats-jetstream-comparison`：Pub/Sub 的 topic、subscription、ack/nack、push/pull，和 NATS 差在哪。
- `case-study-3c-recycling-service-event-vs-api`：交接點用 API 還是 event。
- `webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison`：下游怎麼知道有事要做。
- `event-trigger-cronjob-vs-db-polling-notify-deadline-comparison`：怎麼發現「該做事了」：兩個 cronjob、LISTEN/NOTIFY、pg_cron 掃表、睡到下一個 deadline。

## 4. 排程、逾期、監控、告警
- `scanner-executor-timingwheel-nooa-pattern`：整合範例。Scanner 更新排程表，Executor 用 min-heap 準時觸發。
- `order-payment-deadline-hold-ttl-reaper-pattern`：得標後逾期未付款怎麼收尾，付款和取消同時發生誰贏。
- `dunning-retry-webhook-idempotent-timingwheel-pattern`：扣款失敗的重試排程。
- `data-freshness-watchdog-scanner-marker-golden-pattern`：資料沒準時到，怎麼發現。
- `pagerduty-escalation-chatops-runbook-pattern`：整合範例。沒人回應就升級通知，加結構化查 runbook。它的「只在 Gateway 驗證」已被第 9 類的每層驗證決定取代。

## 5. 並行控制（鎖、版本、分流）
- `pessimistic-lock-vs-occ-cas-comparison`：先鎖還是寫入時檢查，各自什麼時候用。
- `crdt-replica-merge-gcounter-orset-concepts`：副本各自寫入、不先確認，之後怎麼合併成一致；什麼資料不能這樣做。
- `lost-update-lock-vs-version-check-single-pod-pattern`：舊 event 蓋掉新結果。lock 和 version check 為什麼都要。
- `partition-by-key-hash-routing-vs-locks-comparison`：同一個 key 固定給同一個 worker，不用鎖。分區 hash 和版本 hash 的差別。
- `versioned-write-gcs-generation-precondition-pattern`：兩個 pod 寫同一個 GCS 檔。
- `case-study-3c-recycling-service-sequential-vs-worker-pool`：一個或多個 worker，怎麼不搶同一張單。
- `asyncio-vs-multi-thread-io-bound-service-comparison`：等 I/O 的服務用 thread pool 還是 asyncio。

## 6. 資料庫、儲存引擎、資料架構
- `btree-vs-lsm-tree-db-selection`：讀多或寫多，選哪種引擎。含 compaction 和 Bloom filter。
- `db study - lsm-memtable-wal-write-path-concepts`：LSM 怎麼寫得快又不掉資料。
- `db study - read-replica-primary-replica-read-write-splitting-pattern`：讀取太多時分給複本。
- `db study - uuid-random-vs-time-ordered-id-btree-comparison`：ID 怎麼影響寫入效能。
- `wal-write-ahead-log-vs-ssot-comparison`：當機不掉資料，對比誰說了算。
- `medallion-architecture-vs-ssot-comparison`：bronze/silver/gold 分層。
- `single-source-of-truth-postgres-gcs-release-pattern`：prompt 在 Postgres 編輯，整組發布到 GCS，用指標切版本。
- `data-contract-layers-semantics-quality-evolution-concepts`：欄位型別沒變但意思變了，怎麼擋。合約四層。
- `data-contract-enforcement-checkpoints-schema-registry-pattern`：合約在哪三個點檢查。
- `trino-gateway-oidc-watermark-pattern`：查詢入口、登入、資料完成標記。

## 7. 搜尋與 RAG
- `rag-methods-comparison`：RAG、LLM wiki、LightRAG、SAG、摘要分層、index.md。
- `db-study-elasticsearch-inverted-index-bm25-vector-search-concepts`：關鍵字與向量搜尋。
- `db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts`：向量搜尋怎麼建索引。
- `db-study-hybrid-search-recall-improvement-methods-comparison`：怎麼提高命中率。
- `rrf-score-fusion-reranker-hybrid-search-concepts`：兩份排名怎麼合併（RRF），什麼時候改用聯集加 reranker。
- `postgres-hub-hybrid-search-peer-spaced-repetition-pattern`：單一 Postgres 做筆記搜尋與複習排程。
- `postgres-sag-alias-golden-eval-pattern`：整合範例。同一個東西兩種寫法（TSMC、台積電）怎麼查到。
- `structured-rag-golden-eval-hexagonal-pattern`：整合範例。表格類知識用 text-to-SQL 查，用 golden dataset 擋退步。

## 8. 快取與高流量案例
- `cache-invalidation-stampede-penetration-layers-pattern`：DB 更新後怎麼刪快取、熱門 key 過期、查不存在的資料、快取分層。
- `case-study-flash-sale-space-based-pattern`：限量特賣，讀寫放記憶體。
- `flash-sale-scheduled-release-pointer-saga-rollback-pattern`：整合範例。定時開賣，整組價格一起生效，失敗退回上一版。
- `seat-hold-cas-timingwheel-outbox-ticketing-pattern`：整合範例。搶座位不超賣，逾期釋放，付款後出票。
- `system design case study - going-going-gone-auction-system-flow-pattern`：拍賣系統整體流程。

## 9. 身分與授權（AuthN / AuthZ）
- `authn-authz-every-layer-verifies-decision`：已決定。每一層都自己做 AuthN 和 AuthZ，不信上一層。
- `crypto-auth-concepts-cheatsheet`：密碼學與認證名詞速查。
- `password-hash-salt-storage-concepts`：密碼怎麼存。
- `oauth-oidc-keycloak-sso-concepts`：OAuth、OIDC、SSO、Keycloak 的關係。
- `oidc-two-stage-login-token-flow-pattern`：登入與發 token 兩階段。
- `passkey-webauthn-oidc-login-method-concepts`：不用密碼的登入。
- `jwt-structure-jwks-verification-concepts`：API 怎麼自己驗 token。
- `bff-keycloak-authn-trust-links-pattern`：瀏覽器、BFF、Keycloak、DB 的信任關係。
- `mcp-authn-architecture-and-server-build-pattern`：MCP server 的登入與建置。
- `authz-role-sharing-policy-pep-pdp-concepts`：誰能對什麼做什麼。
- `agent-least-privilege-delegation-concepts`：agent 代替使用者時的權限。

## 10. Agent 系統
- `always-on-agent-event-inbox-session-outbox-loop-concepts`：常駐 agent 的基本閉環。
- `agent-session-lane-per-session-sequential-cross-session-parallel-pattern`：多個事件同時進來的順序。
- `always-on-agent-operation-tool-tier-memory-auth-pattern`：維運 agent 能自己做到哪裡。
- `always-on-agent-coordinator-mediator-usage-deviation-pattern`：用量偏離時派 agent 查原因。
- `claude-projects-coordinator-thread-handoff-concepts`：一個 agent 派工給多個 thread。
- `scheduled-task-session-bound-vs-fresh-session-comparison`：排程任務回原 session 還是開新的。

## 11. 介面、網頁取得、流量
- `interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a`：各種介面協定解決什麼。
- `web-fetch-crawler-api-browser-agent-comparison`：agent 怎麼讀網頁。
- `http-api-vs-html-curl-cloudflare-bot-policy`：請求為什麼被網站擋。
- `url-shortener-redirect-dns-domain-concepts`：短網址怎麼轉址和計算點擊，DNS 做什麼、不做什麼。
- `onprem-to-gcp-traffic-flow-dns-proxy-gateway-mesh-pattern`：企業內網到 GCP 的流量路徑。

## 12. 工作專案流程交接
- `earnings-transcript-gcp-to-onprem-handover-pattern`：逐字稿流程。GCS 之後的共用步驟寫在這份。
- `earnings-video2text-gcp-to-onprem-handover-pattern`：財報會影片轉文字（YouTube、Gemini、Claude），只寫 GCP 側差異。
- `earnings-pre-earnings-gcp-to-onprem-handover-pattern`：財報前處理流程，資料靠 web search 與 web fetch。

## 13. 回收服務案例（3C recycling service）
事件與並行兩篇在第 2、3、5 類。欄位、SQL 和後續修正以 database schema design 那份為準。
- `case-study-3c-recycling-service-system-design-catalog`：本案例的決定總表。先看這份。
- `case-study-3c-recycling-service-workflow-to-module-and-state`：主文件。流程切成模組、狀態機、狀態唯一寫入者、測試介面。
- `case-study-3c-recycling-service-database-schema-design`：五張表、轉換表當 SSOT、fencing token。
- `case-study-3c-recycling-service-db-selection`：為什麼用 Postgres，不用 MongoDB 或 JSON 檔。
- `case-study-3c-recycling-service-authn-authz`：權限＝角色＋範圍＋目前狀態，worker 用服務帳號。
- `case-study-3c-recycling-service-audit-log`：每次狀態轉換由 DB trigger 記下誰、何時、為什麼。
- `case-study-3c-recycling-service-exception-handling`：檢查後價格不符的支線。例外要和狀態一起設計。

## 14. 開發工具、部署、前端
- `git-merge-squash-rebase-ff-comparison`：分支怎麼合併。
- `k8s-pvc-shared-model-mount-concepts`：多個 pod 共用模型檔。
- `price-watch-tiered-fetch-cas-outbox-freshness-pattern`：價格監控整合範例。
- `web-game-webgpu-rendering-asset-loading-concepts`：網頁遊戲渲染與素材。
- `web-game-client-storage-cache-save-concepts`：網頁遊戲的檔案和進度存在哪裡，為什麼會被清掉。

## 15. Playbook（案例練習的整理）
- `playbook/index.md`：有哪些 playbook。
- `playbook/3c-recycling-service.md`：回收服務案例的背景、需求、設計目的、知識點。
- `playbook/flash-sale-space-based.md`：限量特賣案例的背景、需求、設計目的、知識點。
- `playbook/going-going-gone-auction.md`：拍賣案例的背景、需求、設計目的、知識點。

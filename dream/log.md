# Dreaming Log

每次 dreaming 執行一筆，新的在上。格式見 `prompts/dream.md` §7。

## 2026-12-27 weekly
- raw：預期 60（new 59、changed 1），處理 15，失敗 0，留待下次 45（上限 15；先處理上週留下的 29 份中的 15 份，本週新進 30 份與 changed 的 ensemble-methods-bias-variance 留待下次。留待下次：always-on-agent-primitives-concepts、gary-chen-grok-bots-dr-eggbot-v2、magentic-orchestration-concepts、memory-agent-answer-cache-concepts、openviking-concepts、openviking-l0-l1-improvement-pattern、openviking-retrieval-concepts、product-eval-vs-software-verification-concepts、rag-bagging-retrieval-cascade-pattern、session-next-page-recommendation-pattern、single-vs-multi-agent-decision-pattern、software-factory-skills-cheatsheet、agent-least-privilege-delegation-concepts、agent-session-lane-per-session-sequential-cross-session-parallel-pattern、always-on-agent-coordinator-mediator-usage-deviation-pattern、always-on-agent-event-inbox-session-outbox-loop-concepts、always-on-agent-operation-tool-tier-memory-auth-pattern、authz-role-sharing-policy-pep-pdp-concepts、case-study-flash-sale-space-based-pattern、claude-index、claude-projects-coordinator-thread-handoff-concepts、crdt-replica-merge-gcounter-orset-concepts、data-contract-enforcement-checkpoints-schema-registry-pattern、data-contract-layers-semantics-quality-evolution-concepts、designed-to-scale-outline、designed-to-scale-part1、designed-to-scale-part2、designed-to-scale-part3、event-driven-mediator-vs-broker-topology-comparison、jwt-structure-jwks-verification-concepts、mediator-progress-reply-queue-vs-task-table-comparison、oidc-two-stage-login-token-flow-pattern、order-payment-deadline-hold-ttl-reaper-pattern、outbox-separate-table-vs-business-table-flag-comparison、passkey-webauthn-oidc-login-method-concepts、password-hash-salt-storage-concepts、playbook-3c-recycling-service、playbook-flash-sale-space-based、playbook-going-going-gone-auction、playbook-index、system-design-case-study-going-going-gone-auction-system-flow-pattern、url-shortener-redirect-dns-domain-concepts、web-game-client-storage-cache-save-concepts、web-game-webgpu-rendering-asset-loading-concepts、ensemble-methods-bias-variance）
- notes：新增 ai-evals-component-level-concepts、ai-evals-error-analysis-concepts、ai-evals-for-ai-agent-system-overview、ai-evals-llm-judge-concepts、ai-evals-rubric-concepts、ai-evals-why-hard-to-evaluate-concepts、paired-test-flow-pattern、paired-test-statistic-concepts-cheatsheet、hnsw-ann-vector-search-concepts、db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts、db-study-elasticsearch-inverted-index-bm25-vector-search-concepts、db-study-hybrid-search-recall-improvement-methods-comparison、db-study-lsm-memtable-wal-write-path-concepts、db-study-read-replica-primary-replica-read-write-splitting-pattern、db-study-uuid-random-vs-time-ordered-id-btree-comparison（15 個 subagent 平行抽取，只傳路徑；逐一檢查格式與 sha256 後 mark）；更新 無
- wiki：新增 component-level-evals、eval-rubric、llm-judge-calibration、vector-index-ann、inverted-index-bm25、recall-improvement、read-replica、time-ordered-id、component-level-evals-x-recall-improvement；更新 ai-evaluation、error-analysis-loop、paired-test、btree-vs-lsm（實質修改）；grader-alignment、two-layer-judge-check、hybrid-search-rrf、write-ahead-log、eval-criteria-checkers、single-writer、contextual-chunk-index、retrieval-sufficiency-evaluator、reflection-qa、partition-by-key、knowledge-retrieval-design、dimension-reduction、ontology-knowledge-graph、postgres-hub、cache-invalidation、deterministic-over-llm、acceptance-criteria（只加連結，含新頁的孤兒修正）；合併/取代 無
- bridges：新增 component-level-evals-x-recall-improvement；候選 5 筆（新增 0；pending 2 不變：grader-alignment ↔ watchdog evaluator、防洩漏 ↔ 測試資料隔離，SD 側仍缺頁）
- revisit：golden-regression-gate、hybrid-search-rrf、identity-and-access、mcp-server-auth、optimistic-concurrency-x-pessimistic-lock、rerank-strategies、rerank-strategies-x-hybrid-search-rrf、scheduled-task-modes、seat-hold、single-source-of-truth、skill-state-x-scheduled-task-modes、state-transition-authz、trigger-audit-log、two-layer-judge-check、versioned-write、agent-memory、agent-system-memory-layers-x-saga-compensation、event-log-current-state、harness2、injected-context（19 頁核對無誤；trigger-audit-log 例子數字改為原文的 NT$7,500 → NT$7,000，review_count 歸 0）；related 重算：新增 1 條、移除 0 條（rerank-strategies +1 recall-improvement）
- 留待下次：6 天內到期約 89 頁，本次 revisit 20；step 2 實質修改 4 頁與新頁 9 頁排到 2027-01-03
- PRIMER：更新日期；加 3 條原則（component-level-evals / recall-improvement、eval-rubric / llm-judge-calibration、read-replica）（2,891 字元）
- 週報：review/2026-W52.md
- lint：0 errors，0 warnings；wiki/raw 0.32；conflict 0 頁
- 待使用者處理：judge 校準筆數（OPTIONAL）；paired test artifact 的計算與樣式（OPTIONAL）；「反向搜尋」是否指 percolator；PM 系統對照表缺口；coding factory 要接哪一頁；GG 案例設計決定是否為使用者決定；queue 後 worker 的身份傳遞；D3 軟性認領缺到期時間；earnings 與 SSOT 的待確認事實

## 2026-12-20 weekly
- raw：預期 44（new 44、changed 0），處理 15，失敗 0，留待下次 29（上限 15；先處理上週留下的 15 份，本週新進的 29 份全部留到下次：ai-evals-component-level-concepts、ai-evals-error-analysis-concepts、ai-evals-for-ai-agent-system-overview、ai-evals-llm-judge-concepts、ai-evals-rubric-concepts、ai-evals-why-hard-to-evaluate-concepts、always-on-agent-primitives-concepts、gary-chen-grok-bots-dr-eggbot-v2、hnsw-ann-vector-search-concepts、magentic-orchestration-concepts、openviking-concepts、openviking-l0-l1-improvement-pattern、openviking-retrieval-concepts、paired-test-flow-pattern、paired-test-statistic-concepts-cheatsheet、session-next-page-recommendation-pattern、single-vs-multi-agent-decision-pattern、software-factory-skills-cheatsheet、db-study-ann-index-hnsw-vs-brute-force-vector-search-concepts、db-study-elasticsearch-inverted-index-bm25-vector-search-concepts、db-study-hybrid-search-recall-improvement-methods-comparison、db-study-lsm-memtable-wal-write-path-concepts、db-study-read-replica-primary-replica-read-write-splitting-pattern、db-study-uuid-random-vs-time-ordered-id-btree-comparison、designed-to-scale-outline、designed-to-scale-part1、designed-to-scale-part2、designed-to-scale-part3、url-shortener-redirect-dns-domain-concepts）
- notes：新增 acceptance-criteria-concepts、coding-factory-flow-pattern、error-analysis-and-red-team-pattern、eval-criteria-and-checkers-cheatsheet、eval-standard-setting-pattern、meta-harness-vs-harness2-comparison、pm-agent-bridge-map-cheatsheet、pm-agent-design-pattern、regression-tasks-vs-test-set-concepts、asyncio-vs-multi-thread-io-bound-service-comparison、event-trigger-cronjob-vs-db-polling-notify-deadline-comparison、interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a、lost-update-lock-vs-version-check-single-pod-pattern、wal-write-ahead-log-vs-ssot-comparison、webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison（15 個 subagent 平行抽取，只傳路徑；逐一檢查格式與 sha256 後 mark）；更新 無
- wiki：新增 pm-agent-system、coding-factory-flow、acceptance-criteria、eval-criteria-checkers、red-team-eval、meta-harness、lost-update、asyncio-vs-threads、write-ahead-log、interface-protocols、downstream-trigger-modes、pm-agent-system-x-state-machine-ownership、red-team-eval-x-every-layer-authn-authz；更新 ai-evaluation、primary-guardrail-gate、error-analysis-loop（實質修改）；harness2、golden-dataset、versioned-write、pessimistic-lock、event-driven-timer、transactional-outbox、mcp-server-auth、single-source-of-truth、btree-vs-lsm、trigger-audit-log、earnings-gcp-onprem-handover、state-machine-ownership、every-layer-authn-authz（只加連結，含新頁的孤兒修正）；合併/取代 無
- bridges：新增 pm-agent-system-x-state-machine-ownership、red-team-eval-x-every-layer-authn-authz；候選 5 筆（新增 0；pending 2 不變：grader-alignment ↔ watchdog evaluator、防洩漏 ↔ 測試資料隔離，SD 側仍缺頁）
- revisit：contextual-chunk-index、golden-dataset、knowledge-retrieval-design、single-writer、km-dreaming-design、completion-marker、cuped、dreaming、earnings-gcp-onprem-handover、golden-dataset-x-golden-regression-gate、idempotent-consumer、llm-wiki-x-knowledge-retrieval-design、skill-state-x-event-log-current-state、agent-memory-x-medallion-architecture、agent-orchestration-patterns、event-driven-timer、event-vs-api、every-layer-authn-authz、exception-state-branch、gateway-authn-service-authz（20 頁核對無誤，只改連結）；related 重算：新增 3 條、移除 0 條（idempotent-consumer、completion-marker 各 +1 downstream-trigger-modes；single-writer +1 pm-agent-system；另補 dreaming「相關」段漏列 4 條）
- 留待下次：6 天內到期 79 頁，本次 revisit 20；step 2 實質修改 3 頁與新頁 13 頁排到 2026-12-27
- PRIMER：更新日期；加 pm-agent-system 決定與 3 條原則（lost-update、downstream-trigger-modes、acceptance-criteria / red-team bridge）（2,667 字元）
- 週報：review/2026-W51.md
- lint：0 errors，0 warnings；wiki/raw 0.32；conflict 0 頁
- 待使用者處理：PM 系統對照表的缺口要不要補；coding factory 要接哪一頁；GG 案例設計決定是否為使用者決定；queue 後 worker 的身份傳遞；D3 軟性認領缺到期時間；earnings 與 SSOT 的待確認事實（新增 event calendar 的待決項）

## 2026-12-13 weekly
- raw：預期 30（new 29、changed 1），處理 15，失敗 0，留待下次 15（上限 15；先處理上週留下的 11 份與 changed 的 pessimistic-lock-vs-occ-cas-comparison。changed 原文只補了 partition 連結，和本批的 partition 原文一起處理，所以沒有嚴格照「new 優先」）：acceptance-criteria-concepts、coding-factory-flow-pattern、error-analysis-and-red-team-pattern、eval-criteria-and-checkers-cheatsheet、eval-standard-setting-pattern、meta-harness-vs-harness2-comparison、pm-agent-bridge-map-cheatsheet、pm-agent-design-pattern、regression-tasks-vs-test-set-concepts、asyncio-vs-multi-thread-io-bound-service-comparison、event-trigger-cronjob-vs-db-polling-notify-deadline-comparison、interface-protocol-concepts-jinja-openapi-graphql-mcp-a2a、lost-update-lock-vs-version-check-single-pod-pattern、wal-write-ahead-log-vs-ssot-comparison、webhook-vs-cronjob-polling-vs-scanner-executor-downstream-comparison
- notes：新增 case-study-3c-recycling-service-database-schema-design、case-study-3c-recycling-service-db-selection、btree-vs-lsm-tree-db-selection、crypto-auth-concepts-cheatsheet、git-merge-squash-rebase-ff-comparison、k8s-pvc-shared-model-mount-concepts、system-design-component-cheatsheet、ontology-hands-on-examples、ensemble-methods-bias-variance、dimension-reduction-pca-umap-lora、bootstrap-and-question-difficulty-distribution、partition-by-key-hash-routing-vs-locks-comparison、reliable-event-delivery-upstream-outbox-to-downstream-idempotent-consumer-end-to-end-pattern、saga-vs-transaction-compensation-comparison；更新 pessimistic-lock-vs-occ-cas-comparison（整份重產，新增 partition by key 與選擇規則，無推翻）（15 個 subagent 平行抽取，只傳路徑；逐一檢查格式與 sha256 後 mark）
- wiki：新增 ensemble-bias-variance、bootstrap-confidence-interval、dimension-reduction、ontology-guided-query、partition-by-key、btree-vs-lsm、git-merge-strategies、shared-model-pvc、build-vs-buy、ontology-guided-query-x-mcp-server-auth、agent-orchestration-patterns-x-partition-by-key；更新 reliable-event-processing、saga-compensation、pessimistic-lock、oauth-oidc、gg-recycling-decisions、gg-recycling-case-study、worker-pool-claim、transactional-outbox、state-machine-ownership、postgres-hub（實質修改）；ontology-knowledge-graph、golden-dataset、paired-test、agent-orchestration-patterns、mcp-server-auth、single-writer、knowledge-retrieval-design、contextual-chunk-index、optimistic-concurrency、km-dreaming-design、single-source-of-truth、build-vs-buy（只加連結，含 3 個新頁的孤兒修正）；合併/取代 無
- bridges：新增 ontology-guided-query-x-mcp-server-auth、agent-orchestration-patterns-x-partition-by-key；候選 5 筆（新增 0；pending 2 不變）
- revisit：lease-reaper、ai-evaluation、bff-token-handler、cache-invalidation、deterministic-over-llm、dreaming-x-web-content-acquisition、grader-alignment、injected-context-x-cache-invalidation、medallion-architecture、primary-guardrail-gate、progressive-disclosure、promotion-gate、pubsub-delivery、reflection-qa、retrieval-sufficiency-evaluator、skill-state、web-content-acquisition、worker-monitor-split、agent-harness-design、agent-system-memory-layers（20 頁核對無誤，只改連結）；related 重算：新增 13 條、移除 0 條（ai-evaluation +2；bff-token-handler、cache-invalidation、deterministic-over-llm、dreaming-x-web-content-acquisition、injected-context-x-cache-invalidation、primary-guardrail-gate、promotion-gate、pubsub-delivery、reflection-qa、retrieval-sufficiency-evaluator、worker-monitor-split 各 +1；另補 agent-system-memory-layers「相關」段漏列 1 條）
- PRIMER：更新日期；加 build-vs-buy 與 2 條原則（2,361 字元）
- 週報：review/2026-W50.md
- lint：0 errors，0 warnings；wiki/raw 0.35；conflict 0 頁
- 待使用者處理：GG 案例設計決定是否為使用者決定；queue 後 worker 的身份傳遞；D3 軟性認領缺到期時間；earnings 與 SSOT 的待確認事實
- 備註：第一個 commit 寫 log 時編碼錯誤，把 `dream/log.md` 清空後推送；第二個 commit 從前一版還原全部紀錄並補上本筆

## 2026-12-06 weekly
- raw：預期 26，處理 15，失敗 0，留待下次 11（上限 15：case-study-3c-recycling-service-database-schema-design、case-study-3c-recycling-service-db-selection、btree-vs-lsm-tree-db-selection、crypto-auth-concepts-cheatsheet、git-merge-squash-rebase-ff-comparison、k8s-pvc-shared-model-mount-concepts、system-design-component-cheatsheet、ontology-hands-on-examples、ensemble-methods-bias-variance、dimension-reduction-pca-umap-lora、bootstrap-and-question-difficulty-distribution）
- notes：新增 authn-authz-every-layer-verifies-decision、versioned-write-gcs-generation-precondition-pattern、rrf-score-fusion-reranker-hybrid-search-concepts、rerank-pointwise-pairwise-listwise、pointwise-pairwise-two-layer-check-design、agent-seven-orchestration-patterns、scheduled-task-session-bound-vs-fresh-session-comparison、case-study-3c-recycling-service-{system-design-catalog, transactional-outbox-two-infra-update-at-the-same-time, authn-authz, exception-handling, sequential-vs-worker-pool, workflow-to-module-and-state, event-vs-api, audit-log}（15 個 subagent 平行抽取，只傳路徑；逐一檢查格式與 sha256 後 mark）；更新 無
- wiki：新增 every-layer-authn-authz、gg-recycling-case-study、gg-recycling-decisions、state-machine-ownership、worker-pool-claim、state-transition-authz、trigger-audit-log、exception-state-branch、event-vs-api、versioned-write、scheduled-task-modes、rerank-strategies、two-layer-judge-check、agent-orchestration-patterns、rerank-strategies-x-hybrid-search-rrf、skill-state-x-scheduled-task-modes；更新 gateway-authn-service-authz（CONFLICT 依使用者決定解決，「後面不必重驗」標為已取代，status 改回 active）、identity-and-access、mcp-server-auth、hybrid-search-rrf、transactional-outbox、optimistic-concurrency-x-pessimistic-lock（實質修改）；lease-reaper、reliable-event-processing、grader-alignment、knowledge-retrieval-design、skill-state、agent-harness-design、km-dreaming-design（只加連結）；合併/取代 無
- bridges：新增 rerank-strategies-x-hybrid-search-rrf、skill-state-x-scheduled-task-modes；候選 5 筆（新增 0；pending 2 不變：grader-alignment ↔ watchdog evaluator、防洩漏 ↔ 測試資料隔離，SD 側仍缺頁）
- revisit：agent-system-memory-layers-x-saga-compensation、event-driven-timer、event-log-current-state、golden-regression-gate、harness2、injected-context、llm-wiki、memory-salience、ontology-knowledge-graph、ontology-knowledge-graph-x-knowledge-retrieval-design、optimistic-concurrency、paired-test、pass-by-reference、pessimistic-lock、postgres-hub、saga-compensation、seat-hold、single-source-of-truth、agent-memory、agent-memory-x-medallion-architecture（20 頁核對無誤，只改連結）；related 重算：新增 13 條、移除 0 條（agent-system-memory-layers-x-saga-compensation +1、event-log-current-state +2、golden-regression-gate +1、harness2 +1、llm-wiki +1、optimistic-concurrency +1、paired-test +1、pass-by-reference +1、pessimistic-lock +1、postgres-hub +1、saga-compensation +1、seat-hold +1、single-source-of-truth +1；另補 injected-context、seat-hold 的「相關」段漏列各 1 條）
- 留待下次：6 天內到期 51 頁，本次 revisit 20；step 2 實質修改 6 頁重排到 2026-12-13
- PRIMER：更新日期；加主題入口 gg-recycling-case-study；gateway 決定改寫為 every-layer-authn-authz；加 2 條原則（2,168 字元）
- 週報：review/2026-W49.md
- lint：0 errors，0 warnings；wiki/raw 0.34；conflict 0 頁
- 待使用者處理：GG 案例「設計決定紀錄」是否為使用者決定（目前標討論結論）；queue 後 worker 的身份傳遞（決定 §8 未設計）；D3 軟性認領缺到期時間；earnings 與 SSOT 的待確認事實

## 2026-11-29 weekly
- raw：預期 10，處理 10，失敗 0，留待下次 0
- notes：新增 contextualize-faq-index-plan、dream-knowledge-pipeline-pattern、evaluator-reflection-qa-few-shot-plan、reflection-qa-qq-retrieval-rerank-evaluator-plan、bff-keycloak-authn-trust-links-pattern、cache-invalidation-stampede-penetration-layers-pattern、mcp-authn-architecture-and-server-build-pattern、medallion-architecture-vs-ssot-comparison、oauth-oidc-keycloak-sso-concepts、pubsub-vs-nats-jetstream-comparison（10 個 subagent 平行抽取，只傳路徑；逐一檢查格式與 sha256 後 mark）；更新 無
- wiki：新增 identity-and-access、oauth-oidc、bff-token-handler、mcp-server-auth、cache-invalidation、pubsub-delivery、medallion-architecture、reflection-qa、contextual-chunk-index、retrieval-sufficiency-evaluator、injected-context-x-cache-invalidation、agent-memory-x-medallion-architecture；更新 gateway-authn-service-authz（CONFLICT）、km-dreaming-design、golden-dataset、grader-alignment、knowledge-retrieval-design、ai-evaluation、reliable-event-processing、dreaming-x-web-content-acquisition、deterministic-over-llm（實質修改）；idempotent-consumer、lease-reaper、single-source-of-truth、injected-context、agent-memory、hybrid-search-rrf、earnings-gcp-onprem-handover（只加連結）；合併/取代 無
- bridges：新增 injected-context-x-cache-invalidation、agent-memory-x-medallion-architecture；候選 5 筆（新增 1：防洩漏 ↔ 測試資料隔離；grader-alignment 候選仍 pending，SD 側缺頁）
- revisit：primary-guardrail-gate、progressive-disclosure、skill-state、worker-monitor-split、cuped、golden-dataset-x-golden-regression-gate、skill-state-x-event-log-current-state、promotion-gate、single-writer、transactional-outbox、agent-memory、dreaming、llm-wiki-x-knowledge-retrieval-design、agent-harness-design、agent-system-memory-layers、completion-marker、earnings-gcp-onprem-handover、error-analysis-loop、idempotent-consumer（19 頁核對無誤）；web-content-acquisition（`<source>:blocked` 改為原文的 `fetch:blocked`，review_count 歸 0）
- 留待下次：6 天內到期 50 頁，本次 revisit 20，另有 9 頁在 step 2 實質修改後重排到 2026-12-06
- PRIMER：更新日期；加主題入口 identity-and-access；加 3 條原則（mcp-server-auth、cache-invalidation、reflection-qa）（1,897 字元）
- 週報：review/2026-W48.md
- lint：0 errors，0 warnings；wiki/raw 0.36；conflict 1 頁
- 待使用者處理：CONFLICT gateway-authn-service-authz（驗證集中 vs 每層都驗）；km-dreaming-design 的 4 個 OPTIONAL；D3 軟性認領缺到期時間；earnings 與 SSOT 的待確認事實

## 2026-11-22 weekly
- raw：預期 2，處理 2，失敗 0，留待下次 0
- notes：新增 seat-hold-cas-timingwheel-outbox-ticketing-pattern、flash-sale-scheduled-release-pointer-saga-rollback-pattern；更新 無
- wiki：新增 seat-hold；更新 single-source-of-truth、saga-compensation、event-driven-timer、pessimistic-lock、reliable-event-processing、optimistic-concurrency-x-pessimistic-lock、golden-regression-gate（實質修改，review_count 歸 0）、lease-reaper（只加連結）；合併/取代 無
- bridges：新增 無（seat-hold 的觀察併入 optimistic-concurrency-x-pessimistic-lock：D3 軟性認領缺到期時間）；候選 4 筆（新增 0；pending 1 不變）
- revisit：agent-system-memory-layers-x-saga-compensation、event-log-current-state、gateway-authn-service-authz、grader-alignment、harness2、hybrid-search-rrf、idempotent-consumer、injected-context、km-dreaming-design、knowledge-retrieval-design、lease-reaper、llm-wiki、memory-salience、ontology-knowledge-graph、ontology-knowledge-graph-x-knowledge-retrieval-design、optimistic-concurrency、paired-test、pass-by-reference、postgres-hub（19 頁核對無誤，review_count +1，next_review 2026-11-29）；golden-regression-gate 改為實質修改
- 留待下次：6 天內到期 43 頁，本次處理 20，剩 23 頁
- PRIMER：更新日期，加 seat-hold 與 single-source-of-truth 兩條原則（1,648 字元）
- 週報：review/2026-W47.md（覆蓋種子版本，涵蓋整週）
- lint：0 errors，0 warnings；wiki/raw 0.31
- 待使用者處理：D3 的鎖選擇與軟性認領缺到期時間；earnings 與 SSOT 的待確認事實（新增：service 怎麼得知 pointer 變更）

## 2026-11-19 daily
- raw：預期 0，處理 0，失敗 0，留待下次 0
- notes：新增 無；更新 無
- wiki：新增 無；更新 agent-memory（「並行寫入保護」一條的證據標記修正：single-writer 是 {我的判斷} 不是 {原文}；補來源 #10）；合併/取代 無
- bridges：新增 無；候選 4 筆（新增 0；pending 1：grader-alignment ↔ watchdog evaluator，SD 側仍缺獨立頁）
- revisit：agent-harness-design、agent-memory、agent-system-memory-layers、ai-evaluation、completion-marker、deterministic-over-llm、earnings-gcp-onprem-handover、error-analysis-loop（7 頁核對無誤 → review_count 1、next_review 2026-11-22；agent-memory 修正後歸 0、next_review 2026-11-20）
- 留待下次：今天到期 41 頁，處理 8，剩 33 頁到期未複習（daily 上限 8）
- lint：0 errors，0 warnings；wiki/raw 0.31
- 待使用者處理：沿用：D3 是否改為單一寫入者（review/2026-W47.md）；earnings 與 SSOT 的待確認事實；複習排程是否改用 SM-2。另：種子執行讓 47 頁同日到期，daily 上限 8 頁需約 5 天才消化，可考慮在 trigger 加 `mode: deep` 跑一次

## 2026-11-18 daily
- raw：預期 0，處理 0，失敗 0，留待下次 0
- notes：新增 無；更新 無
- wiki：新增 ontology-knowledge-graph-x-knowledge-retrieval-design、agent-system-memory-layers-x-saga-compensation；更新 ontology-knowledge-graph、knowledge-retrieval-design、agent-system-memory-layers、saga-compensation（相關加 bridge 連結）、dreaming-x-web-content-acquisition（補來源 web-fetch…#8）；合併/取代 無
- bridges：新增 ontology-knowledge-graph-x-knowledge-retrieval-design、agent-system-memory-layers-x-saga-compensation；候選 4 筆（新增 0；done 2、rejected 1：harness2 ↔ event-driven-timer 共同原理不成立、pending 1：grader-alignment ↔ watchdog evaluator，SD 側缺獨立頁）
- revisit：dreaming-x-web-content-acquisition、golden-dataset-x-golden-regression-gate、llm-wiki-x-knowledge-retrieval-design、optimistic-concurrency-x-pessimistic-lock、skill-state-x-event-log-current-state、cuped、dreaming、golden-dataset（逐條對 raw 核對無誤，review_count → 1，next_review 2026-11-21）
- lint：0 errors，0 warnings；wiki/raw 0.30
- 待使用者處理：沿用上次：D3 是否改為單一寫入者（review/2026-W47.md）；earnings 與 SSOT 的待確認事實；複習排程是否改用 SM-2

## 2026-11-18 deep（種子執行，手動）
- raw：預期 29（ai-new-tech 8、system-design 21），處理 29，失敗 0，留待下次 0
- 上限：這次是初始種子執行，未套用每次 ingest 5 份、新建 15 頁的上限；之後的排程照 `prompts/dream.md` 執行
- notes：新增 29 份（system-design 由 5 個 subagent 平行抽取，只傳路徑）
- wiki：新增 47 頁（6 topic、12 concept、20 pattern、4 decision、5 bridge）
- bridges：新增 optimistic-concurrency-x-pessimistic-lock、skill-state-x-event-log-current-state、llm-wiki-x-knowledge-retrieval-design、golden-dataset-x-golden-regression-gate、dreaming-x-web-content-acquisition；候選 4 筆（新增 4）
- revisit：single-writer、pass-by-reference、promotion-gate、postgres-hub 補上另一個 source 的來源，改為兩個 domain
- lint：0 errors，0 warnings；wiki/raw 0.29
- 工具：`km.py` lint 改為忽略 code 區段內的 `[[...]]`
- 待使用者處理：D3 是否改為單一寫入者（見 review/2026-W47.md）；earnings 與 SSOT 的待確認事實；複習排程是否改用 SM-2


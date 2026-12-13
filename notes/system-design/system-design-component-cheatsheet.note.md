---
raw: raw/system-design/system-design-component-cheatsheet.md
raw_sha256: 6617baecd9cc07e34730427cee758322513e461464e9cf54f2e1d4625fa55ba7
source: system-design
title: System Design 元件 Cheat Sheet（元件、企業常用方案、Python 自建判斷）
generated: 2026-12-13
---
# System Design 元件 Cheat Sheet（元件、企業常用方案、Python 自建判斷）（note）

## 一句話
設計新服務時，每個元件依「公司平台已有 → Postgres 能做 → Python 套件 → 新的開源或託管服務 → 自建」由便宜到貴選；自建只留給「一張表加幾十行、規則和業務綁在一起、能用 golden cases 驗證」的東西，加密、登入、DB、Broker、Kubernetes 永遠不自建。

## 主張
證據標記對照：原文是 2026-12-04 的速查表（artifact 的文字版），沒有證據標記，一律標 {討論結論}；原文未標為使用者決定，故不標 {使用者決定}。授權資訊附了來源：Valkey / Redis 授權出自 redis.io，標 {官方文件}；OpenTofu、Terraform、Vault 授權出自 Scalr 文章，標 {第三方}。各元件的開源、託管、Python 套件名稱清單屬隨時可查的資訊，不逐列記錄，只記「自建？」欄的判斷與條件。原文自己提醒：授權與維護狀態會變，選用前要再確認。

### §1 怎麼讀這張表
- 每個元件列四種做法：開源自架、託管 / 商用、Python 套件、是否自建；「自建？」欄的值有「否」（用現成）、「值得」（自己寫比引入工具簡單）、「測試用」（只在測試寫 fake） {討論結論} (§1)
- 選擇順序由便宜到貴：1 公司平台已有的（K8s、物件儲存、IdP）→ 2 Postgres 能做的（queue、cache、search、cron）→ 3 Python 套件 → 4 新的開源或託管服務 → 5 自建 {討論結論} (§1)
- 自建只留給「小，而且和業務規則綁在一起」的東西，例如狀態機、CAS、Relay、Idempotent consumer；加密、登入、DB、Broker 不要自建 {討論結論} (§1)

### §2 請求怎麼走
- 主路徑分四層：入口與流量（使用者 → DNS/CDN/WAF → LB → Gateway/BFF）、服務與資料與事件（無狀態 Service → Postgres 狀態與 Outbox 同一個 transaction → Relay → Queue）、背景處理（Worker Pool、Reaper、Scheduler），Worker 結果寫回 Postgres {討論結論} (§2)
- 橫切元件不在主路徑上：資料周邊（Cache、Object Storage、Search/Vector、Lakehouse）、安全（IdP、AuthN/AuthZ、Secret Manager、KMS）、觀測（Log、Metrics、Tracing、Alert）、交付（CI/CD、IaC、Image Registry、Feature Flag） {討論結論} (§2)
- 付款例子：Service 在同一個 transaction 改訂單狀態並寫一列 Outbox → Relay 送進 Queue 後才標 `sent_at` → Worker 先去重再呼叫外部付款 API → 結果寫回 Postgres；Worker 當機時由 Reaper 把過期的單放回待做 {討論結論} (§2 Step 1–5)

### §3 補充元件清單
- 原文刻意未展開的元件：多租戶與配額、計量與計費、Admin Console，需要時再補 {討論結論} (§3)

### §4 入口與流量層
- API Gateway 小規模時用 FastAPI 當 Gateway（驗 JWT + 路由）值得自建 {討論結論} (§4)
- BFF 值得自建：祕密與 token 留在 BFF，它和業務綁在一起而且小 {討論結論} (§4)
- Rate Limiter 單機版（token bucket）值得自建；多實例要共用狀態時改用 Gateway {討論結論} (§4)
- Retry / Circuit Breaker 不自建，用 tenacity、pybreaker 或 mesh 內建 {討論結論} (§4)
- LB 判斷「哪個實例有空」，Gateway 判斷「這個請求能不能進、去哪裡」；小規模常把 Gateway 與 BFF 合成一個 FastAPI 服務 {討論結論} (§4 經驗)

### §5 執行、排程與流程層
- Worker Pool：簡單 thread pool 與 Postgres `FOR UPDATE SKIP LOCKED` 版值得自建；要重試、排程、監控就用套件（Celery、Dramatiq、RQ、Taskiq、Procrastinate） {討論結論} (§5)
- Scheduler：單純定時不自建；有 deadline 的事件排程（Scanner / Executor + min-heap）值得自建 {討論結論} (§5)
- Workflow Engine：小流程用狀態機 + Postgres 值得；跨天、多步補償才引入 Temporal {討論結論} (§5)
- State Machine 值得自建：轉換表放 DB、由 trigger 檢查（SSOT） {討論結論} (§5)
- Saga 小流程值得自建：Saga 狀態表 + 補償步驟 + idempotency key {討論結論} (§5)
- Reaper 值得自建：一條 `UPDATE` 加定時觸發 {討論結論} (§5)
- Distributed Lock 不自建，優先用 DB 的 CAS 與 lease；鎖要有過期時間並配 fencing token {討論結論} (§5)
- 判斷準則：一張 Postgres 表加 CAS 做得到，就先不引入 Workflow Engine 或 Broker {討論結論} (§5)

### §6 訊息與資料一致性層
- Message Queue / Broker 不自建；小量時用 Postgres `SKIP LOCKED` 當 queue 值得 {討論結論} (§6)
- Outbox 值得自建：一張表加一個函式，和狀態更新放同一個 transaction {討論結論} (§6)
- Relay 小規模值得自建（輪詢 + `FOR UPDATE SKIP LOCKED`）；量大或要低延遲才用 Debezium（CDC） {討論結論} (§6)
- Idempotent Consumer 值得自建：`processed_events` 主鍵 `(consumer, event_id)`，與處理動作同一個 transaction {討論結論} (§6)
- DLQ 用 Broker 內建的；表版用 `attempts` 欄位值得自建 {討論結論} (§6)
- Schema Registry 小規模值得自建：Pydantic 模型 + `version` 欄位 {討論結論} (§6)
- Webhook 對外推送值得自建：Outbox + 重試 + HMAC 簽章；量大改用 Svix {討論結論} (§6、§10)
- 事件可靠送達要三件一起做：Outbox（不丟）+ Relay（送出）+ Idempotent Consumer（不重複處理），少一件都會出問題 {討論結論} (§6)

### §7 資料與儲存層
- 資料層預設先用 Postgres，撐不住再拆 {討論結論} (§7)
- Read Replica 的讀寫分流資料路徑層值得自建，但要處理複寫延遲 {討論結論} (§7)
- Cache：進程內小 cache + single-flight 值得自建；跨 pod 共用用 Valkey / Redis {討論結論} (§7)
- ETL：小轉換用 pandas 自己寫可以；跨資料源、要排程就用工具 {討論結論} (§7)
- Data Quality 簡單檢查（欄位、範圍）用 pandera 或自寫斷言值得 {討論結論} (§7)
- Search 小規模用 Postgres 全文搜尋（`tsvector`），不自建搜尋引擎 {討論結論} (§7)
- Audit Log 值得自建：Postgres trigger 寫只能追加的表，不靠應用程式 {討論結論} (§7)
- Backup / DR 不自建，但要定期做還原演練 {討論結論} (§7)
- 資料保留與刪除用小 job 值得自建；保留期限要比事件最久可能重送的時間更長 {討論結論} (§7)
- Redis 8 可在 RSALv2、SSPLv1、AGPLv3 三種授權選一種；Valkey 是 BSD 3-Clause；對 AGPL 有公司政策限制的團隊選 Valkey 較省事 {官方文件} (§7、§12)

### §8 安全與機密層
- IdP / SSO 不自建，只有它收密碼並簽發 token；登入不自建 {討論結論} (§8)
- AuthN 檢查 token 的 `iss`、`aud`、`exp`；PyJWT 要帶 `audience`、`issuer`；薄薄包一層 FastAPI dependency 值得自建 {討論結論} (§8)
- AuthZ 每一層各自判斷「角色 + 範圍 + 目前狀態」；權限表與轉換表一起設計，DB 用 RLS 再擋一次 {討論結論} (§8)
- Policy Engine：規則少時權限表就夠；規則多、跨服務才引入 OPA、Casbin、OpenFGA {討論結論} (§8)
- KMS 與加密不自建 {討論結論} (§8)
- PII 遮罩：固定欄位的簡單遮罩可自建 {討論結論} (§8)
- 弱點掃描通用規則不自建；設計決定的專屬規則（`if_generation_match`、`timeout`、JWT `audience`）值得寫成 Semgrep 規則 {討論結論} (§8)
- HashiCorp Vault 自 2023 年 8 月起改用 BSL 1.1，不是 OSI 認可的開源授權；需要開源授權時選 OpenBao {第三方} (§8、§12)

### §9.1 觀測與運維
- Health Check 值得自建（一個 route） {討論結論} (§9.1)
- Freshness Watchdog 用來發現「沒有發生」的失敗（例如資料遲到），值得自建：掃描 completion marker、對照 deadline {討論結論} (§9.1)
- Synthetic Monitoring 簡單腳本值得自建 {討論結論} (§9.1)

### §9.2 交付
- Feature Flag 小規模用 config 表 + 讀取函式值得自建 {討論結論} (§9.2)
- Config / Prompt Registry 值得自建：Postgres（SSOT）+ GCS（Release + Pointer），先寫完整組再切 pointer，回退 = 指回舊的 {討論結論} (§9.2)
- Contract / Golden Test 值得自建：golden cases 涵蓋全成功、中途失敗、補償失敗 {討論結論} (§9.2)
- 截至 2026 年 11 月，OpenTofu 1.13 是 MPL 2.0、屬 Linux Foundation 專案；Terraform 自 1.6 起用 BSL 1.1（目前 1.17），不是 OSI 認可的開源授權 {第三方} (§9.2、§12)

### §9.3 AI 服務
- LLM Gateway 值得自建一個薄 adapter（seam），方便換模型、測試時換 fake {討論結論} (§9.3)
- Eval Harness 值得自建：改 prompt 或規則前先跑 golden dataset，generator 與 evaluator 分離 {討論結論} (§9.3)
- Guardrails 的格式驗證用 Pydantic 值得自建 {討論結論} (§9.3)
- LLM Tracing 不自建（Langfuse、LangSmith 等） {討論結論} (§9.3)

### §10 哪些值得用 Python 自己建
- 自建前問三題，三題都是「是」才自建：是一張表加幾十行程式嗎、規則和業務綁在一起嗎、能用 golden cases 驗證嗎 {討論結論} (§10)
- 永遠不自建：加密、登入（IdP）、DB、Broker、Kubernetes {討論結論} (§10)
- State Machine 一定要配：每個狀態只有一個寫入者，只有 migration 能改轉換表；流程跨天、多步補償改用 Temporal {討論結論} (§10)
- CAS 領單用 `UPDATE ... WHERE status = <舊狀態>` 看影響列數，完成時也要帶 `attempts` 當 fencing token {討論結論} (§10)
- Lease + Reaper：領單時寫 lease，過期放回 `claimed_from`；一定要配 `attempts` 上限 → dead letter → 通知人；工作量大、要監控改用 Celery、Dramatiq {討論結論} (§10)
- Postgres Queue Worker 一定要配 Idempotent consumer 與 Reaper；吞吐量高、跨語言改用 RabbitMQ、Kafka {討論結論} (§10)
- Outbox + Relay 一定要「先送再標記」（at-least-once），且 CAS 影響 1 列才寫事件；延遲要低、列數大改用 Debezium {討論結論} (§10)
- Scanner / Executor 一定要觸發前重讀排程，並由 Scanner 保持排程表新鮮；百萬級改 Timing Wheel，跨天改 Temporal {討論結論} (§10)
- Single-flight Cache 一定要：鎖有過期時間、等待有上限、拿到鎖後再看一次 cache；跨 pod 共用改 Valkey / Redis {討論結論} (§10)
- Audit Trigger 一定要用 `set_config(..., true)`（只在該 transaction 有效），缺 `actor` 就拒絕；法規要求專用稽查平台時才改用現成 {討論結論} (§10)
- Freshness Watchdog 一定要：marker 不在才算遲到、過濾維護窗口 {討論結論} (§10)
- Release + Pointer 一定要：manifest 帶 checksum，發布前整組驗證 {討論結論} (§10)
- Saga 狀態表每步帶 idempotency key，補償失敗進 dead letter {討論結論} (§10)
- Webhook 發送要讓對方能用 event id 去重 {討論結論} (§10)
- Fake Adapter（`FakeClock`、`FakePaymentGateway`）一定要配「domain 不能 import infra」，用 Semgrep 檢查 {討論結論} (§10)
- CAS 領單 SQL：`UPDATE orders SET status='PAYING', attempts=attempts+1, lease_until=now()+interval '5 minutes', claimed_from=status WHERE id=$1 AND status='INSPECTED' RETURNING attempts`，回傳 0 列代表別人已領走 {討論結論} (§10)
- Relay SQL：`SELECT ... FROM outbox WHERE sent_at IS NULL ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED`，發送成功後才 `UPDATE outbox SET sent_at = now()` {討論結論} (§10)
- Idempotent consumer SQL：同一個 transaction 內 `INSERT INTO processed_events (consumer, event_id) ... ON CONFLICT DO NOTHING`，影響 0 列是重複直接略過，影響 1 列才處理再 COMMIT {討論結論} (§10)

### §11 小規模服務的預設組合
- 先用預設的最小集合，只有「什麼時候再加」的條件成立才加新元件 {討論結論} (§11)
- 入口預設 DNS、LB（或 Ingress）、一個 FastAPI 當 Gateway + BFF；多種消費者、要限流與統一入口才加 Kong、APISIX {討論結論} (§11)
- 執行預設 Service + 一組 Postgres `SKIP LOCKED` Worker + K8s CronJob；要重試、排程、監控加 Dramatiq、Celery，跨天多步加 Temporal {討論結論} (§11)
- 訊息預設 Postgres Outbox + 輪詢 Relay + `processed_events`；跨團隊、高吞吐才加 Pub/Sub、NATS JetStream、Kafka {討論結論} (§11)
- 資料預設 Postgres（含 `jsonb`、pgvector）+ Object Storage；讀多加 Valkey，要全文搜尋加 OpenSearch，大量分析加 Lakehouse + Trino {討論結論} (§11)
- 安全預設公司 IdP（例如 Keycloak）、PyJWT 驗證、DB 權限 + RLS、Secret Manager；授權規則多才加 OPA、Casbin {討論結論} (§11)
- 觀測預設結構化 Log、Metrics、Health Check、Alert；服務變多加 Tracing（OpenTelemetry），有可用性約定加 SLO {討論結論} (§11)
- 交付預設 CI/CD、Migration 工具、Semgrep 規則、golden cases；多環境才加 GitOps、IaC（OpenTofu） {討論結論} (§11)

## 變更
- （首次產生）

## 候選連結
- [[postgres-hub]]：「Postgres 能做的先用 Postgres」、小量用 `SKIP LOCKED` 當 queue
- [[transactional-outbox]]、[[idempotent-consumer]]、[[reliable-event-processing]]：Outbox + Relay + Idempotent Consumer 三件一起做
- [[worker-pool-claim]]、[[lease-reaper]]：CAS 領單、lease、`attempts` fencing token、Reaper
- [[state-machine-ownership]]：轉換表放 DB、trigger 檢查、只有 migration 能改
- [[trigger-audit-log]]：Audit Trigger、`set_config(..., true)`、缺 actor 拒絕
- [[saga-compensation]]：Saga 狀態表、補償失敗進 dead letter
- [[event-driven-timer]]：Scanner / Executor + min-heap、Timing Wheel
- [[cache-invalidation]]：single-flight、跨 pod 用 Valkey / Redis
- [[completion-marker]]：Freshness Watchdog 掃 completion marker
- [[single-source-of-truth]]：Config / Prompt Registry 的 Release + Pointer
- [[golden-regression-gate]]：Contract / Golden Test、Eval Harness
- [[gateway-authn-service-authz]]、[[every-layer-authn-authz]]、[[bff-token-handler]]、[[state-transition-authz]]、[[identity-and-access]]：Gateway / BFF、每層 AuthN/AuthZ、RLS
- [[pubsub-delivery]]：Broker 內建 DLQ、Pub/Sub 何時引入
- [[pessimistic-lock]]、[[versioned-write]]：Distributed Lock 優先用 CAS 與 lease、`if_generation_match` Semgrep 規則
- [[deterministic-over-llm]]：能用固定案例驗證才自建的判斷精神
- [[gg-recycling-case-study]]：付款例子與原文引用的 case study 設計決定總表
- 可能的新頁：build-vs-buy 自建判斷三問（`build-vs-buy`）、小規模服務預設組合
- ai-new-tech 對應：LLM Gateway 當 seam 方便換模型 ↔ [[agent-harness-design]]；Eval Harness 與 generator / evaluator 分離 ↔ [[golden-dataset]]、[[grader-alignment]]、[[ai-evaluation]]；Guardrails 與不可信輸入 ↔ [[dreaming-x-web-content-acquisition]]

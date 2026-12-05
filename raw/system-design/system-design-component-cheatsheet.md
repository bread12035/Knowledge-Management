---
source_project: system design & code style
source_file: claude/system-design-component-cheatsheet.md
title: System Design 元件 Cheat Sheet（元件、企業常用方案、Python 自建判斷）
first_exported: 2026-12-06
updated: 2026-12-06
---
# System Design 元件 Cheat Sheet（元件、企業常用方案、Python 自建判斷）

> 用途：設計新服務時，先查「會用到哪些元件」，再查「用開源、託管、Python 套件，還是自己建」。
> 日期：2026-12-04。授權與維護狀態會變，選用前請再確認。
> 對應的可編輯文件：System Design 元件 Cheat Sheet（claude.ai artifact）。這份是它的文字版，給之後的對話當 context。
> 相關筆記：`case-study-3c-recycling-service-system-design-catalog`（設計決定總表）、`pubsub-vs-nats-jetstream-comparison`、`transactional-outbox-lease-reaper-idempotent-consumer-pattern`。

## 1. 怎麼讀這張表

每個元件列四種做法，依情境選一種。

- **開源（自架）**：免費軟體，自己部署與維運。
- **託管 / 商用**：雲廠商或公司賣的服務。付費，換得少維運。
- **Python 套件**：用 `pip install` 裝進程式，當 library 用。
- **自建？**：要不要自己用 Python 寫。「否」= 用現成的。「值得」= 自己寫比引入工具簡單。「測試用」= 只在測試時寫假物件（fake）。
- ★ = 補充元件（企業常用，但基本清單沒有）。

**選擇順序（由便宜到貴）**

1. 公司平台已經有的（例如公司的 K8s、物件儲存、IdP）。
2. Postgres 能做的（queue、cache、search、cron）。
3. Python 套件。
4. 新的開源或託管服務。
5. 自建。

自建只留給「小，而且和業務規則綁在一起」的東西，例如狀態機、CAS、Relay、Idempotent consumer。加密、登入、DB、Broker 不要自建。

## 2. 一張圖看請求怎麼走

四層加橫切元件。實線是主要路徑（1 到 10），虛線是旁路。

```mermaid
flowchart TD
  subgraph L1["入口與流量"]
    U["1 使用者（瀏覽器、App、BI）"] --> E["2 邊緣（DNS、CDN、WAF）"]
    E --> LB["3 Load Balancer（分流、health check）"]
    LB --> GW["4 Gateway / BFF（驗 token、路由）"]
  end
  subgraph L2["服務、資料與事件"]
    SVC["5 Service（無狀態，跑業務規則）"]
    PG[("6 Postgres（狀態 + Outbox 表，同一個 transaction）")]
    RL["7 Relay（讀 Outbox，送出，送完才標記 sent_at）"]
    Q["8 Queue / Broker（持久保存事件）"]
  end
  subgraph L3["背景處理"]
    W["9 Worker Pool（先去重，再處理，失敗重試）"]
    RP["Reaper（回收過期 lease）"]
    SCH["Scheduler（定時觸發）"]
  end
  GW --> SVC
  SVC --> PG
  PG -->|讀 Outbox| RL
  RL --> Q
  Q -->|領事件| W
  W -->|10 寫回結果| PG
  SCH -.觸發.-> RP
  RP -.放回待做.-> PG
```

橫切與周邊元件（不在主路徑上）：

| 類別 | 元件 |
|---|---|
| 資料周邊 | Cache、Object Storage、Search / Vector、Lakehouse |
| 安全 | IdP、AuthN / AuthZ、Secret Manager、KMS |
| 觀測 | Log、Metrics、Tracing、Alert |
| 交付 | CI/CD、IaC、Image Registry、Feature Flag |

**小例子（客戶按下付款）**

- Step 1：請求經過 DNS、Load Balancer、Gateway，到達 Service。
- Step 2：Service 在同一個 DB transaction 裡改訂單狀態，並寫一列 Outbox。
- Step 3：Relay 讀出 Outbox 的列，送進 Queue，送完才標記 `sent_at`。
- Step 4：Worker 從 Queue 領事件，先去重，再呼叫外部付款 API。
- Step 5：Worker 把結果寫回 Postgres。Worker 當機時，Reaper 把過期的單放回待做。

## 3. 補充元件清單（基本清單沒列、企業常用）

| 層 | 補充元件（★） |
|---|---|
| 入口與流量 | DDoS 防護、Ingress Controller（K8s 入口）、Service Mesh（服務網格）、Service Discovery（服務發現）、Zero Trust 存取（VPN 的替代）、Egress Proxy（對外連線出口）、API 規格（OpenAPI） |
| 執行與流程 | Container Orchestrator（K8s）、Autoscaler（自動擴縮）、Serverless、Data Orchestrator（Airflow 類）、Workflow Engine（長流程引擎）、State Machine（狀態機）、Distributed Lock（分散式鎖） |
| 訊息與一致性 | Event Streaming（Kafka 類）、CDC（資料變更串流）、Schema Registry（事件格式管理）、Webhook（對外推送）、Notification Service（通知）、Push Gateway（WebSocket / SSE） |
| 資料與儲存 | Lakehouse、Query Engine、ETL / ELT、Data Catalog、Data Quality、Search Engine、Time-series DB、ID Generator、資料保留與刪除 |
| 安全 | Policy Engine（授權規則引擎）、Workload Identity、KMS（金鑰管理）、憑證管理、PII 遮罩、弱點掃描、Secret Scanning、SIEM、Network Policy |
| 觀測與交付 | Tracing（OpenTelemetry）、Error Tracking、On-call、SLO、Synthetic Monitoring、GitOps、IaC、Artifact Registry、Feature Flag、Config / Prompt Registry、Load / Chaos Test、Dependency Update、FinOps（成本監控） |
| AI 服務 | LLM Gateway、Eval Harness、Guardrails、LLM Tracing |

未展開：多租戶與配額、計量與計費、Admin Console（管理後台）。需要時再補。

## 4. 入口與流量層

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| DNS | 名稱換成位置 | CoreDNS、BIND | Cloud DNS、Route 53 | dnspython（只查詢用） | 否 |
| CDN | 靜態檔放在離使用者近的地方 | Varnish、Nginx cache | Cloud CDN、Cloudflare、Akamai | 無 | 否 |
| WAF | 在入口擋惡意請求 | ModSecurity + OWASP CRS、Coraza | Cloud Armor、AWS WAF、Cloudflare | 無 | 否 |
| DDoS 防護 ★ | 擋流量攻擊 | 無 | Cloud Armor、Cloudflare、AWS Shield | 無 | 否 |
| Load Balancer | 分流並做 health check | HAProxy、Nginx、Envoy | Cloud Load Balancing、AWS ALB / NLB、F5 | 無 | 否 |
| Ingress Controller ★ | 決定 K8s 叢集外的流量進哪個服務 | Traefik、Envoy Gateway（Gateway API） | GKE Gateway、AWS Load Balancer Controller | 無 | 否 |
| API Gateway | 單一入口：驗 token、限流、路由 | Kong、APISIX、Envoy | Apigee、Cloud API Gateway、AWS API Gateway、Azure APIM | 無 | 小規模用 FastAPI 當 Gateway（驗 JWT + 路由）：值得 |
| BFF | 為某個前端設的後端。祕密與 token 留在這裡 | 無 | 無 | FastAPI、Authlib、PyJWT | 值得（和業務綁在一起，而且小） |
| Service Mesh ★ | 服務間的 mTLS、重試、流量控制 | Istio、Linkerd、Cilium | Cloud Service Mesh（GCP） | 無 | 否 |
| Service Discovery ★ | 讓服務找到彼此 | K8s Service + CoreDNS | Cloud DNS 私有區域 | 無 | 否 |
| Zero Trust 存取 ★ | 內網與遠端存取的身份驗證 | WireGuard、Headscale | IAP（GCP）、Cloudflare Access、Zscaler | 無 | 否 |
| Egress Proxy ★ | 控制服務對外連線的出口（例如 on-prem 到雲端） | Squid、Envoy | Cloud NAT、公司 proxy | httpx、requests 的 proxy 設定 | 否 |
| Rate Limiter | 限制請求速率 | Envoy ratelimit、Gateway 外掛 | Cloud Armor、API Gateway 內建 | slowapi、limits | 單機版值得（token bucket）。多實例要共用狀態，改用 Gateway |
| Retry / Circuit Breaker | 下游壞掉時快速失敗，不拖垮自己 | Envoy、Istio 內建 | 無 | tenacity、pybreaker | 否 |
| API 規格（OpenAPI）★ | 契約：產文件、產 client、驗請求 | OpenAPI、Spectral | 無 | FastAPI（自動產生）、Pydantic | 否 |

經驗：LB 看「哪個實例有空」。Gateway 看「這個請求能不能進、去哪裡」。小規模常把 Gateway 與 BFF 合成一個 FastAPI 服務。

## 5. 執行、排程與流程層

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| Container Orchestrator ★ | 排程容器、重啟、管理版本 | Kubernetes | GKE、EKS、AKS、Cloud Run | kubernetes（只在要操作叢集時） | 否 |
| Autoscaler ★ | 依負載增減實例 | HPA、KEDA | GKE Autopilot、Cloud Run 內建 | 無 | 否 |
| Serverless ★ | 事件觸發的短時函式 | Knative、OpenFaaS | Cloud Run、Cloud Functions、AWS Lambda | functions-framework | 否 |
| Worker Pool | 一組背景程序，平行做自動步驟 | 無（從 Queue 領工作） | Cloud Tasks、Cloud Run jobs | Celery、Dramatiq、RQ、Taskiq、Procrastinate（用 Postgres 當 queue）。標準庫：concurrent.futures | 簡單的 thread pool，與 Postgres `FOR UPDATE SKIP LOCKED` 版：值得。要重試、排程、監控就用套件 |
| Scheduler / Cron | 定時觸發 | K8s CronJob、pg_cron | Cloud Scheduler、EventBridge Scheduler | APScheduler、Celery beat | 單純定時：否。有 deadline 的事件排程（Scanner / Executor + min-heap）：值得 |
| Data Orchestrator ★ | 管資料管線的相依與重跑 | Airflow、Dagster、Prefect | Cloud Composer、MWAA、Astronomer | 同左（都用 Python 寫） | 否 |
| Workflow Engine ★ | 跨天、多步驟、可恢復的長流程 | Temporal | Temporal Cloud、AWS Step Functions、Google Workflows | temporalio | 小流程用狀態機 + Postgres：值得。跨天、多步補償才引入 |
| State Machine ★ | 管狀態與合法轉換 | 無 | 無 | transitions、python-statemachine | 值得：轉換表放 DB，trigger 檢查（SSOT） |
| Saga | 跨服務流程失敗時執行補償 | Temporal 內建 | Step Functions | 無 | 小流程值得：Saga 狀態表 + 補償步驟 + idempotency key |
| Reaper | 回收過期的 lease，放回待做 | 無 | 無 | 無 | 值得：一條 `UPDATE` + 定時觸發 |
| Distributed Lock ★ | 同一時間只有一個執行者 | etcd、ZooKeeper、Postgres advisory lock | 無 | kazoo（ZooKeeper）、redis-py lock | 否。優先用 DB 的 CAS 與 lease。鎖要有過期時間，並配 fencing token |

判斷：一張 Postgres 表加 CAS 做得到，就先不引入 Workflow Engine 或 Broker。

## 6. 訊息與資料一致性層

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| Message Queue / Broker | 持久保存並分送訊息 | RabbitMQ、NATS JetStream、Redis Streams | Pub/Sub、AWS SQS、Azure Service Bus | pika、nats-py、redis-py、google-cloud-pubsub | 否。小量用 Postgres `SKIP LOCKED` 當 queue：值得 |
| Event Streaming ★ | 大量、可重播的事件流 | Kafka、Pulsar | Confluent Cloud、AWS MSK、Azure Event Hubs | confluent-kafka、aiokafka | 否 |
| Outbox（表） | 和狀態更新放同一個 transaction，記下要發的事件 | 無 | 無 | SQLAlchemy、psycopg | 值得：一張表 + 一個函式 |
| Relay | 讀 Outbox，送出，送完才標記 `sent_at` | Debezium（CDC 做法） | 無 | psycopg + 輪詢迴圈 | 小規模值得：輪詢 + `FOR UPDATE SKIP LOCKED`。量大或要低延遲才用 Debezium |
| CDC ★ | 把 DB 的變更串流出去 | Debezium、Postgres logical decoding | Datastream（GCP）、AWS DMS | psycopg（logical replication，進階） | 否 |
| Idempotent Consumer | 重複的事件只處理一次 | 無 | 無 | 無 | 值得：`processed_events` 主鍵 `(consumer, event_id)` + 同一個 transaction |
| Dead Letter Queue（DLQ） | 放重試多次仍失敗的訊息，並通知人 | RabbitMQ DLX | Pub/Sub dead letter topic、SQS DLQ | 無 | 用 Broker 內建的。表版用 `attempts` 欄位：值得 |
| Schema Registry ★ | 管事件格式與版本 | Apicurio Registry | Confluent Schema Registry、AWS Glue Schema Registry | pydantic、jsonschema、fastavro | 小規模值得：Pydantic 模型 + `version` 欄位 |
| Webhook（對外推送）★ | 把事件推給外部系統 | Svix | Svix Cloud | httpx、tenacity、svix | 值得：Outbox + 重試 + HMAC 簽章 |
| Notification Service ★ | 寄 Email、SMS、聊天訊息 | Apprise | SendGrid、Amazon SES、Twilio、Slack API | apprise、smtplib | 否 |
| Push Gateway ★ | 即時推給瀏覽器 | 無 | Pusher、Ably | FastAPI WebSocket、sse-starlette | 小規模值得 |

事件可靠送達 = 三件事一起做：Outbox（不丟）+ Relay（送出）+ Idempotent Consumer（不重複處理）。少一件都會出問題。

## 7. 資料與儲存層

預設先用 Postgres，撐不住再拆。

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| RDBMS | 單一真實來源（SSOT）、transaction、CAS | PostgreSQL、MySQL | Cloud SQL、AlloyDB、Amazon RDS / Aurora、Azure Database for PostgreSQL | psycopg、asyncpg、SQLAlchemy | 否 |
| Migration | 用版本化腳本改表結構與轉換規則 | Alembic、Flyway、Liquibase | 無 | alembic | 否 |
| Connection Pool | 重用 DB 連線，避免連線數爆掉 | PgBouncer | Amazon RDS Proxy | psycopg_pool、SQLAlchemy pool | 否 |
| Read Replica | 讀取用的 DB 副本，分擔查詢 | Postgres streaming replication | Cloud SQL replica、Aurora replica | SQLAlchemy（讀寫兩個 engine） | 讀寫分流的資料路徑層：值得。要處理複寫延遲 |
| Cache | 存常讀的結果，減少重查 | Valkey、Redis、Memcached | Memorystore、Amazon ElastiCache | redis-py、valkey-py、cachetools、functools.lru_cache | 進程內小 cache + single-flight：值得。跨 pod 共用用 Valkey / Redis |
| Object Storage | 存大檔案與 parquet | MinIO、Ceph | GCS、Amazon S3、Azure Blob | google-cloud-storage、boto3、minio、fsspec | 否 |
| Lakehouse ★ | 在物件儲存上管理表格式資料 | Delta Lake、Apache Iceberg、Apache Hudi | BigQuery、Snowflake、Databricks | deltalake、pyiceberg、pyarrow | 否 |
| Query Engine ★ | 對大量資料跑 SQL | Trino、Spark、DuckDB | BigQuery、Amazon Athena | trino、duckdb、polars | 否 |
| ETL / ELT ★ | 抽取、轉換、載入資料 | dbt、Airbyte、Spark | Fivetran、Dataflow | dbt-core、pandas、polars | 小轉換用 pandas 自己寫：可以。跨資料源、要排程就用工具 |
| Data Catalog ★ | 資料目錄、血緣（lineage） | DataHub、OpenMetadata | Dataplex、Collibra | acryl-datahub | 否 |
| Data Quality ★ | 寫入前後檢查資料是否正確 | Great Expectations、Soda、dbt tests | 無 | great_expectations、pandera | 簡單檢查（欄位、範圍）用 pandera 或自己寫斷言：值得 |
| Search Engine ★ | 全文搜尋 | OpenSearch、Elasticsearch、Meilisearch | Elastic Cloud、Amazon OpenSearch Service | opensearch-py、elasticsearch | 小規模用 Postgres 全文搜尋（`tsvector`）。不自建搜尋引擎 |
| Vector Store | 給 LLM 查相似內容 | pgvector、Qdrant、Milvus | Vertex AI Vector Search、Pinecone | pgvector、qdrant-client | 否 |
| Time-series DB ★ | 存依時間排列的大量指標 | ClickHouse、VictoriaMetrics | Amazon Timestream | clickhouse-connect | 否 |
| Audit Log | 記誰、何時、為什麼改了狀態 | Postgres trigger + 只能追加的表 | 無 | 無 | 值得：trigger 寫入，不靠應用程式 |
| ID Generator ★ | 產生唯一且可排序的 ID | UUIDv7、Snowflake ID | 無 | uuid-utils | 否 |
| Backup / DR | 備份與災難復原 | pgBackRest、Barman、WAL-G | Cloud SQL 自動備份與 PITR、AWS Backup | 無 | 否。要定期做還原演練 |
| 資料保留與刪除 ★ | 依期限搬走或刪除舊資料 | pg_partman、MinIO lifecycle | GCS Object Lifecycle、S3 Lifecycle | 無 | 小 job 值得。保留期限要比事件最久可能重送的時間更長 |

授權提醒：Redis 8 可在 RSALv2、SSPLv1、AGPLv3 三種授權中選一種。Valkey 是 BSD 3-Clause（來源：https://redis.io/blog/what-is-valkey/）。對 AGPL 有公司政策限制的團隊，選 Valkey 較省事。

## 8. 安全與機密層

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| IdP / SSO | 只有它收密碼，並簽發 token | Keycloak、Authentik、Ory | Okta、Microsoft Entra ID、Auth0、Google Cloud Identity | Authlib | 否。登入不自建 |
| AuthN（驗身份） | 檢查 token 的 `iss`、`aud`、`exp` | 無 | Gateway 內建驗證 | PyJWT（要帶 `audience`、`issuer`）、Authlib | 薄薄包一層（一個 FastAPI dependency）：值得 |
| AuthZ（授權） | 每一層各自判斷：角色 + 範圍 + 目前狀態 | Postgres RLS（row-level security） | 無 | 無 | 值得：權限表與轉換表一起設計，DB 用 RLS 再擋一次 |
| Policy Engine ★ | 把授權規則集中管理 | OPA、Casbin、OpenFGA | AWS Verified Permissions（用 Cedar） | pycasbin | 規則少：否，權限表就夠。規則多、跨服務才引入 |
| Workload Identity ★ | 服務的身份，給最小權限 | SPIFFE / SPIRE | GCP Workload Identity、AWS IAM Roles | google-auth | 否 |
| Secret Manager | 保存密碼與金鑰，程式碼裡不放 | OpenBao（Vault 的開源分支）、External Secrets Operator | GCP Secret Manager、AWS Secrets Manager、HashiCorp Vault | hvac、google-cloud-secret-manager | 否 |
| KMS ★ | 管加密金鑰 | OpenBao Transit | Cloud KMS、AWS KMS | cryptography | 否。加密不自建 |
| 憑證管理 ★ | 自動簽發與更新 TLS 憑證 | cert-manager、Let's Encrypt（ACME） | Certificate Manager（GCP）、AWS ACM | 無 | 否 |
| TLS / mTLS | 加密連線，並驗證對方身份 | Envoy、Istio | LB 內建 TLS | ssl（標準庫） | 否 |
| PII 遮罩 ★ | 找出並遮蔽個資 | Presidio | Cloud DLP | presidio-analyzer | 固定欄位的簡單遮罩可自建 |
| 弱點掃描 ★ | 掃依賴、程式碼與映像 | Trivy、pip-audit、Bandit、Semgrep | Snyk、GitHub Advanced Security | pip-audit、bandit、semgrep | 通用規則：否。設計決定的專屬規則（`if_generation_match`、`timeout`、JWT `audience`）：值得，寫成 Semgrep 規則 |
| Secret Scanning ★ | 推程式碼前找出誤存的密碼 | gitleaks、detect-secrets | GitHub secret scanning | detect-secrets | 否 |
| SIEM ★ | 集中安全日誌並告警 | Wazuh | Splunk、Microsoft Sentinel | 無 | 否 |
| Network Policy ★ | 限制服務間能否連線 | K8s NetworkPolicy、Cilium | VPC 防火牆規則、AWS Security Group | 無 | 否 |

授權提醒：HashiCorp Vault 自 2023 年 8 月起改用 BSL 1.1，這不是 OSI 認可的開源授權（來源：https://scalr.com/learning-center/opentofu-vs-terraform）。需要開源授權時，選 OpenBao。

## 9. 觀測、運維與交付層

### 9.1 觀測與運維

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| Logging | 記錄發生了什麼 | Loki、OpenSearch、Fluent Bit | Cloud Logging、Datadog、Splunk | logging（標準庫）、structlog、loguru | 否 |
| Metrics | 數字指標（延遲、錯誤率） | Prometheus、VictoriaMetrics | Cloud Monitoring、Datadog | prometheus-client | 否 |
| Tracing（OpenTelemetry）★ | 追一個請求走過哪些服務 | OpenTelemetry Collector、Jaeger、Grafana Tempo | Cloud Trace、Datadog APM | opentelemetry-sdk | 否 |
| Dashboard | 看圖 | Grafana | Looker Studio、Datadog | 無 | 否 |
| Error Tracking ★ | 收集例外與堆疊 | GlitchTip、Sentry | Sentry SaaS | sentry-sdk | 否 |
| Alerting | 異常時通知人 | Alertmanager、Grafana alerting | PagerDuty、Cloud Monitoring alerts | 無 | 否 |
| On-call ★ | 排班與升級規則 | 無 | PagerDuty、incident.io | 無 | 否 |
| SLO ★ | 用目標與錯誤預算決定可靠度 | Sloth、Pyrra | Cloud Monitoring SLO、Datadog SLO | 無 | 否 |
| Health Check | 讓 LB 與 K8s 知道實例還活著 | 無 | LB health check | FastAPI route | 值得（一個 route） |
| Freshness Watchdog | 發現「沒有發生」的失敗，例如資料遲到 | dbt source freshness、Great Expectations | 無 | 無 | 值得：掃描 completion marker，對照 deadline |
| Synthetic Monitoring ★ | 定時模擬使用者打 API | Prometheus Blackbox exporter | Cloud Monitoring uptime check | httpx | 簡單腳本：值得 |
| FinOps ★ | 看雲端成本 | OpenCost | Cloud Billing 報表 | 無 | 否 |

### 9.2 交付

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| CI/CD | 自動測試與發布 | GitLab CI、Jenkins、Argo Workflows | GitHub Actions、Cloud Build | 無 | 否 |
| GitOps ★ | 用 Git 當部署的唯一來源 | Argo CD、Flux | 無 | 無 | 否 |
| IaC ★ | 用程式碼定義基礎設施 | OpenTofu、Pulumi | Terraform、HCP Terraform | pulumi（Python SDK） | 否 |
| Artifact / Image Registry ★ | 存映像與套件 | Harbor、Nexus | Artifact Registry、Amazon ECR | 無 | 否 |
| Feature Flag ★ | 不重新部署就開關功能 | Unleash、Flagsmith、OpenFeature | LaunchDarkly | openfeature-sdk、UnleashClient | 小規模：config 表 + 讀取函式：值得 |
| Config / Prompt Registry ★ | 發布設定與 prompt，可回退 | Postgres（SSOT）+ GCS（Release + Pointer） | 無 | pydantic-settings | 值得：先寫完整組，再切 pointer。回退 = 指回舊的 |
| Load / Chaos Test ★ | 壓力與故障演練 | Locust、k6、Chaos Mesh | 無 | locust | 否 |
| Contract / Golden Test ★ | 用固定案例驗證規則 | pytest、Pact、Schemathesis | 無 | pytest、hypothesis、schemathesis | 值得：golden cases（全成功、中途失敗、補償失敗） |
| Dependency Update ★ | 自動更新依賴 | Renovate | GitHub Dependabot | 無 | 否 |

授權提醒：截至 2026 年 11 月，OpenTofu 1.13 是 MPL 2.0，屬 Linux Foundation 專案。Terraform 1.17 自 1.6 起使用 BSL 1.1，不是 OSI 認可的開源授權（來源：https://scalr.com/learning-center/opentofu-vs-terraform）。

### 9.3 AI 服務

| 元件 | 做什麼 | 開源（自架） | 託管 / 商用 | Python 套件 | 自建？ |
|---|---|---|---|---|---|
| LLM Gateway ★ | 統一入口：路由模型、限流、記成本 | LiteLLM | Vertex AI、Azure OpenAI、Amazon Bedrock | litellm、各家 SDK | 薄 adapter（seam）：值得，方便換模型，測試時換 fake |
| LLM Tracing ★ | 記每次呼叫的輸入、輸出、成本 | Langfuse、OpenTelemetry | LangSmith | langfuse | 否 |
| Eval Harness ★ | 改 prompt 或規則前，先跑 golden dataset | promptfoo、DeepEval、Ragas | 無 | pytest、deepeval、ragas | 值得：golden dataset + generator / evaluator 分離 |
| Guardrails ★ | 檢查模型輸出的格式與安全 | Guardrails AI、NeMo Guardrails | 雲端內容安全過濾 | pydantic | 格式驗證用 Pydantic：值得 |

## 10. 哪些值得用 Python 自己建

自建前問三題。三題都是「是」才自建，否則先找現成的。

1. 它是一張表加幾十行程式嗎？
2. 它的規則和你的業務綁在一起嗎？
3. 能用固定案例（golden cases）驗證嗎？

**永遠不自建**：加密、登入（IdP）、DB、Broker、Kubernetes。

| 自建項目 | 做法 | 一定要配 | 改用現成方案的時機 |
|---|---|---|---|
| State Machine | 轉換表放 DB，trigger 檢查 | 每個狀態只有一個寫入者。只有 migration 能改轉換表 | 流程跨天、多步補償 → Temporal |
| CAS 領單 | `UPDATE ... WHERE status = <舊狀態>`，看影響列數 | 完成時也帶 `attempts`（fencing token） | 不需要，這是 DB 基本功 |
| Lease + Reaper | 領單時寫 lease，過期放回 `claimed_from` | `attempts` 上限 → dead letter → 通知人 | 工作量大、要監控 → Celery、Dramatiq |
| Postgres Queue Worker | `FOR UPDATE SKIP LOCKED` | Idempotent consumer。Reaper | 吞吐量高、跨語言 → RabbitMQ、Kafka |
| Outbox + Relay | 同 transaction 寫事件。輪詢送出後標 `sent_at` | 先送再標記（at-least-once）。CAS 影響 1 列才寫事件 | 延遲要低、列數大 → Debezium |
| Idempotent Consumer | `processed_events` 主鍵 | 與處理動作同一個 transaction | 不需要 |
| Scanner / Executor | min-heap 找下一個 deadline | 觸發前重讀排程。Scanner 保持排程表新鮮 | 百萬級 → Timing Wheel。跨天 → Temporal |
| Single-flight Cache | 同一個 key 只讓一個請求重算 | 鎖有過期時間。等待有上限。拿到鎖後再看一次 cache | 跨 pod 共用 → Valkey / Redis |
| Audit Trigger | DB trigger 寫只能追加的表 | `set_config(..., true)`（只在該 transaction 有效）。缺 `actor` 就拒絕 | 法規要求專用稽查平台 |
| Freshness Watchdog | 掃 completion marker，對照 deadline | marker 不在才算遲到。過濾維護窗口 | 資料平台已有 → dbt freshness、Great Expectations |
| Release + Pointer | 寫完整組，再切 pointer | manifest 帶 checksum。發布前整組驗證 | 不需要 |
| Saga 狀態表 | 存每一步的狀態與補償 | 每步帶 idempotency key。補償失敗 → dead letter | Temporal |
| Webhook 發送 | Outbox + 重試 + HMAC 簽章 | 對方要能用 event id 去重 | 量大 → Svix |
| Fake Adapter | `FakeClock`、`FakePaymentGateway` | domain 不能 import infra（用 Semgrep 檢查） | 不需要 |

**三段最常用的 SQL**

```sql
-- CAS 領單：只有一個 worker 會成功
UPDATE orders
SET status = 'PAYING', attempts = attempts + 1,
    lease_until = now() + interval '5 minutes', claimed_from = status
WHERE id = $1 AND status = 'INSPECTED'
RETURNING attempts;  -- 0 列 = 別人已經領走
```

```sql
-- Relay：先發送，再標記 sent_at（at-least-once）
SELECT id, payload FROM outbox
WHERE sent_at IS NULL
ORDER BY id
LIMIT 100
FOR UPDATE SKIP LOCKED;
-- 發送成功後：UPDATE outbox SET sent_at = now() WHERE id = ANY($1);
```

```sql
-- Idempotent consumer：同一個 transaction 內
INSERT INTO processed_events (consumer, event_id) VALUES ($1, $2)
ON CONFLICT DO NOTHING;  -- 影響 0 列 = 重複，直接略過
-- 影響 1 列才執行處理動作，再 COMMIT
```

## 11. 小規模服務的預設組合

先用「預設」。只有第三欄的條件成立，才加新元件。

| 層 | 預設（夠用的最小集合） | 什麼時候再加 |
|---|---|---|
| 入口 | DNS、LB（或 Ingress）、一個 FastAPI 當 Gateway + BFF | 多種消費者、要限流與統一入口 → Kong、APISIX |
| 執行 | Service + 一組 Worker（Postgres `SKIP LOCKED`）、K8s CronJob | 要重試、排程、監控 → Dramatiq、Celery。跨天多步 → Temporal |
| 訊息 | Postgres Outbox + 輪詢 Relay + `processed_events` | 跨團隊、高吞吐 → Pub/Sub、NATS JetStream、Kafka |
| 資料 | Postgres（含 `jsonb`、pgvector）、Object Storage | 讀多 → Valkey。要全文搜尋 → OpenSearch。大量分析 → Lakehouse + Trino |
| 安全 | 公司 IdP（例如 Keycloak）、PyJWT 驗證、DB 權限 + RLS、Secret Manager | 授權規則多 → OPA、Casbin |
| 觀測 | 結構化 Log、Metrics、Health Check、Alert | 服務變多 → Tracing（OpenTelemetry）。有可用性約定 → SLO |
| 交付 | CI/CD、Migration 工具、Semgrep 規則、golden cases | 多環境 → GitOps、IaC（OpenTofu） |

## 12. 來源

元件與方案名稱主要是一般業界知識。授權與維護狀態會變，選用前請再確認。下列兩份是實際打開確認過的授權資料。

- What is Valkey（redis.io）：https://redis.io/blog/what-is-valkey/ 。Valkey 為 BSD 3-Clause。Redis 8 為三種授權可選。
- OpenTofu vs Terraform（2026 年 11 月，Scalr）：https://scalr.com/learning-center/opentofu-vs-terraform 。OpenTofu 與 Terraform 的授權、治理與版本。Vault 改用 BSL 1.1。

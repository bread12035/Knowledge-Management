---
id: build-vs-buy
title: 元件由便宜到貴選，少數才自建（Build vs buy）
type: pattern
summary: 每個元件依「公司平台已有 → Postgres 能做 → Python 套件 → 新的開源或託管服務 → 自建」由便宜到貴選；自建只留給一張表加幾十行、和業務綁在一起、能用 golden cases 驗證的東西
domains: [system-design]
sources: [raw/system-design/system-design-component-cheatsheet.md#1, raw/system-design/system-design-component-cheatsheet.md#2, raw/system-design/system-design-component-cheatsheet.md#10, raw/system-design/system-design-component-cheatsheet.md#11]
evidence: [討論結論]
related: [postgres-hub, golden-regression-gate, reliable-event-processing, worker-pool-claim, gg-recycling-case-study, shared-model-pvc]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 元件由便宜到貴選，少數才自建（Build vs buy）

> 每個元件依「公司平台已有 → Postgres 能做 → Python 套件 → 新的開源或託管服務 → 自建」由便宜到貴選；自建只留給一張表加幾十行、和業務綁在一起、能用 golden cases 驗證的東西

## 重點
- 選擇順序由便宜到貴：公司平台已有的（K8s、物件儲存、IdP）→ Postgres 能做的（queue、cache、search、cron）→ Python 套件 → 新的開源或託管服務 → 自建 {討論結論}
- 自建前問三題，三題都是「是」才自建：是一張表加幾十行程式嗎？規則和業務綁在一起嗎？能用 golden cases 驗證嗎？{討論結論}
- 永遠不自建：加密、登入（IdP）、DB、Broker、Kubernetes {討論結論}
- 值得自建的通常是小而和業務綁在一起的：狀態機、CAS 領單、Relay、Idempotent consumer、Audit trigger {討論結論}
- 先用預設的最小集合，只有「什麼時候再加」的條件成立才加新元件 {討論結論}

## 細節
**自建時一定要配的東西** {討論結論}：
- 狀態機：每個狀態一個寫入者、只有 migration 能改轉換表；流程跨天、多步補償改用 Temporal
- CAS 領單 + lease + reaper：完成時帶 `attempts`；配 `attempts` 上限 → dead letter → 通知人；工作量大改用 Celery、Dramatiq
- Outbox + relay：先送再標記、CAS 影響 1 列才寫事件；延遲要低、列數大改用 Debezium
- Single-flight cache：鎖有過期時間、等待有上限、拿到鎖後再看一次 cache
- Audit trigger：`set_config(..., true)`、缺 actor 就拒絕；法規要求專用稽查平台時才改用現成
- Fake adapter：配「domain 不能 import infra」的 Semgrep 規則

**小規模服務的預設組合** {討論結論}：
| 層 | 預設 | 什麼時候再加 |
| --- | --- | --- |
| 入口 | DNS、LB / Ingress、一個 FastAPI 當 Gateway + BFF | 多種消費者、要限流 → Kong、APISIX |
| 執行 | Service + Postgres `SKIP LOCKED` worker + K8s CronJob | 要重試監控 → Dramatiq、Celery；跨天多步 → Temporal |
| 訊息 | Postgres outbox + 輪詢 relay + `processed_events` | 跨團隊、高吞吐 → Pub/Sub、NATS JetStream、Kafka |
| 資料 | Postgres（`jsonb`、pgvector）+ 物件儲存 | 讀多 → Valkey；全文 → OpenSearch；大量分析 → Lakehouse + Trino |
| 安全 | 公司 IdP、PyJWT、DB 權限 + RLS、Secret Manager | 授權規則多 → OPA、Casbin |
| 觀測 | 結構化 log、metrics、health check、alert | 服務多 → OpenTelemetry；有可用性約定 → SLO |
| 交付 | CI/CD、migration 工具、Semgrep、golden cases | 多環境 → GitOps、OpenTofu |

## 在設計中怎麼用
- 設計新服務時，每加一個元件先寫下「為什麼 Postgres 或現有平台做不到」。
- 自建的部分一定配 golden cases（[[golden-regression-gate]]）；三題有一題答「否」就用現成的。

## 相關
- [[postgres-hub]]：Postgres 能做的先用 Postgres
- [[golden-regression-gate]]：自建的前提之一
- [[reliable-event-processing]]：outbox、relay、去重的組合
- [[worker-pool-claim]]：自建的 CAS 領單
- [[gg-recycling-case-study]]：預設組合的實際案例
- [[shared-model-pvc]]：用平台已有的 K8s 與物件儲存共用模型檔

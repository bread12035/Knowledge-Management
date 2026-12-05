---
source_project: system design & code style
source_file: claude/case-study-3c-recycling-service-system-design-catalog.md
title: Case study：3C recycling service（GG）— System design catalog
first_exported: 2026-12-06
updated: 2026-12-06
---
# Case study：3C recycling service（GG）— System design catalog

> 設計項目總表。每個項目列出：要解決的問題、目前的決定、狀態，以及記錄在哪份文件。
> 來源：2026-12-03 系統設計討論。有新的決定或新的主題，就在這裡加一列。

## 1. 文件清單

| 簡稱 | 文件名稱 | 主要內容 |
|---|---|---|
| workflow | `case-study-3c-recycling-service-workflow-to-module-and-state` | 需求流程、模組切分、狀態機、狀態所有權、seam、決定紀錄 |
| seq-vs-pool | `case-study-3c-recycling-service-sequential-vs-worker-pool` | 並行模型、CAS、lease 與 reaper、idempotency key、fencing token |
| event-vs-api | `case-study-3c-recycling-service-event-vs-api` | 模組間溝通、event 的兩種做法、idempotent consumer |
| outbox | `case-study-3c-recycling-service-transactional-outbox-two-infra-update-at-the-same-time` | 兩個系統不能同時成功或同時失敗 |
| audit-log | `case-study-3c-recycling-service-audit-log` | 每次狀態轉換都可稽查（trigger 寫入） |
| db-selection | `case-study-3c-recycling-service-db-selection` | 為什麼用 Postgres |
| authn-authz | `case-study-3c-recycling-service-authn-authz` | 權限要跟狀態一起看、服務身份、事件不帶權限 |
| exception-handling | `case-study-3c-recycling-service-exception-handling` | 例外流程要和狀態一起設計、價格不符的支線 |
| schema | `case-study-3c-recycling-service-database-schema-design` | 五張表的欄位、約束、權限、轉換表（SSOT） |

## 2. 已討論的項目

| # | 主題 | 要解決的問題 | 目前的決定 | 狀態 | 紀錄的 context |
|---|---|---|---|---|---|
| 1 | 模組切分 | 把業務流程拆成幾個模組，各自負責什麼 | Customer、Valuation、Payment、Disposition，另外新增 Inspection（收貨與檢查） | 已決定 | workflow：第 2、5 節 |
| 2 | State machine（狀態機） | 四個模組處理同一台手機，沒有人知道它現在到哪一步 | 主線：`DRAFT` → `QUOTED` → `OFFERED` → `ACCEPTED` → `RECEIVED` → `INSPECTED` → `PAYING` → `PAID` → `RESOLD` 或 `RECYCLED`。另有 `PAY_FAILED` 與價格不符的支線 | 已決定 | workflow：第 3、4、6 節 |
| 3 | State ownership（狀態所有權） | 兩個模組都能改同一個狀態，會互相覆蓋，也查不出是誰改的 | 每個狀態只有一個模組能寫入。`OFFERED` 屬於 Valuation | 已決定 | workflow：第 7 節 |
| 4 | 付款時機 | 先付款還是先收貨 | 付款在收貨檢查之後。設備收到前不付錢 | 已決定 | workflow：第 5、8 節 |
| 5 | Seam 與測試介面 | 測試時不想真的扣款，也不想真的等時間 | 每個模組透過 seam 對外。介面同時是測試面。一個 adapter 是假想的 seam，兩個才是真的 | 草稿（細節在模組設計時討論） | workflow：第 9 節 |
| 6 | 並行模型 | 誰來推進狀態，要幾個 worker | 自動步驟（付款、處置）用 worker pool。估價用 sync。人工步驟不用 worker。partition by key 目前用不到 | 已決定 | seq-vs-pool：第 3、8、9、10 節 |
| 7 | CAS 防撞 | 兩個 worker 拿到同一張單，只能有一個成功 | 狀態欄位本身就是 version token，每次轉換是一次 CAS。不在持有 DB 鎖時呼叫外部 API，所以用 `PAYING` 中間狀態 | 已決定 | seq-vs-pool：第 4 節 |
| 8 | Lease、Reaper、Idempotency key | worker 當機後，單卡在 `PAYING`，也不知道付了沒 | 領單時寫入 lease。Reaper 回收過期的單，放回 `claimed_from`。`attempts` 超過上限轉 `PAY_FAILED`。`payment_key` 領單時產生、存進 DB、重試時重用 | 已決定（`claimed_from` 為預設，`PAYABLE` 為備案） | seq-vs-pool：第 5 節。schema：第 2 節 |
| 9 | 寫入共用位置 | 分流之後，兩個 pod 仍可能寫到同一個共用位置 | 分區的 key 要和被保護的資源是同一種 key。共用位置要做 CAS，或只有一個寫入者 | 已決定 | seq-vs-pool：第 6 節 |
| 10 | Sync、async 與 sequential、pool | 把「要不要等結果」和「有幾個 worker」混在一起 | 兩條獨立的軸。中間狀態的來源是「可能當機」加上「外部副作用」，不是 worker pool | 已決定 | seq-vs-pool：第 7 節 |
| 11 | API 或 event | 每個交接點用哪種溝通方式 | 交接點 1、3 用 API。2、4、5、6 用 event（2 是草稿）。判斷用三個問題 | 已決定 | event-vs-api：第 4、6 節 |
| 12 | Event 的兩種做法 | 什麼時候需要 outbox | 模組之間的自動交接用「狀態即事件」（前提：共用同一個 Postgres）。通知客戶用「訊息事件」（outbox） | 已決定 | event-vs-api：第 7 節 |
| 13 | Transactional outbox | 寫入 DB 和發出事件是兩個系統，不能同時成功或同時失敗（dual write） | 狀態更新和事件寫入同一個 transaction。Relay 先發送再標記，所以是 at-least-once。CAS 影響 1 列才寫事件 | 已決定 | outbox：全文 |
| 14 | Idempotent consumer | 事件可能重複送達 | 接收端用 `processed_events`，主鍵是 `(consumer, event_id)`，和處理動作同一個 transaction。外部副作用靠外部系統的 idempotency key | 已決定 | event-vs-api：第 8 節。schema：第 6 節 |
| 15 | Audit log | 稽查要知道誰、何時、從哪個狀態改到哪個狀態、為什麼 | 只能追加的表，由 DB trigger 寫入。記 `writer`（DB 身份）與 `actor`（真人或服務）。缺 `actor` 就拒絕。服務身份無 `INSERT` 權限 | 已決定 | audit-log：全文。schema：第 4 節 |
| 16 | DB 選擇 | 狀態要存在哪種資料庫 | Postgres，彈性欄位用 `jsonb`。MongoDB 可行但不建議。單一 JSON 不行 | 已決定 | db-selection：全文 |
| 17 | 權限與狀態 | 人的請求要有權限，只擋模組不夠 | 權限要跟狀態一起看：授權檢查 = 角色 + 範圍 + 目前狀態。權限表與轉換表是同一張表的兩個面向。每一層都做 AuthN 與 AuthZ（沿用既有決定） | 已決定（權限表為草稿） | authn-authz：第 1–5 節 |
| 18 | 服務身份與事件不帶權限 | 自動化 worker 沒有使用者在線，要用什麼身份行動 | 每個服務一個 service account，最小權限。reaper 與 worker 分開。事件只帶事實，接收者用自己的身份，真相以 DB 為準 | 已決定（服務身份表為草稿） | authn-authz：第 6、7 節 |
| 19 | 例外流程：價格不符 | 檢查後實測狀況與描述不符，沒有狀態能表示「價格要重談」 | 例外要和狀態一起設計。支線：`MISMATCH` → `REOFFERED` → `REACCEPTED` 或 `REJECTED` → `RETURNING` → `RETURNED`。客戶拒絕後寄回設備。付款金額用最新出價 | 已決定（新狀態與權限列為草稿） | exception-handling：全文 |
| 20 | Fencing token | 慢的 worker 在被接手後，仍可能把狀態寫壞 | 領單與完成的 CAS 都帶 `attempts`。過期的 worker 影響 0 列，停手 | 已決定 | schema：第 2 節。seq-vs-pool：第 5 節 |
| 21 | 轉換表（SSOT） | 轉換規則散在程式碼，DB 無法擋住不合法的轉換，也擋不住個人帳號直接改 | `order_transitions` 放在 DB，trigger 每次更新前檢查。只有 migration 能改。狀態圖從它產生 | 已決定（內容為草稿） | schema：第 3 節 |
| 22 | `outbox` 與 `processed_events` 的表設計 | 守住事件不丟、不重 | `outbox`：`sent_at`、部分索引、Relay 只能更新 `sent_at`。`processed_events`：主鍵 `(consumer, event_id)` | 已決定 | schema：第 5、6 節 |

## 3. 尚未討論的項目

| # | 主題 | 要解決的問題 | 狀態 | 紀錄的 context |
|---|---|---|---|---|
| 23 | 程式碼設計：模組與 pod 切分 | 各個模組要不要放在同一個 pod，程式碼邊界與部署邊界怎麼切 | 進行中 | 尚未記錄 |
| 24 | 轉換表驅動 outbox | 加一欄 `emits_event`，由 trigger 自動寫 outbox，程式不會忘 | 尚未開始 | 尚未記錄（schema 第 10 節列為待討論） |
| 25 | 例外流程：時間與取消 | 客戶太久沒回應新價、逾期沒寄出設備、客戶中途取消。時間也會觸發狀態轉換 | 尚未開始 | 尚未記錄（exception-handling 第 9 節列為待討論） |
| 26 | 估價模組內部 | 估價怎麼可重現、可稽查：存下演算法版本與輸入。估價的有效期限。市場熱度資料從哪來 | 尚未開始 | 尚未記錄 |
| 27 | 卡單偵測與告警 | `PAYING` 有 reaper。其他狀態卡太久（例如 `ACCEPTED` 很久沒簽收），誰發現、誰通知人 | 尚未開始 | 尚未記錄 |
| 28 | 持久佇列選型 | 訊息事件要用哪種 queue，重啟後事件還在 | 尚未開始 | 尚未記錄（可參考 `pubsub-vs-nats-jetstream-comparison`） |
| 29 | 驗證案例（golden cases） | 改規則前，先跑固定的案例：全成功、付款中途當機、價格不符 | 尚未開始 | 尚未記錄 |
| 30 | 資料保留 | `outbox`、`processed_events`、`order_audit` 保留多久。保留期限要比事件最久可能重送的時間更長 | 尚未開始 | 尚未記錄 |

## 4. 留到模組設計時討論的項目

| 主題 | 要解決的問題 | 紀錄的 context |
|---|---|---|
| 付款系統的 idempotency key | 付款系統需要支援（已決定）。如何支援，以及不支援時怎麼辦（重試前先查詢「這筆付了沒」，即對帳） | workflow：第 8 節。seq-vs-pool：第 5 節 |
| Notification 模組 | 通知要不要獨立成一個模組 | event-vs-api：第 7 節（例子）。workflow：第 12 節 |
| 各模組的介面、adapter 與測試案例 | 每個模組對外的介面長什麼樣，測試用的假物件怎麼設計 | workflow：第 9 節 |
| 交接點 2 的細節 | 會計審核是人工動作，輸入的方式用 API 還是別的方式 | event-vs-api：第 6 節 |
| 設備資料抹除 | 回收手機會有客戶資料。這是否在範圍內，需要使用者確認 | 尚未記錄 |
| 被拒絕的嘗試 | CAS 影響 0 列的嘗試，要不要記錄在別處（例如應用程式的 log） | audit-log：第 7 節 |
| 稽查人員角色 | 這個角色是否需要，以及它的範圍 | authn-authz：第 8 節 |
| 權限與 API 的對應 | 權限的名稱與 scope 怎麼對應到每個 API | authn-authz：第 8 節 |
| 寄回的費用與流程、價格不符的容忍範圍 | 業務決定 | exception-handling：第 9 節 |
| 檢查結果（實測狀況）存哪裡 | 新表 `inspections`，或放進 `orders.device` | schema：第 10 節 |
| 出價歷史存哪裡 | 目前只有最新出價加 audit 的 `detail`。估價可重現的需求，在「估價模組內部」時討論 | schema：第 10 節 |
| RLS 規則、各 DB 角色的 `GRANT`、migration 流程 | 把權限設計落成 DB 設定 | schema：第 10 節 |

## 5. 怎麼更新這份目錄

- 新增一個設計主題：在「已討論」表加一列，寫明要解決的問題、決定、記錄在哪份文件。
- 尚未討論的項目討論完：把它從第 3 節移到第 2 節。
- 新的待討論項目：加到第 3 節或第 4 節。

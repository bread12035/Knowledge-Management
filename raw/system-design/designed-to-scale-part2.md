---
source_project: system design & code style
source_file: designed-to-scale-part2.md
title: Designed to Scale 筆記（第 2 份，共 3 份）
first_exported: 2026-12-20
updated: 2026-12-20
---
# Designed to Scale 筆記（第 2 份，共 3 份）

- 來源：https://designed-to-scale.vercel.app（作者 Dilum Sanjaya）
- 整理日期：2026-12-17
- 分成 3 份：part1 課程目錄與 Cheatsheets 單元 01–04；part2 單元 05–09；part3 跨課程 Cheatsheets（Numbers、Which one do I pick、Failure modes、Design interview）

## Cheatsheets（單元 05–09）

### Module 05 Reliability
所有東西終究會壞。怎麼撐過單一故障、不讓一個壞 client 或一個慢的依賴拖垮其他部分，並找出哪裡壞了。

**防線**（每一道接住前一道漏掉的）：Duplicate（每樣東西兩份，放不同 zone）→ Limit（每個 client 有預算，超額及早拒絕）→ Time out（及時放棄並有 fallback）→ 小心重試（backoff、jitter、限制次數）→ Circuit breaker（停止呼叫已掛的服務）→ Observe（metrics、logs、traces，對使用者感受到的問題發警報）。

**Redundancy & failover**
- 幾個 9：99% 一年停機 3.7 天；99.9% 8.8 小時（每月 43 分鐘）；99.99% 53 分鐘；99.999% 5 分鐘。
- 串連時可用性相乘：0.999³ ≈ 99.7%，一年約 26 小時。並聯時失敗機率相乘：兩份 99.9% 帳面上是 99.9999%，但實際較差，因為 failover 要時間，且它們共用建築、網路和你的 code。
- 副本必須獨立失敗：single point of failure 是任何單獨壞掉就讓系統掛掉的東西。Correlated failure 同時打中多份副本（共用電源、網路、機架、軟體版本、同一次錯誤設定推送）。副本分散到不同 availability zone（各有電源與網路的獨立機房），存活的 zone 要能獨自扛全部流量。Region 也會壞，但雙 region 很貴：跨海資料約落後 100 ms。
- Failover 的數字：偵測（連續 3 次 health check 失敗）10 秒 → 升級 follower 20 秒 → app 重連 30 秒。RTO（recovery time objective，多久恢復服務）約一分鐘；RPO（recovery point objective，可承受遺失多少最新資料）約 2 秒的非同步寫入，同步複製可降到零但每次寫入都變慢。
- 多數停機來自變更：有 bug 的版本同時上到兩個 zone 的所有伺服器，每份副本都在同一個 request 上 crash，相同的副本以相同方式失敗。Canary：一台或 1% 流量先上新版，比較錯誤率與 latency；變差就回滾（只有 1% 使用者短暫受影響），沒問題就逐步 10%、50%、100%，一次一個 zone。Feature flag：code 先以關閉狀態上線，逐步開啟，必要時立刻關閉。
- 沒測過的 failover 不會成功：從不執行的路徑會悄悄腐壞（設定漂移、備機太小、script 有錯字）。Chaos engineering：在上班時間故意弄壞東西，看系統能否應付。從小開始：規劃好的 game day，一次一種故障。

**Rate limiting**
- 一個每秒 5,000 request 的有 bug script 會餓死其他人，共享容量需要公平規則。把 limiter 放在 gateway，每個 client（API key、user id 或 IP）有預算；超額立刻回 429 Too Many Requests（在花費 API 成本之前），並用 Retry-After 告知何時再來，附上限額與剩餘量的 header。
- 計數演算法：Fixed window（每個整分鐘計數、:00 重置；邊界會漏：0:59 有 100、1:00 又 100，兩秒內 200）；Sliding window（計算滾動的最近 60 秒，消除邊界問題）；Token bucket（固定速率補充 token，每個 request 取一個；bucket 大小允許短暫爆量，補充速率限制平均）；Leaky bucket（把 request 排隊以固定速度放出，給脆弱的合作夥伴 API 穩定流量）。
- 多個 gateway 共用一個預算：十個 gateway 各自計數等於給 client 十倍限額。把計數器放在共享的快速 store（常用 Redis，每個 request 一次原子遞增約 1 ms），或犧牲一點準確度換速度：本地計數每秒同步。
- 分層限制：每個 user（擋單一失控 script）、每個 tenant（依客戶方案）、每個 endpoint（昂貴的較低）、全域（總上限）。只有 per-user 限制看不到同一客戶的 10,000 個守規矩使用者合起來吃掉 70% 容量。
- Load shedding：限制擋得住單一 client 霸占，但上線日所有人同時湧入，總量仍然太多。先丟背景工作（預載、推薦、分析），保住登入與結帳。故意讓部分 request 失敗，好過意外讓全部失敗。

**Timeouts & retries**
- Timeout：沒有上限的呼叫在等待時佔住 thread；一個依賴從 50 ms 變成 30 秒回應，一分鐘內就綁住全部 200 個 thread，造成 cascading failure。每個對外呼叫都設 timeout：略高於依賴的 p99，且短於你自己 caller 的 timeout。優雅降級：例如先收下訂單標為「付款處理中」，稍後再扣款。Deadline：把剩餘時間隨 request 傳下去，沒時間了就立刻停止。
- Retry：只重試下次可能成功的（timeout、503），400 只會再失敗一次。Exponential backoff（等 100、200、400 ms）；jitter（加隨機性，避免數千個 client 同一瞬間重試）；限制次數，並把重試限制在約 10% 流量（retry budget）。三次立即重試讓每次失敗變成四個 request，疊三層就是一次點擊最多 64 次呼叫。
- Circuit breaker：Closed（呼叫通過並計算失敗）→ Open（超過門檻就立刻失敗、不嘗試）→ Half-open（每 30 秒試一次，成功就關閉）。即使有 timeout，每次呼叫已掛的服務都要浪費 800 ms 才知道；breaker 停止詢問並逐步讓流量回來。
- Idempotency key：卡已扣款、回應在路上遺失、caller 重試，結果扣兩次。每筆訂單每次嘗試都帶同一個唯一 key，服務以該 key 儲存結果，重複的 request 拿回已存結果而不是再扣一次。任何可能被重試的操作都必須 idempotent。
- Bulkhead：每個依賴有自己的 pool（付款 40 個 thread、庫存 40 個、其餘給其他）。付款變慢時只會塞滿它的 40 個，瀏覽、搜尋、購物車照常。Timeout 限制一個呼叫能傷你多久，bulkhead 限制能有多少呼叫傷你。
- 依賴的狀況與對策：慢 → timeout 與 fallback；短暫不穩 → backoff 加 jitter 的重試；過載 → 退讓、retry budget；掛了 → circuit breaker；牽涉金錢 → idempotency key；眾多依賴之一 → 各自的 bulkhead。

**Observability**
- 三種訊號：Metrics（有沒有問題、在哪裡；時間序列數字加 dashboard）、Traces（時間花在哪；一個 request 的每一跳是一個 span，以 trace id 串起）、Logs（發生什麼、為什麼；帶時間戳的結構化 JSON 事件）。在 gateway 給每個 request 一個 id 並一路傳遞、寫進每行 log，用一個 id 過濾就能看到一個 request 的完整故事。
- 量什麼：RED（給 request）：Rate 每秒 request、Errors 失敗比例、Duration 看 p99 不看平均。USE（給機器）：utilization、saturation、errors。
- 對使用者感受發警報：SLI（例如結帳在 1 秒內完成）、SLO（30 天內 99.9%）、error budget（0.1% 可以慢）；過去一小時 1.4% 慢 = 燒 14 倍速度 → 呼叫值班。不要為「CPU 超過 80%」呼叫，常常觸發又沒意義。預算還在就出新功能，用完了就先修可靠性。
- 事故處理：先止血（回滾、恢復服務）；問「改了什麼」，把部署與設定變更標在 dashboard 上；事後再找 root cause；寫 blameless post-mortem（時間線、影響、root cause、防止再發生的行動）。
- 從警報到原因的例子：metrics 顯示庫存與 DB 都快，慢在付款路徑；一個 trace 顯示 2.4 秒中 2.1 秒在等第三方詐欺偵測 API；修正是 300 ms timeout 加快取分數，p99 從 2.4 秒降到 310 ms，同一個 dashboard 就能證明。要在需要之前先埋好監測，停機時才加 log 已經太晚。

**要記的數字**：99.9% 一年停機 8.8 小時、每月 43 分鐘；99.99% 一年 53 分鐘；三個 99.9% 串連約 99.7%；典型 failover 的 RTO 約 1 分鐘、RPO 約 2 秒；canary 用 1% 流量；429 搭配 Retry-After；3 次重試使負載 4 倍、疊三層 64 倍；重試約佔流量 10% 為上限。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| 所有「冗餘」副本一起掛 | 全在同一個機房 | 副本分散到不同 zone |
| 需要時 failover 沒作用 | 從來沒執行過 | game day 與 chaos test |
| 發版幾分鐘後所有副本 crash | 壞變更同時上到所有地方 | canary release；feature flag |
| 一個客戶的迴圈拖慢所有人的 API | 沒有公平規則 | gateway 上的 rate limiter |
| client 拿到好幾倍的限額 | 每個 gateway 各自計數，或 fixed window 邊界漏洞 | 共享計數器；sliding window 或 token bucket |
| 每晚都慢但每個使用者都在限額內 | 同一 tenant 的使用者加總 | 每個 tenant 的限制 |
| 上線日全部一起失敗 | 總需求超過容量 | 先 shed 低優先工作 |
| 一個慢依賴拖垮不使用它的頁面 | 無 timeout 的呼叫塞滿 thread pool | timeout、fallback 與 bulkhead |
| 吃力的服務一直無法恢復 | 立即重試放大負載 | backoff 加 jitter、retry budget、circuit breaker |
| 客戶被扣款兩次 | 回應遺失後重試 | idempotency key |
| 「很慢」但每台 CPU 都正常 | 看不到 request 在哪裡等 | 先看 RED metrics，再看 trace |
| 整晚呼叫值班卻沒事 | 對原因（如 CPU）發警報 | 對 error budget 燃燒速度發 SLO 警報 |
| 設定變更兩分鐘後錯誤飆高 | 就是那個變更 | 先回滾，之後再調查 |

### Module 06 Architecture
一個 codebase 還是很多服務：界線畫在哪、服務如何互相找到、跨服務如何保持資料正確，以及如何處理它們產生的大量資料。

**從一個 app 到多個服務**（只在團隊明確需要時才走下一步）：Monolith（一個 codebase、一次部署，從這裡開始）→ Modules（同一個部署單位內的嚴格界線）→ Strangle（前面加 gateway，一次搬出一個功能）→ 擁有自己的資料（每個服務一個 DB，要資料就問或聽事件）→ Discover（registry 讓服務互相找到）→ Saga（每步 commit，失敗時逐步撤銷）。

**Monolith vs microservices**
| | Monolith | Microservices |
|---|---|---|
| 團隊 | 一到少數 | 很多 |
| 部署 | 一起 | 各自獨立 |
| 呼叫 | process 內、快 | 走網路、會失敗 |
| 資料 | 一個 DB、join、transaction | 每服務一個 DB、saga |
| 維運 | 簡單 | 需要好工具 |
- Microservices 解決的是組織規模化的問題，還沒有這個問題時多半只增加成本。
- 畫界線：依業務能力切（Users、Catalog、Orders、Payments），不是依技術層。每個服務一個 DB：不共用 table、不跨服務 join；要資料就透過擁有者的 API 問，或聽它的事件。API gateway 給 client 單一入口。反模式 distributed monolith：服務互讀對方的 table 且必須一起發版，同時承擔 microservices 的網路成本與 monolith 的耦合。
- 需要 join 的畫面：訂單歷史要訂單加商品名稱，20 筆訂單就呼叫 Catalog 20 次（N+1 問題）。在本地保存顯示所需少數欄位的唯讀副本，由 ProductUpdated 事件更新；又變成一個查詢，Catalog 掛了也能用。副本是 eventually consistent，對歷史頁沒問題。
- 不弄壞鄰居：Payments 把 amount 改名 amount_cents，自己的測試都過，但所有結帳都失敗。Consumer-driven contract test：每個 consumer 發布它依賴的欄位，provider 的 build 在每次發版前跑這些 contract。新增欄位隨意，沒有 contract 需要時才移除。
- 遷移（strangler fig）：在 monolith 前加 gateway → 建一個新服務，只把它的路徑（如 /payments/*）導過去，其他仍到 monolith → 一次搬一個功能，每步都可上線、可回退 → monolith 夠小時退役。常見路徑：先做 modular monolith，只有團隊明確需要獨立時才把模組拆出去。

**Service discovery & gateways**
- Registry：寫在設定檔的位址會過期（autoscaling、部署、crash 一天替換 instance 很多次）。每個 instance 啟動時註冊並送 heartbeat，漏 3 次就移除；caller 問「payments 在哪」並快取清單幾秒。Registry 是 3 或 5 個節點以多數決同意的叢集（etcd、Consul、ZooKeeper）；連不到時 caller 沿用最後已知的清單。
- 誰挑 instance：Client-side（caller 拿清單自己做負載平衡；沒有額外跳轉；每個 client 都要有這段邏輯）vs Server-side（caller 用一個固定名稱，由 proxy 挑；多一跳；client 保持簡單）。DNS 也行（內部服務名稱回傳健康的 IP），但 TTL 要短並在連線錯誤時重試，因為有些 runtime 會永久快取答案。
- 活著不等於就緒：Liveness（process 在跑）vs Readiness（現在能服務 request）。instance 就緒後才列入，並逐步增加流量比例（slow start）；停止是反過來：取消註冊、讓進行中的 request 跑完（draining）、再停止。略過這步，每次部署後 30 秒內會有部分呼叫 timeout。
- Service mesh：服務間每個呼叫都需要 timeout、重試、circuit breaker、加密與 metrics；五種語言的服務就有五套各有 bug 與預設值的實作。Mesh 在每個服務旁跑一個小 proxy（sidecar），服務只跟 sidecar 說話，sidecar 負責找 instance、重試、timeout、加密（mTLS）與回報 metrics；control plane 把最新 instance 與 policy 推給每個 sidecar。代價：每次呼叫多兩個本地跳轉，以及真實的維運複雜度；服務很多時值得，只有少數幾個時太重。
- API gateway：app 與瀏覽器的單一入口；負責驗證、rate limit、終結 TLS、把每個路徑導到對的服務。client 不知道內部配置，所以可以自由拆分、合併、搬移服務。Backend-for-frontend：每種 client 一個 gateway，為 mobile 或 web 調整回應。

**Sagas & distributed transactions**
| | Two-phase commit | Saga |
|---|---|---|
| 做法 | 大家先 prepare 並上鎖，再全部 commit 或全部 rollback | 每步立刻 commit，失敗時撤銷前面的步驟 |
| 做一半的狀態 | 永遠看不到 | 短暫看得到 |
| 鎖 | 跨服務持有直到決定 | 不跨服務持鎖 |
| 中途 crash | 參與者帶著鎖等待 | orchestrator 從存檔狀態繼續 |
| 需要 | 每個參與者都支援 | 每一步都有補償動作 |
- BEGIN … COMMIT 只在單一 DB 內有效，跨服務沒有內建的「全部撤銷」。
- Saga 例子：訂機票（補償：取消機票）→ 訂飯店（補償：取消飯店）→ 租車（沒車了）→ 反向執行補償：先取消飯店再取消機票。補償是新的動作，不是 rollback；退款不等於從沒扣過款。
- 誰來跑：Orchestration（一個 orchestrator，持久化的狀態機；流程集中一處；適合較長的 saga）vs Choreography（沒人主導，服務對事件做反應；流程散在各服務；適合步驟少的短 saga）。Temporal、AWS Step Functions、Camunda 等 workflow engine 就是 orchestrator：持久、可續跑、可觀測。
- 步驟排序：最可能失敗的放前面（先確認有車）；機票與飯店先以 pending 保留而非確認；最難撤銷的放最後（刷卡）；然後確認並寄 email。別人看得到 saga 做一半的狀態，有些步驟收不回（email 已寄出）。
- 每一步的三條規則：可安全重複（重啟的 orchestrator 會重送步驟；把 saga id 加步驟當 idempotency key，回傳既有的預訂）；撤銷最終必須成功（用 backoff 重試，幾小時後仍卡住就進人工處理佇列）；timeout 代表未知而非失敗（去問服務，或用同一個 key 重試）。

**Batch & stream processing**
- Batch 回答「發生了什麼」，新鮮度以小時計，複雜度低，修 bug 就對同一批檔案重跑；Stream 回答「正在發生什麼」，新鮮度以秒計，複雜度較高，修 bug 要重播保留的 log。除非明確需要秒級，先用 batch，只為少數需要的結果加 streaming。無論哪種，都別把重分析放在正式 DB 上：把事件附加到便宜的 object storage 或 stream。
- Map、shuffle、reduce：每個 worker 讀自己的區塊並計數（map）→ 相同 key 的計數送到同一個 worker（shuffle）→ 該 worker 加總（reduce）。20 億事件用 100 個 worker 約 20 分鐘。Skew：一支爆紅影片讓 40% 的列送到同一個 reducer，整個 job 等最慢的那個；combiner 在 mapper 先預先彙總，salting 把熱 key 拆到十個 reducer。
- Window：stream 永不結束，所以每個計數都需要時間範圍。Tumbling（固定切片，如每分鐘觀看數）、Sliding（最近 10 分鐘、每分鐘算一次）、Session（活動爆發段）。Window 之間突然跳升正是「熱門」或詐欺的樣子。
- 遲到與重複事件：event time 是發生時間而不是抵達時間（地鐵裡的手機兩小時後才上傳觀看紀錄）。Watermark（如「最多遲到 5 分鐘」）決定 window 何時夠完整可發布，遲到的事件之後再修正它的 window。用 event id 去重；「exactly-once」實際上是 checkpoint 加 idempotent 寫入。
- 落後：consumer lag 是串流系統的健康指標，以秒或事件數設警報。資料不會遺失（stream 都保留），但「即時」已是幾分鐘前。依 key 把 stream 分 partition，每個 processor 負責部分 partition，加 processor 就加吞吐量；partition 數是平行度的上限，要開得比現在需要的多。
- 計算不重複觀看者：精確計算 5,000 萬個 id × 16 bytes 約 800 MB；HyperLogLog 只要 12 KB、誤差約 1%，且每支影片每個 window 都如此，不同機器與 window 的 sketch 可以直接合併。相關工具：count-min sketch 算頻率、t-digest 算百分位數。Dashboard 很少需要最後那 1% 的精度。

**要記的數字**：20 筆訂單 20 次呼叫（N+1 問題）；漏 3 次 heartbeat 就移除 instance；registry 3 或 5 個節點可撐過 1 或 2 台故障；service mesh 每次呼叫多 2 跳；遠端步驟有 3 種結果：成功、失敗、未知；20 億事件 100 個 worker 約 20 分鐘；HyperLogLog 12 KB 處理 5,000 萬 id、誤差約 1%；batch 結果是幾小時前、stream 是幾秒前。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| 報表的 bug 讓結帳 crash，六個團隊等每週一次發版 | 很多團隊在同一個部署單位 | 依業務能力拆服務 |
| 每個功能都要五個服務一起發版 | distributed monolith：共用 table、界線錯 | 先修界線；每服務一個 DB |
| 頁面每一列都呼叫另一個服務一次 | 跨服務的 N+1 | 由事件餵的本地唯讀副本 |
| 鄰居部署後你的呼叫壞了 | 你依賴的欄位被改名 | consumer-driven contract test |
| 一半的呼叫打到沒人回應的位址 | 位址寫死在設定 | 有 heartbeat 的 service registry |
| 呼叫還在打已消失的 instance | DNS 答案快取太久 | 短 TTL；連線錯誤時重試 |
| 每次部署或擴充後 30 秒 timeout | instance 還沒就緒就有流量 | readiness check、slow start、draining |
| 訂了機票飯店卻沒車 | 一個動作跨多個 DB | 有補償動作的 saga |
| coordinator 掛掉時座位一直被鎖 | two-phase commit 會阻塞 | saga：不跨服務持鎖 |
| 旅客被收兩間房的錢 | crash 後 saga 步驟重複 | 每一步都有 idempotency key |
| Dashboard 查詢拖慢整個 app | 在正式 DB 上做分析 | batch job 寫入 data warehouse |
| 一個 task 跑好幾小時、其他 99 個幾分鐘就完成 | key 傾斜 | combiner；對熱 key 做 salting |
| 「即時」dashboard 是幾分鐘前的 | consumer lag | 更多 partition 與 processor |
| 離線過的手機計數錯誤 | 依抵達時間計數 | event time、watermark 與 event id |

### Module 07 Security
證明使用者是誰、檢查他能做什麼，以及保護在網路上、在磁碟上、在你自己程式裡的資料。

**縱深防禦**（假設每一層總有一天會失守，確保後面還有一層）：證明身分（慢速加 salt 的 hash、第二因素、passkey）→ 保護 session（受保護的 cookie 或短效 token）→ 每個 request 都檢查（這個物件真的屬於呼叫者嗎？）→ 最小權限（每個服務只拿工作需要的權限）→ 加密傳輸（對外 TLS、對內 mutual TLS）→ 靜態加密（金鑰放 KMS、密碼類放 secrets manager）。

**Authentication**
- 存密碼：永遠不存密碼本身，存 hash（單向指紋）。用為密碼設計的 hash：argon2id、bcrypt 或 scrypt。每個使用者一個隨機 salt，讓相同密碼看起來不同。刻意放慢，約 100 ms 一次猜測，把數十億次猜測拉長成好幾年。MD5、SHA-256 是錯的工具：一張顯卡每秒可試數十億次。

| 攻擊 | 怎麼運作 | 防禦 |
|---|---|---|
| Credential stuffing | bot 用十億組外洩的 email 加密碼嘗試，因為大家重複使用密碼，約 0.5% 成功 | 依帳號與 IP 做 rate limit；拒絕已外洩的密碼；新裝置要額外驗證 |
| Phishing | 仿真頁面在幾秒內轉送密碼與一次性驗證碼 | Passkey：簽章綁定真正的網域 |
| 重設密碼 | token 可猜或永不過期；表單回「沒有這個 email 的帳號」 | 32 bytes 隨機、單次使用、15 分鐘；不論有無帳號都回同樣的話；重設後撤銷所有 session |
| Token 被偷 | log 裡找到的 token 在有效期間等同密碼 | access token 只活幾分鐘；refresh token 可撤銷 |

- 登入後：服務給瀏覽器一個隨機 session id 放在 cookie。HttpOnly（script 讀不到）、Secure（只走 HTTPS）、SameSite（不從其他網站送出）。把它當密碼看待：夠長、隨機、不放 URL 或 log、登出即失效。
- 第二因素：SMS 碼能擋密碼被偷（除非 SIM 被換），擋不住即時 phishing；App 碼或推播能擋密碼被偷，擋不住即時 phishing；Passkey 沒有東西可偷，也擋得住即時 phishing。Passkey 是存在裝置上的金鑰對，伺服器只存公鑰，被偷也沒用。
- 交給專家：「用 Google 登入」是建立在 OAuth 2.0 上的 OpenID Connect。App 把使用者導到 identity provider，對方回傳一個簽過名的 ID token（「這是 Alice」）。你驗證簽章，從不看到、儲存或外洩密碼。公司用同樣的概念做 single sign-on。

**Authorization**
- 每個 request 都檢查：登入不等於有權限。把 URL 裡的發票編號加一，不應該看到別家公司的發票。每個查詢都限縮到呼叫者（WHERE 條件同時比對 id 與呼叫者的組織）。對別人的物件回 404 而不是 403，不要證實它存在。預設拒絕：忘了檢查的 endpoint 應該失敗關閉。隱藏按鈕不是授權；隨機 id 有幫助，但不能取代檢查。
- 第二層：可寫欄位用 allow-list，直接存整個 request body 會讓使用者自己加上 admin 角色（mass assignment）。Row-level security：DB 本身依呼叫者的組織過濾每個查詢，連 SELECT * 也一樣。Audit log：誰在何時從哪裡看了什麼；只能附加，且被稽核的人碰不到。假設任何單一檢查總有一天會被忘記，確保還有第二道。
- 最小權限：元件的權限就是它 bug 的爆炸半徑。用 admin 帳號跑的報表服務，一個 SQL injection 就能倒出所有 table；給它只能讀發票 view 的唯讀帳號。處處適用：DB grant、雲端 IAM role、API scope、員工存取權。
- 三種描述「誰能做什麼」的方式：

| 模型 | 回答的問題 | 例子 |
|---|---|---|
| Roles（RBAC） | 這類使用者能做什麼？ | 會計可以編輯發票但不能核准 |
| Relationships（ReBAC） | 這個人為什麼看得到這個東西？ | 發票在 Q3 資料夾，分享給 Finance 團隊，Alice 在 Finance |
| 集中式 policy | 規則放在哪裡？ | 每個服務都問「Alice 可以編輯這張發票嗎？」並照答案執行 |

  角色要少而有意義。散落在二十個服務裡的 if 判斷會互相漂移，最後沒人說得出誰能核准發票。
- Confused deputy：代表使用者行事的服務用自己較大的權限執行查詢，結果回傳別的租戶的資料。要以使用者身分行事：轉送使用者的 token，或換成範圍更窄的 token。服務自己的憑證只用在沒有使用者要求的工作，例如夜間維護。

**Encryption & secrets**

| 在哪裡 | 用什麼 | 防的是 |
|---|---|---|
| 對外傳輸 | TLS（HTTPS）加 HSTS，瀏覽器永不退回 HTTP | 路徑上的任何人：Wi-Fi、ISP、被入侵的 router |
| 內部傳輸 | Mutual TLS：雙方都出示憑證 | 一台被入侵的機器讀到所有流量 |
| 靜態 | 加密的磁碟、DB 檔案與備份 | 遺失的磁碟、分享出去的 snapshot、公開的 bucket |
| End to end | 只有兩端裝置持有金鑰 | 伺服器本身被入侵 |

- TLS handshake：伺服器出示憑證 → 瀏覽器檢查 CA 的簽章 → 雙方協議新的 session key → 之後全部加密且防竄改。憑證會過期：自動更新（ACME），並在每個 endpoint 到期前 30 天發警報。
- Envelope encryption：放在資料旁邊的金鑰會跟資料一起被偷。金鑰放在 KMS，KMS 從不交出 master key。資料用 data key 加密，data key 再由 KMS 加密。輪替很便宜：新 master key 重新包裝每把小 data key，資料完全不用動。每次使用金鑰都有紀錄，存取權可撤銷。
- Secrets：寫在程式裡的密鑰會出現在 repo、build、log 與筆電。bot 幾分鐘內就能在公開 repo 找到金鑰。刪掉那一行沒用，它還在 git history 裡：撤銷並重新發一把。Secrets manager 在 app 證明身分後，只給它需要的東西。定期輪替、在 CI 掃描 commit、永不寫進 log。
- 最好是根本不持有：信用卡號 tokenize，由金流商保管卡片並回傳 token，你的 DB、log 與分析只看得到 token。End-to-end 加密：伺服器只儲存與轉送密文，代價是無法搜尋、過濾或備份可讀的訊息。最安全的敏感資料是你從沒存下的資料；先問需不需要，再決定怎麼保護。

**要記的數字**：每次密碼猜測刻意約 100 ms；約 0.5% 的 credential stuffing 會成功；重設 token 32 bytes、15 分鐘、隨機、單次使用；access token 應只活幾分鐘；別人的物件回 404 而非 403；憑證到期前 30 天預警；憑證效期 ≤ 90 天以逼出自動化；bot 幾分鐘內就會在公開 repo 找到金鑰。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| 外洩的備份暴露所有密碼 | 密碼存明文或用快速 hash | 加 salt 的 argon2id 或 bcrypt |
| 數千個帳號被盜，程式卻沒有漏洞 | 重複使用密碼的 credential stuffing | rate limit、外洩檢查、第二因素 |
| 有一次性驗證碼的人仍被 phishing | 假頁面即時轉送驗證碼 | Passkey |
| 外洩後攻擊者幾週後仍在登入狀態 | token 永不過期 | 短效 access token；可撤銷的 refresh token |
| 改 URL 裡的 id 就看到別人的資料 | 沒有擁有權檢查 | 每個查詢限縮到呼叫者；預設拒絕 |
| 使用者把自己變成 admin | Mass assignment | 可寫欄位 allow-list |
| 一個 injection bug 倒出所有 table | 服務用 admin 憑證執行 | 最小權限 |
| 報表含有別的租戶的資料 | Confused deputy | 以使用者身分行事；row-level security |
| 在咖啡店 Wi-Fi 上被讀到密碼 | 純 HTTP | 全面 TLS 加 HSTS |
| 凌晨三點整頁瀏覽器警告 | 憑證過期 | 自動更新；到期警報 |
| 公開 bucket 外洩客戶資料 | 備份沒加密 | 靜態加密，金鑰放 KMS |
| commit 後幾分鐘 API key 就被濫用 | 程式裡有密鑰 | 撤銷；secrets manager；CI 掃描 |

### Module 08 Shipping
在使用者發現之前就知道變更是安全的，並用可以收回的小步驟，快速把它送上正式環境。

**從 commit 到正式環境**（每次 push 走同一條路，任何一步變紅就停線）：Push（小變更併進 main）→ Test（在乾淨機器上跑 unit、integration、contract test）→ Package（每個 commit 一個不可變的 image）→ Stage（自動部署再跑 smoke test）→ Canary（先讓一小部分真實流量碰到它）→ Release（由 feature flag 決定誰看得到）。

**Testing**

| 層 | 數量 | 跑一次 | 檢查什麼 |
|---|---|---|---|
| End-to-end | 20 | 15 分鐘 | 像使用者一樣走完整流程 |
| Integration 與 contract | 200 | 4 分鐘 | 真實的鄰居：DB、別的團隊的 API |
| Unit | 2,000 | 30 秒 | 一次一個元件，其他用替身 |

- 把每個檢查盡量往下推：底層快又多，頂層少。倒過來的金字塔（多半是 end-to-end）代表跑一次一小時、隨機失敗，團隊不再相信紅燈。
- Unit test 與替身：一個函式、已知輸入、檢查輸出；不碰 DB、不碰網路，約 1 ms。Test double 代替其他部分：記憶體裡的假 DB、永遠回「approved」的 stub、記錄呼叫的 mock。替身只知道你告訴它的事；真正的供應商改了欄位名稱，所有 unit test 照樣通過。修 bug 前先寫測試：看它失敗、修程式、看它通過。
- Integration test：讓服務對真正的 DB 跑，DB 每次在 container 裡全新啟動。能抓到替身抓不到的：SQL 錯字、壞掉的 migration、型別不符。第三方仍用 stub，另外用一組較小的測試去打它們的 sandbox。
- Contract test：consumer 寫下它的期待（這個 request、回應要有這些欄位），provider 自己的 pipeline 每次變更都對照檢查；改名在對方 build 時就失敗，不會上線。Contract 可以取代服務間大部分緩慢的 end-to-end test。
- 頂層與更多：end-to-end 只留十幾個，給會賺錢的流程；它告訴你有東西壞了，但不告訴你是什麼。Flaky test 會讓團隊學會忽略失敗：等條件成立而不是等固定時間、控制時鐘、每個測試用自己的資料。Load test 找出延遲開始上升的點；failure test 刻意弄壞東西，檢查 timeout、重試與 failover。

**CI/CD & deployments**
- CI：每天多次把小變更併進 main，每次 push 都在乾淨機器上 build 與測試，pipeline 變紅就先停下來修。Continuous delivery：每個綠燈 build 自動到 staging，正式環境只差按一個按鈕。Continuous deployment：沒有按鈕，每個綠燈變更自己上線。Pipeline 維持在約 10 分鐘；太慢會讓大家又開始累積變更一起送。
- Build once：把 build 打包成不可變的 artifact（通常是 container image），用 commit 標記。同一個 image 被測試、staging 與上線，環境間只有設定不同。永遠不要為正式環境重新 build：重新 build 可能拉到不同的相依套件，變成沒人測過的程式。

| 策略 | 做法 | 回退 | 代價 |
|---|---|---|---|
| Rolling | 一次換掉幾台伺服器 | 再把舊版滾動部署一次 | 便宜，但回退慢 |
| Blue-green | 新版在舊版旁啟動，再一次切換全部流量 | 切回去：幾秒 | 發版期間需要兩倍容量 |
| Canary | 先給 5% 真實流量，比較錯誤率與延遲，再 25%、50%、全部 | 自動回退，很少使用者看到 | 需要可信的 metrics |

- 先擴後縮（expand, then contract）安全改欄位名：新增新欄位並同時寫兩個欄位 → 回填舊資料 → 改從新欄位讀 → 沒人用之後才刪舊欄位。部署期間新舊程式會同時跑在同一個 DB 上，所以永遠不要一步改名。
- Feature flag：部署是把程式碼搬到伺服器，發布是讓使用者看到，flag 把兩者分開。先給團隊、再給 1% 使用者、再給所有人。關掉只是改設定、不是部署：幾秒。Flag 是技術債：功能完全上線後就把它移除。
- 衡量交付（DORA 四指標）：部署頻率從每週 1 次到每天 20 次；commit 到上線從 2 週到 2 小時；失敗的部署從 30% 到 3%；恢復時間從 4 小時到 1 分鐘。在這裡速度與安全不是取捨：小、頻繁、可回退的變更兩者都改善。
- 大型發版為什麼痛：一週所有人的變更一次送出，壞了沒人知道是哪個變更造成的；「在我電腦上可以跑」代表 build 依賴某人的筆電；沒有記錄之前跑的是什麼版本，連回退都是猜的。

**要記的數字**：unit、integration、end-to-end 測試約 2,000、200、20；一個 unit test 約 1 ms；整條 pipeline 約 10 分鐘而不是一小時；每個 commit 一個 image，原封不動往下推；canary 先 5% 再 25%、50%；blue-green 發版期間 2 倍容量；安全改欄位名 4 步；DORA 4 指標：頻率、前置時間、失敗率、恢復時間。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| 使用者比你先發現 bug | 偶爾手動檢查 | 每次變更都跑自動化測試 |
| 測試全過，正式環境卻因欄位改名壞掉 | 替身與真實系統脫節 | integration 與 contract test |
| 別的團隊部署後你的服務壞了 | 沒有記錄你依賴什麼 | 在 provider 的 build 裡跑 contract test |
| 整套測試要跑一小時 | 倒過來的金字塔 | 把檢查往下推到 unit test |
| 大家一直按「重跑」直到變綠 | Flaky test | 修好原因，或刪掉那個測試 |
| 發版壞了，沒人知道是哪個變更 | 大而少的發版 | 小變更、每天出貨 |
| 「在我電腦上可以跑」 | 在筆電上 build | 在乾淨機器上跑的 pipeline |
| Staging 通過，正式環境行為卻不同 | 正式環境另外 build | Build once，推同一個 artifact |
| 壞的發版在有人發現前就到了所有使用者 | 一次全部切換、沒有對照 | 有自動回退的 canary |
| 回退要一小時 | 舊版已經不在跑 | Blue-green；feature flag |
| 每次動到 schema 的發版都出錯 | 舊程式碰到改名的欄位 | 先擴後縮 |

### Module 09 Whole Systems
同一套方法用三次：短網址、news feed、聊天 app，每個都由它的數字與「絕對不能出錯的事」來決定。

**一次設計討論的順序**（三個案例都照這個走，重點是方法而不是答案）：需求（必須做什麼、什麼最重要）→ 估算（量多大、每次寫入有幾次讀取）→ API 與資料（endpoint 與背後的 table）→ 初稿（符合需求的最簡單設計）→ 深入（找出最先壞的地方、修好、重複）→ 故障（某個元件掛了、cache 被清空、有人濫用）。

**HLD & LLD**
| | High-level（HLD） | Low-level（LLD） |
|---|---|---|
| 視角 | 整個系統 | 單一元件 |
| 組成 | 服務、儲存、佇列 | class、table、狀態 |
| 決定 | 誰跟誰溝通、資料放哪 | 每個元件內部怎麼運作 |
| 變動 | 很少，要大家同意 | 常常，團隊內決定 |
- 好的 HLD 一頁就放得下；某個方塊需要一段文字說明，那段文字屬於那個方塊的 LLD。
- 兩者交會處是 contract：HLD 定下元件的承諾（它的 API 與發布的事件），LLD 決定怎麼兌現。只要下單 API 與「已下單」事件的意義不變，團隊可以重寫方塊內的一切。改 contract 是 HLD 層級的變更：別人要同意，新舊要並存一段時間。
- LLD 要釘死的事：狀態與狀態間的轉換（訂單在已下單或已付款時可取消，廚房開始做之後就不行）；schema（欄位、型別、主查詢的 index，例如「我的訂單」用使用者 id 加建立時間）；邊界情況（付款呼叫 timeout、同一張訂單送來兩次）。多數正式環境 bug 都在這一層：沒人預料到的狀態變化、缺 index、重試導致扣兩次款。
- 每個箭頭都是取捨（以外送 app 為例）：訂單到外送員用事件而非直接呼叫，因為下單不該等找到外送員；付款用關聯式 DB，因為需要 transaction；外送員位置用快速的 key-value store，因為每秒 40,000 次寫入、每次覆蓋前一次。圖上每個箭頭與儲存都是有替代方案的決定，要能說出你放棄了什麼。
- 層級錯置：花 20 分鐘畫 class 圖，卻沒提每秒 40,000 次位置更新；方塊很完美，卻答不出「訂單怎麼保證不會扣兩次款」。由上而下做，再深入真正困難的一兩個地方。

**短網址（URL shortener）**
- 數字：每月 1 億個連結 ≈ 每秒 40 次寫入；每個被開 100 次 ≈ 每秒 4,000 次讀取；晚間尖峰 ×3 ≈ 每秒 12,000 次讀取；保存 5 年共 60 億筆 ≈ 3 TB。「每次寫入 100 次讀取」代表要 cache；「3 TB 的 key → value」代表要分散到多台機器。

| 問題 | 決定 | 原因 |
|---|---|---|
| 短碼 | 打亂過的計數器，以 base 62 表示 | 不用檢查就唯一：62⁷ ≈ 3.5 兆 |
| 讀取路徑 | 前面放 cache，回 302 | 每次寫入 100 次讀取，且連結永不改變 |
| 儲存 | Key-value，依短碼的 hash 分區 | 單一 key 查詢，3 TB |
| 點擊數 | 事件寫進 stream，每幾秒加總 | 附帶功能不放在關鍵路徑上 |
| 濫用 | Rate limit、目的地檢查、到期 | 一波 phishing 就會讓整個網域被封鎖 |

- 短碼從哪來：取 URL hash 的 7 個字元，約兩百萬個連結後就會碰撞、兩個使用者共用一個短碼；計數後轉 base 62，短碼依序產生、任何人都能逐一列舉；先打亂 id 或隨機挑 7 個字元，就唯一又猜不到。猜不到的短碼能減緩爬取，但不等於安全。
- 301 還是 302：301 是永久，瀏覽器會記住答案、你的負載最小，但點擊數、修改與到期都失效；302 是暫時，瀏覽器每次都問、負載較高，但能保留這些功能。多數短網址選 302，讓 cache 吸收成本。
- 容易踩的細節：負向快取（bot 整天請求隨機短碼，「沒有這個短碼」也要 cache）；連結不可變，所以 TTL 加 LRU 淘汰就是所需的全部失效機制；依建立日期分區會讓幾乎所有流量都打到「今天」，看起來隨機的短碼 hash 起來才平均。

**News feed**
- 數字：2 億使用者 × 每天開 10 次 ≈ 每秒 23,000 次 feed；每天 5,000 萬篇貼文 ≈ 每秒 600 篇；每篇貼文約 40 次 feed 讀取；一般使用者追蹤 200 個帳號。打開 feed 必須在 200 ms 內；新貼文可以晚幾秒出現，這份彈性正是設計可行的關鍵。

| | Pull：讀取時 fan-out | Push：寫入時 fan-out |
|---|---|---|
| 發文時 | 寫入一筆 | 透過佇列把 id 加進每個追蹤者的清單 |
| 開 feed 時 | 問 200 個作者、依時間合併 | 讀一份現成的清單 |
| 成本 | 23,000 × 200 = 每秒 460 萬次查詢 | 600 × 200 = 每秒 12 萬次 cache 寫入 |
| 弱點 | 每次讀取都要等最慢的 shard | 有 5,000 萬追蹤者的明星：5,000 萬次寫入，花超過 8 分鐘 |
讀取遠多於寫入時，把工作移到寫入時做。

| 問題 | 決定 | 原因 |
|---|---|---|
| 建 feed | 寫入時（push） | 每篇貼文 40 次讀取 |
| 名人（超過約 10 萬追蹤者） | 改用 pull，讀取時合併 | 否則每篇 5,000 萬次寫入 |
| Feed 內容 | 只存貼文 id，最新 800 則 | 每篇貼文只有一份，編輯與刪除只改一處 |
| 不活躍使用者 | 不 fan-out，回來時用 pull 重建 | 沒人讀的 feed 浪費記憶體 |
| 捲動 | Cursor：「比某篇貼文更舊的 20 則」 | 新貼文會讓頁碼位移 |

- 真相與便利：貼文與追蹤關係是 source of truth；feed 清單是衍生資料，永遠可以重建。Feed cache 被清空不會遺失任何東西，危險在於大量同時重建：延遲重建、限制重建數量、期間先提供較精簡的 feed。Pull 路徑永遠不會消失：它負責建立、修復與重建 feed。2 億份清單 × 800 個 id × 8 bytes ≈ 1.3 TB 記憶體。

**聊天系統**
- 數字：5,000 萬使用者 × 每天 40 則訊息 ≈ 每秒 23,000 則；× 200 bytes ≈ 每天 400 GB；尖峰同時連線 2,000 萬；每台伺服器 20 萬條連線 ≈ 100 台 gateway。不遺失、依序、只顯示一次；雙方都在線時 200 ms 內送達，但絕不能犧牲前三項。

| 問題 | 決定 | 原因 |
|---|---|---|
| 傳輸 | WebSocket，由「笨」gateway 持有 | 伺服器必須主動推送；2,000 萬條 socket |
| 路由 | 使用者 → gateway 的 registry，靠 heartbeat 保持新鮮 | 一條連線只存在一台機器上 |
| 耐久性 | 先儲存，再投遞 | 絕不遺失訊息 |
| 順序與重複 | 伺服器給的序號；裝置給的訊息 id | 時鐘與重試都不可信 |
| 離線 | 推播通知，再依 cursor 同步 | 所有缺口都走同一條路 |

- 一則訊息的流程：App 給訊息一個唯一 id，透過 WebSocket 送出 → 聊天服務儲存並蓋上該對話的下一個序號 → 這之後才顯示「已送出 ✓」→ 查 registry 找收件人，交給他的 gateway → 不在線就發推播，App 回來後同步「#41 之後的全部」。
- 群組與上線狀態：群組訊息只存一次，複製一份給每個在線成員；幾百人沒問題，10 萬人的頻道改成打開時才抓取。上線狀態是暫時性的：由 heartbeat 推得「在線」，只更新正在看的人，絕不儲存「輸入中…」。同一個產品兩種一致性等級：訊息耐久且有序，上線狀態盡力而為。
- Gateway 掛掉時：20 萬條 socket 同時斷線，但沒有訊息遺失，因為一切都先儲存了。危險在於重連風暴：App 用 exponential backoff 加 jitter 重連，各自註冊新 gateway 並從 cursor 同步。讓 gateway 保持「笨」，邏輯更新才不必斷掉 2,000 萬條連線；部署前溫和地 drain。

**要記的數字**：7 個 base-62 字元有 62⁷ ≈ 3.5 兆個短碼；短網址讀寫比 100:1；約 90% 的轉址在 cache 就結束；feed 讀取與發文比 40:1；pull 每秒 460 萬次查詢、push 每秒 12 萬次寫入；超過 10 萬追蹤者改用 pull；一台 gateway 約 20 萬條閒置連線；✓ 代表伺服器已儲存、✓✓ 代表已送達裝置。

**需求怎麼說 → 代表什麼 → 用什麼**
| 需求說 | 代表 | 用什麼 |
|---|---|---|
| 「轉址要快，幾乎不能失敗」 | 讀取路徑就是產品 | 前面放 cache；附帶功能移出關鍵路徑 |
| 讀取遠多於寫入 | 在寫入時做工 | 寫入時 fan-out；預先算好的清單 |
| 「晚幾秒沒關係」 | 允許 eventual consistency | 佇列與衍生資料 |
| 少數帳號比其他大上千倍 | 平均值掩蓋了 hot key | 混合做法：重量級的另外處理 |
| 每個查詢都是「拿這一個 key」 | 不用 join、不用多列 transaction | 依 hash 分區的 key-value store |
| 「絕不遺失訊息」 | 耐久性優先於投遞 | 先儲存，再投遞 |
| 「依序且剛好一次」 | 時鐘與重試不可信 | 伺服器序號；重試時沿用 id |
| 伺服器必須主動通知 client | 連線保持開啟、伺服器持有狀態 | WebSocket gateway 加 registry |
| 任何人都能註冊並建立東西 | 濫用會比流量先到 | Rate limit、內容檢查、到期 |
| id 會出現在 URL 裡 | 會被逐一列舉 | 打亂或隨機的 id，私密內容要有真正的存取控制 |

---
source_project: system design & code style
source_file: designed-to-scale-part1.md
title: Designed to Scale 筆記（第 1 份，共 3 份）
first_exported: 2026-12-20
updated: 2026-12-20
---
# Designed to Scale 筆記（第 1 份，共 3 份）

- 來源：https://designed-to-scale.vercel.app（作者 Dilum Sanjaya，互動動畫教學）
- 整理日期：2026-12-17
- 分成 3 份：part1 課程目錄與 Cheatsheets 單元 01–04；part2 單元 05–09；part3 跨課程 Cheatsheets（Numbers、Which one do I pick、Failure modes、Design interview）
- 範圍：只抓課程標題（依 Ryan 指示）。每課細節之後再用 Claude 自身知識補上。
- 網站結構：Learn（40 課、9 個單元，每課約 9–10 個步驟）、Practice、Blueprints、Cheatsheets 四個分頁。

## 課程目錄（40 課）

### 01. Foundations（3）
1. How a Request Travels
2. Latency & Throughput
3. Napkin Math

### 02. Scaling（5）
4. Vertical vs Horizontal
5. Load Balancing
6. Stateless Services
7. Caching
8. Content Delivery（CDN）

### 03. Data & Storage（11）
9. SQL vs NoSQL
10. Indexes
11. Storage Engines
12. Replication
13. Sharding
14. Consistent Hashing
15. Unique IDs at Scale
16. CAP & Consistency
17. Consensus & Leaders
18. Transactions & Isolation
19. Files & Media

### 04. Communication（4）
20. REST, RPC & GraphQL
21. Message Queues
22. Pub/Sub & Events
23. Real-time Updates

### 05. Reliability（4）
24. Redundancy & Failover
25. Rate Limiting
26. Timeouts & Retries
27. Observability

### 06. Architecture（4）
28. Monolith vs Microservices
29. Service Discovery
30. Sagas & Distributed Tx
31. Batch & Stream Processing

### 07. Security（3）
32. Authentication
33. Authorization
34. Encryption & Secrets

### 08. Shipping（2）
35. Testing
36. CI/CD & Deployments

### 09. Whole Systems（4）
37. HLD & LLD
38. Design a URL Shortener
39. Design a News Feed
40. Design a Chat System

## 已讀完的兩課（停止前讀到的重點）

### 1. How a Request Travels
跟著一次網頁載入走一遍，看時間花在哪。
- DNS 查詢約 20 ms，結果依 TTL 快取。
- TCP + TLS handshake 要 2 個 round trip（RTT），RTT 由距離決定，不是伺服器速度。
- 送出 request 再 1 個 RTT，加上 server 與 DB 處理；server 保持 stateless、資料放 DB，之後才能開很多台。
- 一頁還會再抓約 40 個檔案；HTTP/2 在同一條連線上多工傳送。
- 案例：慢查詢（DB 400 ms）要先量測再修 DB；遠距使用者（RTT 200 ms）要減少 round trip、把內容搬近（CDN、多區域）。
- 結論：155 ms 裡只有約 25 ms 是真的在運算，其餘都是網路往返。

### 2. Latency & Throughput
- Latency：一個 request 花多久；Throughput：每秒完成幾個。
- 使用率（utilization）接近 100% 時 latency 會突然暴增（hockey stick）；尖峰時建議維持 60–70%。
- 看 p50 / p99，不要看平均值；一頁有 30 個 request，約 1/4 的載入會碰到 p99。
- 加容量（或減少每個 request 的工作）降低使用率，就能壓低 latency。
- 距離造成的 latency 無法靠升級伺服器消除（光纖約 200 km/ms）。
- Little's Law：in flight = throughput × latency，可用來估 thread pool、connection pool 大小。
- Fan-out：等 100 台中最慢的一台，約 63% 的請求會碰到 tail；可用 hedged requests 改善。
- Batching：用一點 latency 換大量 throughput，適合 log、分析、批次匯入，不適合使用者在等的操作。

### 3. Napkin Math（只讀到第 1 步）
用粗估（order of magnitude）把產品需求換算成 req/s、伺服器數、儲存量；要依尖峰而非平均來估。

## Cheatsheets（單元 01–04）
各單元速查：重點、要記的數字、症狀對照。內容是我依網站 Cheatsheets 分頁整理的中文摘要。

### Module 01 Foundations
一次 request 的時間花在哪、負載下會怎樣、動手前怎麼用 napkin math 估規模。

**估算六步（求數量級，不求精確）**
1. 每日 requests = 使用者數 × 每人每天做幾次
2. 每秒 = ÷ 86,400（記成 100,000）
3. 尖峰 = 平均的 2–3 倍
4. 伺服器數 = 尖峰 ÷ 單台能處理量，再加 headroom
5. 儲存 = 每日筆數 × 大小 × 365 × 副本數
6. 流出頻寬 = 瀏覽數 × 大小，常常才是真正的瓶頸

**How a request travels**
- 路徑：DNS（依 TTL 快取）→ TCP handshake（1 RTT）→ TLS handshake（1 RTT）→ request（1 RTT + server 運算）→ 查 DB → 再抓約 40 個檔案。
- 155 ms 拆解：DNS 20、TCP+TLS 60、request + server 55、download 20；真正運算只有約 25 ms，其餘 130 ms 都在網路上。
- RTT 由距離與網路決定，不是伺服器快慢。
- 加速：重用連線（省兩次 handshake）、減少 round trip（TLS 1.3、HTTP/3；HTTP/2 在一條連線上多工）、檔案少而小（bundle、壓縮、新圖片格式、lazy-load）、把內容搬近使用者（附近 30 ms，Virginia→Sydney 約 200 ms）。
- 先量測再優化：一個 400 ms 的查詢比上面全部加起來還重要。

**Latency & Throughput**
- 名詞：Latency（單次來回多久）、Throughput（每秒完成數）、Utilization（忙碌時間比例）、p50（一半比它快）、p99（100 個只有 1 個比它慢）、Headroom（吸收突發流量的餘裕）。
- 伺服器還沒滿就會變慢：70% 偶爾排隊，96% latency 變 7 倍。流量不是均勻到達，餘裕越少 burst 越堆積。尖峰抓 60–70%；要降 latency 就降 utilization（加容量或減少每次的工作）。
- Tail 才是使用者感受：平均 180、p50 160、p99 600 ms。一頁 30 個 request，約 1/4 的載入會碰到 p99；fan-out 到 100 台等最慢的，63% 的頁面會碰到 p99。解法：hedged requests（過了 p95 還沒回就同時問 replica，取先回的）。
- Little's Law：in flight = throughput × latency（350 req/s × 0.12 s ≈ 42；latency 變 1 s 就是 350）。用來估 pool 大小，也說明一個慢的依賴會把 pool 耗光。
- Batching：每次 INSERT 1 筆 2,000 rows/s，100 筆一次 50,000 rows/s，代價是每筆最多多等 50 ms。適合 log、分析、匯入，不適合使用者在等的點擊。
- 距離：光纖約 200 km/ms；NY↔London 約 75 ms、Virginia↔Sydney 約 200 ms。升級伺服器贏不了物理，只能用 cache、CDN、多 region 把資料搬近。

**Napkin math 範例（PhotoShare）**
- 10M 使用者 × 20 次 = 每天 2 億 → ≈ 2,300/s → 晚間尖峰 ×3 ≈ 7,000/s → 每台 1,000/s 需 7 台 → 加約 30% headroom = 10 台。依尖峰估，單台能力用實測值。
- 1M 張照片 × 2 MB = 每天 2 TB → 一年約 730 TB → 3 副本約 2.2 PB。
- 10M × 100 次瀏覽 × 200 KB = 每天流出 200 TB ≈ 2 GB/s ≈ 16 Gbit/s。媒體類 app 通常頻寬比 CPU 先用完。
- 10M 份 profile × 2 KB = 20 GB 記憶體。
- 速算：1 天 ≈ 100,000 s；每天 1M 次 ≈ 12/s；1 KB × 1M = 1 GB；1 MB × 1M = 1 TB。napkin math 常告訴你「比你想的小」，這也很有用。

**要記的數字**：記憶體讀取 100 ns；SSD 100 µs；同一資料中心 RTT 0.5 ms；跨洋 RTT 75–150 ms；尖峰 60–70% 忙碌；尖峰為平均的 2–3 倍。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| 頁面慢但伺服器很閒 | 時間花在 round trip 或某個慢查詢 | 逐段量測，先修最大的 |
| 近的快、遠的慢 | 每次 round trip 都付距離成本 | 減少 round trip、內容搬近 |
| latency 暴增但 throughput 沒變 | utilization 接近 100% | 加容量或減少每次工作 |
| 平均看起來正常但使用者抱怨 | 慢的 tail 被平均掩蓋 | 看 p99 |
| thread / connection pool 用光 | latency 上升使 in-flight 變多 | 用 Little's Law 算 pool、修慢的依賴 |
| 每台都快但頁面慢 | 等多台中最慢的一台 | hedged requests |
| 單筆 insert 跟不上 | 成本大多在每個 statement | 批次寫入 |

### Module 02 Scaling
從一台伺服器到一群：怎麼加容量、分散流量，並讓資料庫與距離不再卡住。

**常見順序（每步都是改動最小、效益最大）**：1 Scale up（換大機器，不改 code）→ 2 Scale out（多台 + load balancer）→ 3 Stateless（session、檔案搬出伺服器）→ 4 Autoscale（隨需求增減）→ 5 Cache（熱資料放記憶體，減輕 DB）→ 6 CDN（檔案從靠近使用者的地方送出）。

**Scale up vs out**
| | Scale up | Scale out |
|---|---|---|
| 做法 | 更大的機器 | 更多機器 |
| 改 code | 不用 | 伺服器必須可互換 |
| 上限 | 最大的那台 | 幾乎沒有 |
| 一台壞掉 | 全掛 | 部分受影響，有 LB 則無感 |
| 擴充 | 遷移並重啟 | 加一台 |
| 成本 | 頂規很貴 | 線性 |
- 便宜簡單時先 scale up，之後再 scale out。
- 過載徵兆：CPU 近 100% → 排隊 → latency 上升 → timeout 與錯誤。容量 = CPU、記憶體、磁碟、網路其中一項用完前能服務的 req/s。
- Single point of failure：再大的單台伺服器都還是單點。
- Autoscaling：需要 stateless 伺服器 + LB；設目標（如平均 CPU 50%）；最少 2 台；它只能反應不能預測（開機暖機要幾分鐘）；已知尖峰（上線、特賣、直播）依排程提前擴，未知尖峰靠 headroom。每日流量尖離峰差 3–10 倍，沒有 autoscaling 等於整晚付尖峰的錢。

**Load balancing**
| 規則 | 送給 | 適用 |
|---|---|---|
| Round robin | 輪流 | 機器相同、request 相近 |
| Weighted round robin | 大機器多分 | 機器大小不一 |
| Least connections | in-flight 最少的 | request 成本差很多 |
| Least response time | 回應最快的 | 機器速度不同 |
| IP hash | 同一 client 固定同一台 | client 必須固定伺服器 |
| Power of two choices | 隨機挑兩台取較閒的 | 超大型 pool |
- 保持可用：health check（每幾秒打 /health，連續失敗移出、恢復再加回）；LB 本身也會壞，跑 active + standby 共用 virtual IP、互送 heartbeat，幾秒內接手；雲端 LB 已跨機器與 zone 冗餘。每個 request 都依賴的元件本身必須冗餘。
- L4 vs L7：L4 看 IP 與 port、以連線為單位轉送；L7 看 HTTP request，可依 path、host、header、cookie 路由，還能終結 TLS、快取、壓縮。
- 部署：Rolling（drain 一台讓 in-flight 跑完 → 更新 → 過 health check → 加回，逐台重複）；Blue-green（另起一整組，一次切換，有問題立刻切回）。

**Stateless services**
| 狀態 | 放哪 |
|---|---|
| 誰登入了 | 簽章 token（JWT）或共用 session store |
| 購物車等需即時變更的 | 共用 session store（常用 Redis） |
| 上傳與產生的檔案 | Object storage（S3 等） |
| 業務資料 | 資料庫 |
| 伺服器記憶體與磁碟 | 不放任何要活過這次 request 的東西 |
- 檢驗：現在隨便刪掉一台伺服器，使用者會發現嗎？
- Shared store vs signed token：store 每次多一跳約 1 ms、可立即撤銷登入、大小不限，適合購物車與需撤銷的登入；token 不用查詢只驗簽、到期前無法撤銷、要小（每次都帶著），適合身分。常見分工：token 管身分，store 管大的或需即時變動的。
- Sticky sessions：LB 把使用者綁在原伺服器，開了就能用、不改 code，但只是掩蓋問題：擠的伺服器無法分流、伺服器掛了 session 就沒了、不能自由移除伺服器所以無法 autoscale。

**Caching**
- Cache-aside：先查 cache → 命中回傳（約 1 ms）→ 沒中讀 DB（約 20 ms）→ 存一份到 cache 並設 TTL。寫入時先更新 DB 再刪除 cache（不要覆寫，兩個寫入競爭可能留下舊值）。
- Hit rate：平均讀取 = 命中率 × 1 ms + 未命中 × 20 ms；80% → 4.8 ms、95% → 2 ms、99% → 1.2 ms。80%→95% 也讓 DB 讀取降到 1/4。熱門 10% 資料可服務 90% 讀取。
- 保鮮與控制大小：寫入時 invalidate；TTL 是安全網（價格庫存設秒級、描述設小時級）；滿了用 LRU（通常選擇），若一次性大量讀取會擠掉熱門資料則用 LFU。
- 出錯情境：
  - Stampede：熱 key 過期，DB 收到一堆相同查詢 → 只讓一個 request 回填其他等待、過期前先刷新、TTL 加 jitter。
  - Penetration：查不存在的東西永遠打到 DB → 短暫快取「not found」、用 Bloom filter 擋掉不可能的 key。
  - Stale data：更新後仍看到舊值 → 寫入時 invalidate，TTL 當備援。
  - 看到別人的頁面：共用 cache 存了個人資料 → 個人內容加 Cache-Control: private 或 no-store。
- 讀取可停在：瀏覽器 cache（0 ms，每人）、CDN edge（約 10 ms，每城市）、process 內記憶體（約 0 ms，每台）、共用 cache（約 1 ms）、DB（約 20 ms）。越靠近使用者越快越便宜，但越難 invalidate。

**Content delivery（CDN）**
- 適合：圖片、script、CSS、影片（人人相同，常佔頁面 90% 以上）。不適合：依使用者而異的內容（標 private 或 no-store）。Edge 一開始是空的，第一次 miss 時回 origin 抓並保存。
- 更新檔案：Purge（通知 CDN 丟掉，碰不到瀏覽器裡的副本、每次都要記得做、只能短快取）vs 每版新檔名（檔名含內容 hash，如 logo.3f9a.png；新名字就是新檔案、build 工具自動處理、可快取一年）。HTML 本身短快取或不快取，指向最新檔名。
- 規模化：距離就是 latency（Virginia→London 75 ms、→Sydney 200 ms，近的 edge 約 10 ms）；流量尖峰與惡意流量大多由 edge 吸收；Origin shield：數百個 edge 各 miss 一次，在 origin 前加中層 cache 變成只抓一次。

**要記的數字**：cache 命中約 1 ms；DB 讀取約 20 ms；近 CDN edge 約 10 ms；新伺服器開機暖機約 3 分鐘；每日尖離峰 3–10 倍；頁面 90%+ bytes 人人相同；Bloom filter 每 key 10 bits 可達 1% 誤判。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| CPU 100%、排隊、latency 上升 | 容量不足 | 先 scale up 再 scale out |
| 一台爆滿其他閒置 | 沒分流，或 round robin 遇到不均 request | LB、least connections |
| 伺服器都健康但網站掛了 | LB 是單點 | standby 共用 virtual IP |
| 使用者隨機被登出 | session 存在單台記憶體 | 共用 session store 或 token |
| 部分載入圖片壞掉 | 檔案存在單台磁碟 | Object storage |
| 特賣前幾分鐘大量錯誤 | autoscaling 在尖峰後才反應 | 依排程提前擴、保留 headroom |
| DB 近 100% 且都是同樣的讀取 | 每次讀取都打到 DB | 前面加 cache |
| 近的快、遠的慢 | 所有 bytes 都來自遠方 origin | CDN |
| 新檔已上線但大家拿到舊的 | edge 與瀏覽器有長期副本 | 每版新檔名 |

### Module 03 Data & Storage
選資料庫、快速找到資料列、複製與切分資料，並在機器、網路、多人同時動作時保持正確。

**單一資料庫不夠時的順序**（越前面越便宜）：Index → Replicate（follower 分擔讀取、撐過 crash）→ 檔案搬到 object storage → 加專用系統（搜尋、分析，作為副本）→ Shard（切分資料與寫入）→ Consistent hashing ring（擴充只搬 1/N 的 key）。

**SQL vs NoSQL**
| | SQL | NoSQL |
|---|---|---|
| 資料形狀 | 固定 table | 彈性 |
| Join | 有 | 寫在你的 code |
| Transaction | 跨多列 | 通常限單筆 |
| 擴充寫入 | 難 | 內建 |
- 只是預設值：PostgreSQL 能存 JSON，MongoDB、DynamoDB 有多筆 transaction，Spanner、CockroachDB 讓 SQL 能水平擴充。為了還沒有的規模選 NoSQL，常變成自己手刻 join 與 transaction。
- 三種形狀：Relational（PostgreSQL、MySQL；join 與 transaction，安全預設；金流、訂單、庫存）、Document（MongoDB；每筆自有形狀、整筆讀取；商品目錄、個人檔案、內容）、Key-value（Redis、DynamoDB；約 1 ms get/set；session、購物車、flag、計數器）。先問資料需要什麼：關聯、彈性還是純查詢速度，很多系統同時用好幾種。
- 專用系統：Search（全文、排序、錯字）、Time-series（metrics、感測資料）、Graph（朋友的朋友）、Wide-column（巨量寫入）、Object store（檔案、圖、備份）。搜尋 index 是由主 DB 的變更串流餵出的副本，隨時可重建。
- ACID：atomic（全有或全無）、consistent（規則成立）、isolated（看不到做一半的狀態）、durable（commit 了就存住）。

**Indexes**
- 沒 index 就是 full table scan：5,000 萬列要 2 秒，且每天變慢。Index 是某欄位排序後的副本加指向每列的指標，用 B-tree 存；一個節點約 500 個 key，3–4 次 page 讀取就找到任何一列（百萬或十億列都約 2 ms）。
- Primary key 自動有；常拿來搜尋、join、排序的欄位通常需要。代價：每次 insert 每個 index 都要寫（6 個 index = 7 次寫入），沒用到的 index 純成本。
- 能不能用 index：`=` 可以 seek；前綴 LIKE 可用 range；開頭是萬用字元的 LIKE、對欄位套函式（如 LOWER）會 scan；composite index 只能從最左欄位開始用；符合的列太多（如 40%）時 scan 反而便宜。Index 要能排除大部分資料才有幫助。
- 進階：Composite（最常過濾的欄位放前面）、Expression index（查詢對欄位套函式時）、Partial index（只索引會查的那一片，小又便宜）、Covering index（只靠 index 就能回答，不回表）。
- 用 EXPLAIN 看執行計畫：少量列的 Index Scan 是好消息，大表的 Seq Scan 是警訊。從 slow-query log 開始找。

**Storage engines**
- Write-ahead log（WAL）：把變更寫成幾 bytes 附加到 log → fsync（此時能撐過 crash）→ 回覆已存 → 改記憶體中的 page（之後才寫回磁碟）→ 每幾分鐘 checkpoint 寫出變更的 page 並截短 log。Crash 後重播上次 checkpoint 之後的 log。Log 才是真相，page 只是摘要。
- 「已存」有多可靠：每次 commit fsync（最安全最慢）、group commit（一樣安全，共用 fsync）、每 100 ms fsync（快，可能掉 100 ms）、從不 fsync（最快，可能掉幾分鐘）。要知道自己設在哪；Redis append-only 模式預設每秒同步一次。
- B-tree vs LSM-tree：
| | B-tree | LSM-tree |
|---|---|---|
| 寫入 | 分散更新 page | 循序附加 |
| 讀取 | 幾個 page，可預期 | 多個檔案，靠 filter |
| 空間 | page 留空 | 緊湊、壓縮好 |
| 背景工作 | Checkpoint | Compaction |
| 例子 | PostgreSQL、MySQL | Cassandra、RocksDB |
  讀多、要 range query 與 transaction 選 B-tree；寫多、量巨大、多為附加選 LSM-tree。
- LSM-tree 內部：寫入進 log 與記憶體中排序好的 memtable；滿了一次寫出成不可變的 SSTable；更新是同 key 的新條目，刪除是 tombstone 標記；讀取由新到舊查，每個檔案的 Bloom filter 能說「一定不在這」免讀磁碟；背景 compaction 合併檔案只留最新值。寫入快過 compaction 時檔案堆積、讀取變慢、磁碟塞滿，要監控 compaction backlog。
- Row store（PostgreSQL、MySQL；大量小讀寫；服務 app）vs Column store（BigQuery、Snowflake、ClickHouse；少量巨大掃描；服務分析）。40 欄中只加總一欄只讀 1/40 資料，相似值也壓縮好幾倍。

**Replication**
- Leader 接所有寫入，用 replication log 串流給 followers；讀取交給 followers，要更多讀取就加 follower。對寫入沒幫助。重型報表給專用的分析 replica。多數 app 讀是寫的 10–100 倍。
- 非同步 vs 同步：非同步「已存」代表 leader 有、寫入快、crash 可能掉最後片刻、follower 可能過期；同步代表 follower 也有、寫入較慢且該 follower 掛了會卡住、已確認的不會掉、一定有一個 follower 是最新。常見做法：一個同步 follower 求安全，其餘非同步求速度。Read your own writes：使用者寫入後幾秒內，他的讀取送到 leader。
- Leader 掛了：讀取照常、所有寫入失敗 → 升級最新的 follower → 寫入指向它，其他 follower 改跟它 → 補一個新 follower。要確定舊 leader 真的掛了，否則兩個 leader 都接寫入（split brain）；安全做法需要多數決。
- Replica 不是 backup：錯誤寫入（如把整欄清成 NULL）一秒內就複製到所有 follower。保留每晚 snapshot 加歸檔的寫入 log，可還原到任一時間點（point-in-time recovery）。沒還原過的備份只是希望，要演練並知道要多久。
- 三種方式：Single-leader（一個節點寫；follower 落後、要 failover；多數 SQL DB）、Multi-leader（每區一個；兩區改同一列會衝突；多區部署）、Leaderless（同時寫多份；quorum 讀寫；Cassandra、Riak、ScyllaDB）。沒有明確理由（全球寫入、極高可用）前優先 single-leader。

**Sharding**
- 依 range（如 id 1–1M 在 A）：新資料堆在最後一個 shard、range query 只打一個 shard、擴充時切開忙的 range。依 hash（hash(id) % N）：新資料平均分散、range query 要打所有 shard、% 4 改 % 5 約 80% key 要搬。Shard key 要同時分散資料與流量，並符合最重要的查詢。
- Hot key：hash 分散的是 key 不是流量，名人那列也只在一個 shard。讀熱點在前面加 cache；寫熱點把 key 拆成多個子 key 隨機寫，讀時加總。單一 key 熱到超過一台機器的能力，任何 shard key 都救不了。
- 代價：不含 shard key 的查詢要 scatter-gather 問所有 shard 再合併，慢如最慢的 shard；跨 shard join 很難；每個 shard 各自計數會發出重複 id；每個 shard 仍需自己的 follower（shard 擴寫入，follower 擴讀取）。Replication 是全部複製，只有切分才能擴充寫入與儲存。

**Consistent hashing**
- 把 hash 空間（0 到 2³²）彎成環，伺服器名稱與 key 都 hash 上去，key 屬於順時針第一台伺服器。跟伺服器數量無關，client 用排序清單加二分搜尋找擁有者。
- 加第 5 台：hash % N 約 80% key 搬動，ring 約 20%（一段弧）；少一台：前者幾乎全部重排，後者只把它的 key 交給下一台；cache 叢集：前者同時大量 miss 造成 stampede，後者大致保持溫熱。Dynamo、Cassandra 與許多 cache、CDN 都這樣放資料。
- 隨機位置讓弧長不均（台數少時一台可能做兩倍工作）。Virtual nodes：每台 hash 成很多點（16 到數百個），強的機器分更多；一台離開時 key 分散到所有其他台而非單一鄰居。副本：每個 key 存在順時針前三台不同的伺服器。

**Unique IDs at scale**
| Id | 大小 | 依時間排序 | 需要 | 注意 |
|---|---|---|---|---|
| DB counter | 64 bits | 是 | 一個 DB | shard 後不再唯一 |
| Ticket blocks | 64 bits | 大致 | ticket service | 有空號，多一個會掛的元件 |
| UUID v4 | 128 bits | 否 | 無 | 隨機插入散落在 index 各處 |
| UUID v7 | 128 bits | 是 | 時鐘 | 洩漏建立時間 |
| Snowflake | 64 bits | 是 | 機器 id + 時鐘 | 時鐘倒退 |
- 選法：一個 DB 用它的 counter；多個寫入者且沒有共用元件用 UUID v7；超高量且要精簡數字 id 用 Snowflake。
- Snowflake 64 bits：41 bits 毫秒（約 69 年）+ 10 bits 機器 id（1,024 台）+ 12 bits 序號（每毫秒 4,096 個）。時鐘倒退時等它追上，絕不重用 timestamp；機器 id 由單一來源分配，不要手動。
- Ticket server：一個小服務發下一個號碼，唯一且有序，但每次 insert 多一次往返、是單點。改發 1,000 個一組：每千次 insert 才一次往返，短暫中斷也撐得住；但會有空號、順序變鬆，不要承諾無空號。
- 隨機 id 與 index：counter id 總是落在最後一個 index page（常駐記憶體）；UUID v4 每次落在隨機 page，造成冷 page、page split、膨脹；UUID v7 前 48 bits 是毫秒，插入回到右側邊緣。UUID v4 留給必須無法猜測的 token。
- Id 洩漏的資訊：循序 id 洩漏量（週一 #1004、週二 #1250 約一天 246 筆）、容易逐一猜下一個；時間型 id 洩漏建立時間。對外顯示另一個隨機公開 id，且每個 request 都檢查授權；無法猜測的 id 不等於存取控制。

**CAP & consistency**
- 網路分裂時：選一致性，被切開的一側拒絕無法確認的操作，使用者看到錯誤直到恢復，事後無需修復，適合付款、餘額、庫存、訂位；選可用性，被切開的一側用手上資料回答，可能過期，事後要解衝突，適合按讚、瀏覽數、購物車、feed。
- 不是「三選二」：partition 一定會發生，選的是發生時怎麼做。即使沒有 partition，同步副本也要付 latency（PACELC）。CAP 的 C 是 linearizability（每次讀都看到最新寫入，像只有一份），不是 ACID 的 C。
- Quorum：N 份副本、W 份確認寫入、R 份回應讀取；W + R > N 時每次讀都會重疊到看過最新寫入的副本。N = 3 時：W1 R1 快且可用但可能過期；W2 R2 一定重疊；W3 一致但脆弱。
- 修復與時鐘：連線恢復後副本交換缺漏並收斂（eventual consistency）。Last write wins 簡單但默默丟掉一邊；或讓 app 合併（兩筆都賣出就退一筆並道歉）。「最後」以誰的時鐘為準？時鐘會漂移，用版本號或 logical clock 排序，不要用牆上時間。
- 一致性是光譜（強到弱）：Linearizable（大家都看到最新寫入）→ Causal（回覆不會比被回覆的訊息先出現）→ Read-your-writes（一定看得到自己的修改）→ Monotonic reads（時間不會倒退）→ Eventual（之後會收斂）。依每個操作出錯的代價選擇：按讚 W1、付款用多數決；選使用者察覺不到的最弱保證。

**Consensus & leaders**
- 多數決：timeout 只能說連不到，不能說掛了；所以沒有多數就不算數，選 leader 與確認寫入都一樣。任兩個多數必有交集，只有一側能做決定；被切開的少數側刻意停止接受寫入。
- Raft 五句話：leader 送 heartbeat，每個 follower 有隨機長度的計時器；計時器到期就開新 term 並拉票；每個節點每個 term 只投一票，且只投給 log 至少跟自己一樣完整的；寫入被多數儲存才算 commit；term 較高者永遠勝出，過期 leader 下台並複製新 log。
- 節點數：3 台多數 2 可失去 1；4 台多數 3 仍只能失去 1（沒好處）；5 台可失去 2；7 台可失去 3。用奇數、每個 zone 一台。叢集越大越慢而不是越安全，常見 3 或 5 台。
- Fencing token：被長時間暫停凍住的 leader 不知道自己被暫停，醒來繼續寫。所以每個 request 帶上 leader 的 term 作為 fencing token，儲存端記住看過的最大值並拒絕更舊的。Lock 也一樣：每次給遞增號碼，由資源端檢查。
- 代價：每次寫入要等到多數的往返（同機房 1–2 ms，跨區 50–150 ms）；所有寫入經過一個 leader，吞吐量就是一台機器；沒有多數就無法寫入，選舉約暫停一秒。通常是用它而不是自己寫：只把關鍵事實（誰是 leader、設定、誰持有哪個 lock）放在 etcd、ZooKeeper 或 Consul，其他東西倚靠它。

**Transactions & isolation**
- Race：讀到「剩 1 個座位」→ 決定 → 寫入。兩個 request 同時做，兩個都拿到座位（lost update）。光有 transaction 擋不住：在常見預設 read committed 下兩邊都讀到 1。全有或全無不等於一次一個。Race 在測試中罕見、在正式環境最忙時常見。
- 三種解法：鎖住該列（SELECT … FOR UPDATE，第二個讀者等 commit；適合短的讀-決定-寫）、單一原子語句（UPDATE … SET left = left − 1 WHERE left > 0，再看改了幾列；適合計數器、庫存、餘額）、版本檢查（WHERE version = 8，沒改到就重讀重試；適合長時間編輯如文件、個人檔案、購物車）。Lock 是悲觀（假設會衝突，讓別人等），版本檢查是樂觀（沒人等，輸的重試）。
- Isolation levels：Read committed（防 dirty read，成本最低）、Snapshot / repeatable read（再防讀取變動，部分 DB 也防 lost update；會有一些 abort）、Serializable（全部，如同一次一個；abort 最多，要重試）。預設：PostgreSQL 與 SQL Server 是 read committed，MySQL 是 repeatable read；名稱相同保證不同。
- 陷阱：Phantom（無法鎖還不存在的列，兩邊都檢查「沒有預約」後都插入；鎖住父列或用 serializable）；Deadlock（互相持有對方要的鎖，DB 會 abort 一個；永遠用相同順序取鎖，id 小的先）；Constraint 是最後防線（在（場次, 座位）上加 unique key，無論 code 怎麼寫都擋得住）。
- 先保留、再付款、再確認：Transaction 1 標記座位保留到某時刻並立刻 commit → 在沒有 transaction 的狀態下刷卡 → Transaction 2 標記已售出 → 清理 job 釋放過期保留。持有 lock 時絕不等任何慢的東西（使用者、付款 API、email），否則 connection pool 用完、網站卡住。

**Files & media**
- 放哪：bytes（照片、影片）放 object storage（無大小限制、跨機房複製、每 TB 便宜）；事實（key、擁有者、大小、狀態）放 DB（可搜尋更新的小列）；下載用 CDN 擋在 storage 前（下載量遠多於上傳）。每天百萬張 2 MB 照片就是每天 2 TB，一年 730 TB 會進 DB、每個 replica、每份備份。
- 上傳流程：手機問 app 能否上傳 → app 檢查使用者、寫一筆 pending 列、回傳 presigned URL（一個 key、一次上傳、15 分鐘有效）→ bytes 直接傳到 storage，大檔用 multipart（10 MB 分片平行上傳、各自重試）→ storage 發事件，app 把該列標為已上傳 → worker 產生縮圖與各尺寸、掃毒、移除 GPS 位置、轉檔影片。
- 提供檔案：把版本放進 key 並快取一年；私人檔案用 app 發的短效簽章 URL；影片切成幾秒的片段、多種畫質加播放清單，播放器依上一段下載速度決定下一段畫質（HLS、DASH）。
- 保持列與檔案一致：兩個儲存可能不一致（永遠 pending 的列、沒有列指向的檔案）；每列有狀態，由 storage 事件推進，每晚清理。刪除先刪列再把檔案刪除排入佇列，要觸及所有副本（各尺寸、轉檔、備份、CDN）。Lifecycle rule 把舊原檔移到便宜層級：每 TB-月約 $23 標準、$12.50 低頻、$1–4 封存。便宜儲存但讀取貴的層級對仍常讀的檔案是陷阱，封存前先看實際存取模式。
- Bucket 保持私有：帳號層級封鎖公開存取；透過 CDN 加簽章 URL 提供；每個服務的金鑰只能碰自己的路徑；永遠不信任上傳內容，在 worker 檢查真實類型、大小與內容。隨機 key 不是存取控制；只要 URL 就能讀私人檔案，那 URL 必須會過期。

**要記的數字**：二分搜尋 5,000 萬列約 26 步；B-tree 3–4 次 page 讀取找到任何一列；多數 app 讀是寫的 10–100 倍；hash % 4 改 % 5 約 80% key 搬動；ring 加一台約搬 1/N；多數決 2/3 可掛 1 台、3/5 可掛 2 台；W + R > N 讀取一定看到最新寫入；一台 Snowflake 機器每毫秒 4,096 個 id。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| 查詢要好幾秒且隨表變大而變慢 | full table scan | 在過濾欄位加 index |
| 有 index 但仍 scan | 開頭萬用字元、欄位套函式、欄位順序錯、符合列太多 | EXPLAIN；expression、composite 或 partial index |
| 「存了但還是顯示舊值」 | 讀到還沒追上的 follower | 自己的寫入從 leader 讀 |
| 讀正常但寫全失敗 | leader 掛了 | failover 到最新的 follower |
| 錯誤 migration 把所有 replica 的欄位清空 | replication 也會複製錯誤 | 用備份做 point-in-time recovery |
| 寫入吞吐量卡住、checkpoint 落後 | 寫多負載下分散的 page 寫入 | 改用 LSM-tree 引擎 |
| 一個 shard 爆滿其他閒置 | range key 把新資料堆到最後，或單一 hot key | hash key；cache 或拆分 hot key |
| 加一台 cache 把 DB 打垮 | hash % N 一次重新對應大部分 key | Consistent hashing |
| 兩筆訂單同一個 id | 每個 shard 各自計數 | UUID v7、Snowflake 或 ticket server |
| 兩個 leader 都接寫入 | 只靠 timeout 決定 failover | 多數決加 fencing token |
| 一個座位賣出兩張票 | 並行下的讀-決定-寫 | row lock、原子 UPDATE 或版本檢查，加 unique constraint |
| 特賣日 connection pool 用完 | 持有 lock 時呼叫慢的付款 API | 先保留、再付款、再確認 |
| DB 膨脹、還原要好幾天 | 檔案以 BLOB 存在列裡 | object storage，每個檔案一筆小列 |

### Module 04 Communication
程式之間怎麼要東西、交辦工作、宣告發生了什麼，並把消息一路送到畫面上。

**選哪種溝通方式**（由輕到重，用第一個夠用的）：Call（要立刻有答案，呼叫 API 等回覆）→ Enqueue（工作慢，丟 job 後立刻回覆）→ Publish（很多方要反應，發布成事件）→ Poll（變化慢，晚點再問）→ Stream（伺服器推到畫面，SSE）→ Socket（雙方都常說話，WebSocket）。

**REST, RPC & GraphQL**
| 風格 | 運作 | 適合 | 注意 |
|---|---|---|---|
| REST | 有位址的資源 + HTTP 動詞 | 公開 API、簡單 CRUD、可被 CDN 快取的 | 一個畫面要多次呼叫、為三個欄位拿整個物件 |
| GraphQL | 一個查詢描述正好要的形狀 | 很多不同畫面的 client | 昂貴的查詢；HTTP 快取要額外處理 |
| gRPC | 型別化 schema、產生 code、HTTP/2 上的精簡二進位 | 服務對服務 | 瀏覽器要透過 proxy 才能用 |
- 可以混用：邊緣用 REST 或 GraphQL 給 client，內部服務之間用 gRPC。
- REST 動詞：GET 讀、POST 建立、PUT/PATCH 更新、DELETE 刪除。Idempotent（重複做不會多改變）：GET、PUT、DELETE；POST 不是，client 一重試就有差。常見狀態碼：200 OK、201 Created、404 Not Found、429 Too Many Requests、500 伺服器錯誤。
- 在手機上：行動網路每次往返約 100 ms。Under-fetching：一個畫面要好幾次呼叫，且常因需要上一次的 id 而只能依序呼叫。Over-fetching：每個 endpoint 回整個物件，為顯示 3 KB 下載 48 KB。一個 GraphQL 查詢：1 次往返、3 KB。但一個看似無害的巢狀查詢（追蹤者的追蹤者的追蹤者）可能是 41,000 次 DB 查詢：要限制深度與成本，並用 allow-list 限定 persisted queries。
- 分頁：Offset（DB 要走過前面所有跳過的列；有新資料時會跳過或重複）vs Cursor（用 index 直接定位只讀需要的筆數；不會位移）。每個回應都附下一頁的 cursor，client 只要傳回來。
- 修改 API：公開後每個欄位都是承諾，手機無法強制更新。新增欄位不會壞；改名或移除會讓舊 app 當掉。先標 deprecated、量測誰還在呼叫、之後再移除；真正破壞性的變更開新版本（/v2 與 /v1 並存）。

**Message queues**
- 慢、重或不可靠的工作（影片、email、報表、第三方呼叫）不該放在 request 裡。Web server 存好上傳、丟一個小 job 就立刻回覆，worker 依自己的步調拉 job。
- Load levelling：尖峰變成 backlog 而不是當機。Competing consumers：每個 job 只給一個 worker；加 worker 消化更快，依 queue 長度擴充。
- 不弄丟 job：worker 拿走 job 時只是隱藏不是刪除；完成後 ack 才刪除；timeout 內沒 ack 就重新出現給別的 worker。所以 job 可能跑兩次（at-least-once delivery），每個 job 都要 idempotent。Poison message 每次都失敗：計算嘗試次數，約三次後移到 dead-letter queue，並對它的大小設警報。
- 順序與 backlog：平行 worker 完成順序不定（「已刪除」可能比「email 已變更」先處理）。Partition：同 key 的訊息進同一個 partition，由一個 worker 依序讀。順序是每個 key 而非全域，全域順序代表只能一個 consumer、沒有平行。Queue 買的是時間不是容量：監控最舊 job 的年齡而不只是長度；加 worker、限制 queue 上限、要求 producer 放慢（backpressure）。

**Pub/Sub & events**
- Queue vs Topic：queue 每則訊息給一個 consumer，意思是「誰來做這件事」，用來分工；topic 給每個 subscriber，意思是「這件事發生了」，用來散播消息。實務上合併使用：每個訂閱的服務有自己的事件 queue，由該服務的多個 instance 共用。
- 為什麼用發布取代呼叫：呼叫會累加（存訂單 120 ms + 四個 200 ms 呼叫，約 920 ms 才能說謝謝）；失敗會相乘（四個 99.9% 的服務讓結帳只剩約 99.6%，email 掛了就沒人能買）。發布 OrderPlaced 後立刻回覆，每個 subscriber 拿到自己的副本；新功能只要訂閱，publisher 不用改也不知道；掛掉的 subscriber 之後從 backlog 追上。
- 事件的代價：「下訂單後會發生什麼」散在五個 codebase，需要 tracing；subscriber 稍晚才動作（eventual consistency）；事件可能重複或亂序，每個 subscriber 都要 idempotent。事件用過去式命名事實：OrderPlaced、PaymentFailed。
- Transactional outbox：先存訂單再發布事件，中間 crash 就會有一筆沒人知道的訂單（沒 email、沒保留庫存）。解法：在同一個 DB transaction 裡把事件寫進 outbox table（兩者都存或都不存）；relay 把 outbox 的內容發布到 bus 並重試到成功；重試代表事件可能發兩次，subscriber 要處理重複。
- 重播歷史：傳統 queue 消費後就忘記；log-based bus（如 Kafka）保留事件數天到數週。修好 bug 後把自己的位置倒回去重新處理，不影響其他 subscriber；全新的 subscriber 也能從歷史建立資料。

**Real-time updates**
| 方式 | 做法 | 延遲 | 方向 | 用途 |
|---|---|---|---|---|
| Polling | app 每幾秒問「有新的嗎」 | 最多一個間隔 | client 問 | 變化慢的：build 狀態、訂單追蹤 |
| Long polling | 伺服器把 request 掛著直到有消息或約 30 秒 | 低 | client 問、server 等 | 備援：純 HTTP 能通就能用 |
| Server-Sent Events | 一個永不結束的回應，瀏覽器自動重連 | 低 | server → client | feed、通知、即時比分、串流 AI 回答 |
| WebSocket | HTTP request 升級成永久連線 | 最低 | 雙向 | 聊天、多人遊戲、協作編輯 |
- 純 HTTP 是 request 後 response，只有 client 能開啟對話，所以這些方式都由 client 先連出。
- Polling 的帳單：100 萬使用者每 2 秒一次 = 每秒 50 萬 request，約 47.5 萬回答「沒有新的」。Polling 是新鮮度與負載的取捨：延遲減半、request 加倍。
- Presence：每 30 秒 heartbeat，沉默一分鐘算離線；100 萬使用者約每秒 33,000 次 heartbeat，放在有過期 key 的快速 store。
- 多台伺服器：每條開著的連線都吃記憶體，百萬使用者需要很多台。Bob 的 socket 在 server 2、Alice 在 server 1，server 2 無法直接找到她；伺服器之間透過 pub/sub 轉送：發布到 Alice 的 channel，持有她 socket 的那台有訂閱就轉給她。
- 手機離線時：每則訊息先存進 store → 收件者在線就推送 → 重連時 app 說「我最後看到 1041」並抓之後的所有訊息 → 仍離線就用行動推播喚醒手機。即時送達只是優化，存起來的訊息才是真相。

**要記的數字**：行動網路往返約 100 ms；三次 REST 呼叫 48 KB 對一次 GraphQL 3 KB；四個 99.9% 服務串連約 99.6%；60 秒沒 ack 就重新派發 job；3 次失敗後進 dead-letter queue；百萬支手機每 2 秒 poll 一次 = 每秒 50 萬；long poll 掛約 30 秒、presence heartbeat 約 30 秒；百萬使用者每秒 33,000 次 heartbeat。

**症狀對照**
| 看到 | 可能原因 | 解法 |
|---|---|---|
| 一個畫面要三次呼叫、下載比顯示多很多 | under- 與 over-fetching | 一個 GraphQL 查詢只拿那些欄位 |
| 一個查詢把服務打垮 | 深度巢狀的 GraphQL 查詢 | 深度與成本限制；persisted queries |
| 清單後面的頁很慢且有重複 | offset 分頁走過所有跳過的列 | Cursor 分頁 |
| 發版後舊 app 當掉 | 欄位被改名或移除 | 只做新增；破壞性變更用 /v2 |
| 轉圈 30 秒、timeout、整站變慢 | 在 request 裡做重工作 | queue 與 worker |
| worker crash 時 job 不見了 | job 一派發就刪除 | 完成後才 ack |
| 同一封 email 寄了兩次 | at-least-once delivery | idempotent consumer |
| worker 在同一個 job 上不斷 crash | poison message 無限重送 | 幾次後進 dead-letter queue |
| 「已刪除」比「email 已變更」先處理 | 平行 consumer | 依 key 分 partition |
| backlog 好幾小時一直長 | job 進來比 worker 做完快 | 加 worker；限制 queue 並 backpressure |
| email 掛了所以沒人能買 | 結帳等待每個下游呼叫 | 發布事件讓 email 訂閱 |
| 訂單存在但沒 email 也沒保留庫存 | 存檔與發布之間 crash | Transactional outbox |
| 伺服器整天在回答「沒有新的」 | 大規模 polling | Long polling、SSE 或 WebSocket |
| 連在另一台伺服器的使用者收不到訊息 | 每台只知道自己的 socket | 透過 pub/sub 轉送 |
| 手機在隧道裡時送的訊息不見了 | 推送但沒先存 | 先存；重連時抓最後看到的 id 之後的 |

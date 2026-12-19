---
source_project: system design & code style
source_file: designed-to-scale-outline.md
title: Designed to Scale：System Design 課程目錄
first_exported: 2026-12-20
updated: 2026-12-20
---
# Designed to Scale：System Design 課程目錄

- 來源：https://designed-to-scale.vercel.app（作者 Dilum Sanjaya，互動動畫教學）
- 整理日期：2026-12-17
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

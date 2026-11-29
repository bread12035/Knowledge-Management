---
raw: raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md
raw_sha256: 906c5098b96ad51683d2c945321cef8ebb6c4c9c3defe6ffb6ef1ba00391e07b
source: system-design
title: Cache 一致性、請求合併、穿透防護與分層
generated: 2026-11-29
---
# Cache 一致性、請求合併、穿透防護與分層（note）

## 一句話
DB 更新後先寫 DB 再刪 cache、TTL 當安全網；熱門 key 過期用請求合併、查不到的資料用 `NOT_FOUND` 加 Bloom filter；cache 分層，越靠近使用者越快但越難刪。

## 主張
證據標記對照：原文沒有標記，來源為一次學習討論（2026-11-25），全部標 {討論結論}；程式碼與數字（價格 120、TTL 60 秒等）為教學例子，涉及時標 {示意}。原文未討論的項目另列。

### §1 一句話結論
- DB 更新後應刪除 cache，而不是更新 cache {討論結論} (§1、§3.1)
- 順序固定為先寫 DB、再刪 cache {討論結論} (§1、§3.3)
- TTL 是安全網：刪除失敗時舊值最久停留一個 TTL {討論結論} (§1、§3.4)
- 空窗期一定存在，長度由 TTL 決定 {討論結論} (§1)

### §3 DB 更新後，cache 怎麼跟上
- 兩個並行寫入各自更新 cache 時，到達 cache 的順序可能顛倒，使 DB 為 130 而 cache 停在 120，舊值一直留著 {示意} (§3.1)
- 改用刪除則下一次讀取 miss 後直接從 DB 取最新值，沒有更新順序錯亂的問題 {討論結論} (§3.1)
- 正常流程：寫 DB → `DEL` key → 下次讀 miss 讀 DB → 以 TTL（例 60 秒）回填 cache {示意} (§3.2)
- DB 寫入失敗時兩邊仍一致；只有「DB 成功、刪 cache 失敗」會留下舊值，這是先寫 DB 的理由 {討論結論} (§3.3)
- TTL 不能讓資料立刻正確，只限制舊值的最長存活時間 {討論結論} (§3.4)
- 空窗期分兩種：短空窗是寫 DB 與刪 cache 之間的幾毫秒；長空窗是刪 cache 失敗，最久一個 TTL {討論結論} (§3.4)
- TTL 短則空窗短但 DB 讀取多，TTL 長則 DB 負擔小但舊值留更久；依資料可容忍的舊度決定，例如價格 5 秒、商品說明 1 小時 {討論結論} (§3.4)

### §4 怎麼刪：Redis 與 Service memory
- cache 放在哪裡決定要刪幾份：Redis 共用只有一份，Service memory 每個 pod 一份 {討論結論} (§4)
- Redis 一次 `DEL` 影響全部 pod；Service memory 的 `cache.pop` 只刪自己這個 pod，其他 pod 的舊值最久留一個 TTL {討論結論} (§4.1)
- 多 pod 的 Service memory 用 Redis Pub/Sub 頻道（例 `cache-invalidate`）廣播 key，每個 pod 啟動時訂閱並刪除自己的那份 {討論結論} (§4.2)
- Pub/Sub 不保存訊息，pod 斷線或重啟期間會漏掉失效通知，只能靠 TTL 補 {討論結論} (§4.2、§9)
- 原則是有幾份 cache 就要刪幾份 {討論結論} (§4.3)
- Primary-replica 只刪主節點，Redis 自動複製到副本但有短暫延遲 {討論結論} (§4.3)
- Redis Cluster 中一個 key 只在一個節點，client 自動路由，一次 `DEL` 就夠 {討論結論} (§4.3)
- 完全獨立的多個 Redis（例如不同機房）每個都要刪或用廣播，問題與多 pod 相同 {討論結論} (§4.3)

### §5 熱門 key 過期：請求合併
- Cache stampede：熱門 key（例每秒 1000 請求）過期瞬間全部 miss 衝向 DB；請求合併讓 1000 個 DB 查詢降為 1 個 {示意} (§5)
- 請求合併做法：miss 後以 `SET lock:<key> NX PX 5000` 搶鎖，只有一個成功去查 DB 回填；其他請求每 50 毫秒重看 cache {討論結論} (§5)
- 鎖必須有過期時間（`px=5000`），持鎖請求當機時鎖才會自動解開 {討論結論} (§5)
- 等待必須有上限（例 20 次 × 50 毫秒 = 1 秒），等不到就自己查 DB {討論結論} (§5)
- 拿到鎖後要再看一次 cache，避免別人剛補好時重複查 DB {討論結論} (§5)
- 程式內的鎖每個 pod 各查一次（共 N 次 DB 查詢）、不需 Redis，適合 Service memory cache；Redis 鎖全部只查 1 次，適合 Redis cache {討論結論} (§5)

### §6.1 Negative caching
- Cache penetration：查 DB 本來就沒有的資料（例 `item:999999`）時 cache 永遠 miss、每次都打到 DB {討論結論} (§6)
- Negative caching 把「查不到」以特殊標記 `NOT_FOUND`（例 `"__NOT_FOUND__"`）存進 cache，TTL 設短（例 30 秒） {討論結論} (§6.1)
- 要用特殊標記而非 `None`，因為「cache 沒有這個 key」和「cache 記著查不到」是兩件事 {討論結論} (§6.1)
- `NOT_FOUND` 的 TTL 要短，因為資料之後可能被建立 {討論結論} (§6.1)
- 建立資料時要刪掉對應的 `NOT_FOUND`，規則同樣是先寫 DB 再刪 cache {討論結論} (§6.1、§9)

### §6.2 Bloom filter
- 攻擊者用大量不同假 ID 時，`NOT_FOUND` 會把 cache 塞滿 {討論結論} (§6.2)
- 最簡單的第一道防線是檢查 ID 格式（正整數、不超過最大值），不合格連 cache 都不查 {討論結論} (§6.2)
- Bloom filter 由一排 bit 加 2 個以上 hash 函數組成；任一 bit 為 0 就一定不存在，全為 1 只能說可能存在 {討論結論} (§6.2)
- False positive：位元可能被其他資料設成 1，造成「可能存在」的誤判；誤判的請求照原流程查 cache/DB，再被 `NOT_FOUND` 擋住 {討論結論} (§6.2)
- 系統流程：先問 Bloom filter（Redis `BF.EXISTS`），「一定不存在」直接回傳不查 cache 與 DB，「可能存在」才走原流程 {討論結論} (§6.2)
- Bloom filter 不用為每個假 ID 存一筆，每筆真實資料約只佔 10 bit {討論結論} (§6.2)
- 新增資料時一定要加進 filter（`BF.ADD`）；漏加會把真實資料誤判為一定不存在，這是最嚴重的錯誤 {討論結論} (§6.2、§9)
- Bloom filter 不能刪除資料；DB 刪掉的資料仍回答可能存在，只多一次 DB 查詢，沒有危害 {討論結論} (§6.2)

### §7 Cache 分層
- 請求由使用者往後逐層經過 Browser → CDN → Gateway/Reverse proxy → Service memory → Redis → DB buffer pool，哪層 hit 就在哪層回傳 {討論結論} (§7)
- Redis 不是 DB，而是 service 與 DB 之間的 cache 服務；DB 內部的 buffer pool 也是 cache，且自動管理 {討論結論} (§7)
- Browser cache 你刪不到，只能靠 TTL 或改網址（版本化網址，例 `app.v2.js`） {討論結論} (§7)
- CDN 用 purge API 或 TTL 失效；Gateway（例 Nginx）用 purge 規則或 TTL；Service memory 用 Pub/Sub 廣播；Redis 一次 `DEL` {討論結論} (§7)
- 規律：越靠近使用者越快但越難刪，所以靠近使用者的層 TTL 要短或用版本化網址 {討論結論} (§7、§8)

### §9 設計提醒（尚未討論）
- 尚未討論：讀請求在刪除之後把剛讀到的舊值寫回 cache 的競態（race condition） {討論結論} (§9)
- 尚未討論：解鎖時要確認鎖是自己的，避免解到別人的鎖 {討論結論} (§9)
- 刪除失敗或訊息丟失時保證再刪一次（retry 與 Transactional Outbox）是下一步；Bloom filter 與 DB 同步、cache avalanche 與 TTL 加隨機值、`Cache-Control` 標頭列為之後再學 {討論結論} (§10)

## 變更
- （首次產生）

## 候選連結
- wiki（system-design）：transactional-outbox（刪 cache 失敗的重試，原文 §10 的下一步）、reliable-event-processing、idempotent-consumer、pessimistic-lock（請求合併用鎖，原文引用 pessimistic-lock-vs-occ-cas-comparison）、lease-reaper（鎖要有過期時間，同為 lease 思路）、seat-hold（SET NX PX 與 CAS 加到期時間同源）、single-source-of-truth（DB 是唯一真相、cache 是可重建複本）、gateway-authn-service-authz（Gateway 層 cache）、completion-marker
- wiki（跨 source）：optimistic-concurrency、optimistic-concurrency-x-pessimistic-lock、single-writer（並行更新 cache 的順序錯亂）
- ai-new-tech 可能對應：injected-context（常駐層錯誤擴散、越靠近使用端越難修，類比靠近使用者的 cache 難刪）、agent-memory / dreaming（下層變更後上層衍生記憶的失效與重建，類比 cache invalidation 與 TTL 安全網）、memory-salience、prompt caching（AI 端的 cache 與失效）

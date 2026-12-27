---
id: cache-invalidation
title: Cache 失效與防護（Cache invalidation）
type: pattern
summary: 先寫 DB 再刪 cache、TTL 當安全網；熱門 key 用請求合併、查不到的用 NOT_FOUND 加 Bloom filter；有幾份 cache 就要刪幾份，越靠近使用者越難刪
domains: [system-design]
sources: [raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#1, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#3, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#4, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#5, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#6, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#7, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#9]
evidence: [討論結論, 示意]
related: [single-source-of-truth, pessimistic-lock, lease-reaper, transactional-outbox, injected-context-x-cache-invalidation, build-vs-buy, read-replica]
status: active
created: 2026-11-29
last_dreamed: 2026-12-13
review_count: 1
next_review: 2026-12-20
---
# Cache 失效與防護（Cache invalidation）

> 先寫 DB 再刪 cache、TTL 當安全網；熱門 key 用請求合併、查不到的用 NOT_FOUND 加 Bloom filter；有幾份 cache 就要刪幾份，越靠近使用者越難刪

## 重點
- DB 更新後刪 cache，不更新 cache：刪除後下一次讀 miss 直接取最新值，沒有並行更新的順序錯亂 {討論結論}
- 順序固定先寫 DB 再刪 cache：只有「DB 成功、刪除失敗」會留下舊值，而 TTL 限制它最久留一個 TTL {討論結論}
- TTL 不讓資料立刻正確，只限制舊值的最長存活；依可容忍的舊度定（例：價格 5 秒、商品說明 1 小時）{討論結論}
- 熱門 key 過期（stampede）用請求合併：miss 後 `SET lock:<key> NX PX 5000`，只有一個去查 DB 回填，其他人稍等再看 cache {討論結論}
- 查不到的資料（穿透）用 negative caching（`NOT_FOUND` 標記、短 TTL）擋重複查詢，大量假 ID 用 Bloom filter 先擋 {討論結論}
- 有幾份 cache 就要刪幾份：Redis 一次 `DEL`；每個 pod 各自的記憶體 cache 要用 Pub/Sub 廣播失效 {討論結論}
- 越靠近使用者越快但越難刪：browser cache 刪不到，只能靠短 TTL 或版本化網址（`app.v2.js`）{討論結論}

## 細節
| 層 | 怎麼失效 |
| --- | --- |
| Browser | 刪不到；TTL 或版本化網址 |
| CDN | purge API 或 TTL |
| Gateway（Nginx） | purge 規則或 TTL |
| Service memory（每個 pod） | Redis Pub/Sub 廣播 key |
| Redis | 一次 `DEL`；primary-replica 只刪主節點 |

- 空窗期兩種：寫 DB 到刪 cache 的幾毫秒；刪除失敗時最久一個 TTL {討論結論}
- Redis Pub/Sub 不保存訊息，pod 斷線期間漏掉的失效只能靠 TTL 補 {討論結論}
- 請求合併的鎖要帶過期時間（`PX`），持有者掛掉才不會卡住，和 [[lease-reaper]] 同理 {討論結論}
- `NOT_FOUND` 的 TTL 要短，因為資料之後可能被建立；建立時一樣先寫 DB 再刪 `NOT_FOUND` {討論結論}
- Bloom filter：任一 bit 為 0 就一定不存在；全為 1 只是可能存在。每筆真實資料約 10 bit；不能刪除，刪掉的資料只多一次 DB 查詢 {討論結論}

## 在設計中怎麼用
- 什麼情況用：讀多寫少、可以容忍短暫舊值的資料。
- 怎麼用：
  1. 每種資料寫下可容忍的舊度，當 TTL。
  2. 寫入路徑固定「寫 DB → 刪 cache」。
  3. 列出這份資料有幾份 cache（Redis、每個 pod、CDN、瀏覽器），每份都要有失效方法。
  4. 熱門 key 加請求合併；會被亂打 ID 的端點加 negative caching 或 Bloom filter。
- 代價：TTL 越短 DB 負擔越大；DB 才是 source of truth（[[single-source-of-truth]]），cache 只是可重建的複本。

## 未解與衝突
- 原文列為尚未討論：刪除之後，讀請求把剛讀到的舊值寫回 cache 的競態；刪除失敗時用 retry 或 [[transactional-outbox]] 保證再刪一次；cache avalanche（多 key 同時過期）與 TTL 加隨機值 {討論結論}

## 相關
- [[single-source-of-truth]]：DB 是唯一真相，cache 是複本
- [[pessimistic-lock]]：請求合併用的是鎖
- [[lease-reaper]]：鎖要帶過期時間
- [[transactional-outbox]]：保證失效通知送到的下一步
- [[injected-context-x-cache-invalidation]]：跨領域：衍生複本離使用者越近越難修
- [[build-vs-buy]]：single-flight cache 自建時一定要配的三件事
- [[read-replica]]：replica 也是會落後的複本

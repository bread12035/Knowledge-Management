---
source_project: system design & code style
source_file: claude/cache-invalidation-stampede-penetration-layers-pattern.md
title: Cache 一致性、請求合併、穿透防護與分層
first_exported: 2026-11-29
updated: 2026-11-29
---
# Cache 一致性、請求合併、穿透防護與分層

整理日期：2026-11-25。
來源：一次學習討論。主題：DB 更新後 cache 怎麼跟上、怎麼刪、熱門 key 過期與查不到資料時怎麼保護 DB、cache 放在哪些位置。
相關文件：
- `claude/pessimistic-lock-vs-occ-cas-comparison.md`（鎖的觀念，請求合併會用到）
- `claude/transactional-outbox-lease-reaper-idempotent-consumer-pattern.md`（刪除失敗時的重試，本文件的下一步）

## 1. 一句話結論

- DB 更新後，**刪除** cache。不要更新 cache。
- 順序固定：先寫 DB，再刪 cache。
- TTL 是安全網。刪除失敗時，舊值最久停留一個 TTL。
- 空窗期一定存在。TTL 決定它有多長。
- 熱門 key 過期：用請求合併，只讓一個請求去查 DB。
- DB 沒有的資料：用 `NOT_FOUND` 記起來，再加 Bloom filter。
- Cache 是分層的。越靠近使用者越快，但越難刪。

## 2. 名詞

| 名詞 | 白話 |
|---|---|
| Cache invalidation（快取失效） | DB 改了，就把 cache 裡的舊值刪掉。 |
| Stale data（舊資料） | cache 裡的值和 DB 不一樣。 |
| TTL (Time To Live) | 一筆 cache 資料的存活秒數。時間到就自動消失。 |
| Pub/Sub (publish/subscribe) | 一個人把訊息發到頻道，所有訂閱的人都收到。訊息不會保存。 |
| Cache stampede（快取踩踏） | 熱門 key 過期的瞬間，大量請求同時 miss，全部衝去 DB。 |
| Request coalescing（請求合併） | 很多個相同請求同時進來，只讓一個去查 DB，其他的等結果。 |
| Cache penetration（快取穿透） | 請求查的資料 DB 本來就沒有。cache 永遠擋不住，每次都打到 DB。 |
| Negative caching | 把「查不到」這個結果也存進 cache。 |
| Bloom filter（布隆過濾器） | 很小的資料結構。只回答「一定不存在」或「可能存在」。 |
| False positive（誤判） | Bloom filter 說「可能存在」，但其實不存在。 |
| CDN (Content Delivery Network) | 放在世界各地的伺服器，替你保存檔案的副本。 |

## 3. DB 更新後，cache 怎麼跟上

### 3.1 為什麼是「刪除」不是「更新」

兩個請求同時改價格時，更新 cache 的順序可能會亂。

- DB 的最後結果是 130。
- 寫 120 的請求比寫 130 的請求晚一步到 cache。
- cache 的最後結果是 120。舊值一直留著。

刪除沒有這個問題。刪掉之後，下一次讀取直接從 DB 拿最新值。

### 3.2 正常流程

例子：商品 42 的價格從 100 改成 120。

- Step 1：寫 DB，`price = 120`。
- Step 2：刪除 cache 的 `price:42`。
- Step 3：下一次讀取 miss，讀 DB，得到 120。
- Step 4：把 120 放進 cache，TTL 60 秒。

```mermaid
sequenceDiagram
    participant W as 寫入請求
    participant DB
    participant C as Cache
    participant R as 讀取請求
    W->>DB: UPDATE price = 120
    W->>C: DEL price:42
    R->>C: GET price:42
    C-->>R: miss
    R->>DB: SELECT price
    DB-->>R: 120
    R->>C: SET price:42 = 120 (TTL 60s)
```

### 3.3 更新失敗會怎樣

| 失敗的步驟 | cache | DB | 結果 |
|---|---|---|---|
| Step 1（DB 寫入失敗） | 100 | 100 | 兩邊一致，沒有問題 |
| Step 2（DB 成功，刪 cache 失敗） | 100 | 120 | cache 是舊值 |

只有 Step 2 失敗會出問題。所以順序固定：先寫 DB，再刪 cache。

### 3.4 TTL 能補足嗎？空窗期呢？

- TTL 是最後的安全網。舊值最多留一個 TTL，過期後下一次讀取就會拿到新值。
- TTL 不能讓資料立刻正確。
- 空窗期有兩種：
  - 短空窗：Step 1 和 Step 2 之間差幾毫秒，讀到的是舊值。
  - 長空窗：Step 2 失敗，最久一個 TTL。
- TTL 設短，空窗短，但 DB 被讀得更多。TTL 設長，DB 負擔小，但舊值留更久。
- 依資料能容忍的舊度決定。例如價格 5 秒，商品說明 1 小時。

## 4. 怎麼刪：Redis 與 Service memory

核心：cache 放在哪裡，決定要刪幾份。

- Redis 是共用的 cache，只有一份。
- Service memory 是每個 pod 各自的 cache，有幾個 pod 就有幾份。

### 4.1 比較

| | Redis | Service memory |
|---|---|---|
| cache 份數 | 1 份，所有 pod 共用 | 每個 pod 1 份 |
| 刪除指令 | `r.delete(key)` | `cache.pop(key)` |
| 一次刪除的範圍 | 全部 pod | 只有自己這個 pod |
| 舊值最久停留 | 刪除失敗時，一個 TTL | 其他 pod 一定有舊值，最久一個 TTL |

```python
# Redis
db.execute("UPDATE items SET price = 120 WHERE id = 42")
r.delete("price:42")          # 對應 DEL price:42

# Service memory（只刪自己這個 pod）
db.execute("UPDATE items SET price = 120 WHERE id = 42")
cache.pop("price:42", None)
```

### 4.2 Service memory：用 Pub/Sub 通知所有 pod

- Step 1：Pod A 寫 DB，`price = 120`。
- Step 2：Pod A 刪自己的 cache，並發佈訊息 `price:42` 到頻道 `cache-invalidate`。
- Step 3：Redis 把訊息送給所有訂閱者（Pod B、Pod C）。
- Step 4：Pod B、Pod C 各自刪掉自己的 `price:42`。

```python
# 寫入的 pod
db.execute("UPDATE items SET price = 120 WHERE id = 42")
cache.pop("price:42", None)
r.publish("cache-invalidate", "price:42")

# 每個 pod 啟動時都要訂閱
sub = r.pubsub()
sub.subscribe("cache-invalidate")
for msg in sub.listen():
    if msg["type"] == "message":
        cache.pop(msg["data"].decode(), None)
```

注意：Pub/Sub 不保存訊息。Pod 斷線或重啟期間會錯過訊息。這時靠 TTL 補。

### 4.3 多個 Redis

原則：有幾份 cache，就要刪幾份。

| 架構 | 怎麼刪 |
|---|---|
| Primary-replica（一主多副本） | 只刪主節點。Redis 自動複製到副本，中間有很短的延遲。 |
| Cluster（資料分散在多個節點） | 一個 key 只在一個節點上。Client 自動送到正確節點，一次 `DEL` 就夠。 |
| 完全獨立的多個 Redis（例如不同機房） | 每一個都要刪，或用廣播通知。問題和多 pod 一樣。 |

## 5. 熱門 key 過期：請求合併

問題：`price:42` 每秒 1000 個請求，它在這一秒過期。

- 沒有合併：1000 個 DB 查詢。
- 有合併：1 個 DB 查詢。其他 999 個請求等結果。

### 流程

- Step 1：1000 個請求同時 miss。
- Step 2：每個請求都嘗試拿鎖 `lock:price:42`。只有 1 個成功。
- Step 3：沒拿到鎖的請求等一下（例如 50 毫秒），再看一次 cache。
- Step 4：拿到鎖的請求查 DB，把結果放進 cache，然後解鎖。
- Step 5：其他請求再看 cache，這次 hit。

```python
def get_price(id):
    key = f"price:{id}"
    v = cache.get(key)
    if v is not None:
        return v

    # SET NX PX：key 不存在才設定（NX），5000 毫秒後自動過期（PX）
    if r.set(f"lock:{key}", "1", nx=True, px=5000):
        try:
            v = cache.get(key)          # 再看一次，可能別人剛補好
            if v is not None:
                return v
            v = db.query(id)
            cache.set(key, v, ex=60)
            return v
        finally:
            r.delete(f"lock:{key}")
    else:
        for _ in range(20):             # 最多等 1 秒
            time.sleep(0.05)
            v = cache.get(key)
            if v is not None:
                return v
        return db.query(id)             # 等太久，自己去查 DB
```

### 三個必要的細節

- 鎖要有過期時間（`px=5000`）。拿到鎖的請求當機時，鎖才不會永遠不解開。
- 等待要有上限。等不到就自己去查 DB。
- 拿到鎖後，要再看一次 cache。避免重複查 DB。

### 鎖放在哪裡

| | 程式內的鎖（每個 pod 自己的鎖） | Redis 鎖（所有 pod 共用） |
|---|---|---|
| 一個 key 過期時的 DB 查詢數 | 每個 pod 1 個（共 N 個） | 全部只有 1 個 |
| 需要 Redis | 不需要 | 需要 |
| 適合 | Service memory 的 cache | Redis 的 cache |

## 6. DB 沒有的資料：快取穿透

問題：有人一直查 `item:999999`，這個商品不存在。cache 永遠 miss，每次都打到 DB。

### 6.1 Negative caching：記住「查不到」

- Step 1：請求查 `item:999999`，cache miss。
- Step 2：查 DB，沒有這筆資料。
- Step 3：把特殊標記 `NOT_FOUND` 放進 cache，TTL 設短（例如 30 秒）。
- Step 4：下一次請求 hit，看到 `NOT_FOUND`，直接回傳「查不到」。

```python
NOT_FOUND = "__NOT_FOUND__"

def get_item(id):
    key = f"item:{id}"
    v = cache.get(key)
    if v == NOT_FOUND:        # cache 裡記著「查不到」
        return None
    if v is not None:
        return v

    v = db.query(id)
    if v is None:
        cache.set(key, NOT_FOUND, ex=30)   # 短 TTL
    else:
        cache.set(key, v, ex=60)
    return v
```

注意：「cache 裡沒有這個 key」和「cache 裡記著查不到」是兩件事。所以要用特殊標記，不能直接存 `None`。

兩個要注意的地方：
- TTL 要短。商品之後可能被建立。
- 建立資料時，要刪掉 `NOT_FOUND`。規則和前面一樣：寫 DB，再刪 cache。

### 6.2 Bloom filter：用規則快速判斷「一定不存在」

問題：攻擊者用大量不同的假 ID，`NOT_FOUND` 會把 cache 塞滿。

最簡單的規則：檢查 ID 格式（例如必須是正整數、不能超過最大值）。不合格的請求，連 cache 都不用查。Bloom filter 是同一個想法，能處理「格式正確，但 DB 沒有」的 ID。

運作方式：一排 bit（0 或 1）加 2 個以上的 hash 函數。

例子：10 個 bit，2 個 hash 函數，一開始全是 0。

- 加入 `item:1`：hash 算出位置 2 和 5，這兩個 bit 設成 1。
- 加入 `item:2`：位置 5 和 7，這兩個 bit 設成 1。現在 bit 2、5、7 是 1。
- 查 `item:999`：位置 3 和 8。bit 3 是 0，所以**一定不存在**，直接回傳。
- 查 `item:7`：位置 2 和 7。兩個 bit 都是 1（是別的資料設的），回答「可能存在」。這是誤判，請求繼續往下查。

只要有一個 bit 是 0，就一定不存在。全部都是 1，只能說可能存在。

### 在系統裡的流程

- Step 1：請求進來，先問 Bloom filter。
- Step 2：回答「一定不存在」，直接回傳。不查 cache，也不查 DB。
- Step 3：回答「可能存在」，照原本流程查 cache，miss 再查 DB。誤判的請求會被 `NOT_FOUND` 擋住。

```python
def get_item(id):
    if not r.bf().exists("item_bloom", id):   # Redis 的 BF.EXISTS
        return None                            # 一定不存在
    return get_item_from_cache_or_db(id)       # 原本的流程

def create_item(item):
    db.insert(item)
    r.bf().add("item_bloom", item.id)          # 新增資料時，一定要加進去
```

比 `NOT_FOUND` 好的地方：不用為每個假 ID 存一筆資料。每筆真實資料大約只用 10 個 bit。

兩個要注意的地方：
- 新增資料時，一定要加進 filter。漏了，真實存在的資料會被誤判為「一定不存在」。這是最嚴重的錯誤。
- 不能刪除資料。DB 刪掉的資料，filter 裡還是「可能存在」。這只會多一次 DB 查詢，沒有危害。

## 7. Cache 分層

請求從使用者出發，一層一層往後走。哪一層 hit，就在那一層回傳。

注意：Redis 不是 DB。它是放在 service 和 DB 之間的 cache 服務。DB 自己的內部也有 cache。

| 位置 | 放什麼 | 目的 | 怎麼刪 |
|---|---|---|---|
| Browser（瀏覽器） | 圖片、JS、API 回應 | 不用發出網路請求，最快 | 你刪不到。只能靠 TTL，或改網址（例如 `app.v2.js`） |
| CDN | 圖片、靜態檔、公開頁面 | 使用者從最近的伺服器下載，減少延遲和 origin 負擔 | 呼叫 CDN 的 purge API，或靠 TTL |
| Gateway / Reverse proxy（例如 Nginx） | 整個 API 的回應 | 在請求進到 service 之前就擋掉 | 設定 purge 規則，或靠 TTL |
| Service memory | 物件、DataFrame | 不用任何網路，比 Redis 更快 | 每個 pod 各刪（Pub/Sub 廣播） |
| Redis | 查詢結果、session | 所有 pod 共用，保護 DB | 一次 `DEL` |
| DB 內部（buffer pool） | 常用的資料頁 | DB 少讀硬碟 | 自動管理 |

規律：越靠近使用者，越快，但越難刪。所以靠近使用者的層，TTL 要設短，或用版本化網址。

其他：DNS cache（網域對應 IP）、CPU cache（硬體層）。

## 8. 問題與做法對照

| 問題 | 做法 |
|---|---|
| DB 改了，cache 還是舊值 | 寫 DB 後刪 cache |
| 刪 cache 可能失敗 | TTL 當安全網；之後學重試 |
| 多個 pod 的 Service memory | Pub/Sub 廣播刪除 |
| 熱門 key 過期，DB 被打爆 | 請求合併（鎖加再看一次） |
| 一直查不存在的資料 | `NOT_FOUND`，TTL 設短 |
| 大量假 ID 攻擊 | Bloom filter |
| 靠近使用者的層刪不掉 | 短 TTL，或版本化網址 |

## 9. 設計提醒

- 順序固定：先寫 DB，再刪 cache。
- Pub/Sub 不保存訊息，漏掉的訊息要靠 TTL 補。
- 請求合併的鎖要有過期時間，等待要有上限，拿鎖後要再看一次 cache。
- 新增資料時：要加進 Bloom filter，也要刪掉對應的 `NOT_FOUND`。
- 尚未討論：讀請求在刪除之後，把剛讀到的舊值寫回 cache 的競態（race condition）。
- 尚未討論：解鎖時要確認鎖是自己的，避免解到別人的鎖。

## 10. 下一步學習

最自然的下一個概念：**刪除失敗或訊息丟失時，怎麼保證一定會再刪一次**（retry 與 Transactional Outbox）。

之後可以接著學：
- Bloom filter 怎麼和 DB 保持同步（啟動時載入、定期重建）。
- 很多個不同的 key 同時過期（cache avalanche，快取雪崩），以及 TTL 加隨機值。
- Browser 和 CDN 的 cache 控制（`Cache-Control` 標頭與版本化網址）。

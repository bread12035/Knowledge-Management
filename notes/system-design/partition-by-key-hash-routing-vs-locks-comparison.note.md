---
raw: raw/system-design/partition-by-key-hash-routing-vs-locks-comparison.md
raw_sha256: ac85fe8961e20e1acc0df80b4c710f5f1c013cb0d26b1c1a582365c64632e4cf
source: system-design
title: Partition by key 與 hash：第三種避開 race condition 的方法
generated: 2026-12-13
---
# Partition by key 與 hash：第三種避開 race condition 的方法（note）

## 一句話
悲觀鎖讓人等、樂觀鎖讓人重做、partition by key 讓兩個 worker 碰不到同一個 key；hash 有兩種用途：分區 hash 決定「誰來做」，版本 hash 判斷「資料變了沒」，分區之後仍要保留 CAS 並另外保護跨 key 的共用位置。

## 主張
證據標記對照：原文是 2026-12-12 Claude Code session 的學習筆記。原文的 `[已查證]` 只寫明來自 case study 討論（第 3、6、9 節），未指明一手來源，標 {討論結論}；`[未查證]` 與「由定義推出」標 {我的判斷}；`[待決]` 標 {討論結論} 並寫明未定；原文無標記處用 {討論結論}；`hash(1001) % 3 = 2` 等例子值標 {示意}。原文沒有寫明任何使用者決定，故不標 {使用者決定}。

### 一句話版本
- 三種避開 race condition 的做法：悲觀鎖讓後到者等待，樂觀鎖讓後到者重做，partition by key 讓兩個 worker 拿不到同一份資料 {討論結論} (一句話版本)
- Hash 有兩種用途：分區用 `hash(key)` 決定誰來做，版本用 `hash(資料內容)` 判斷資料變了沒 {討論結論} (一句話版本)

### Why
- 重做很貴（例如 LLM 呼叫、付款）或衝突很多時，悲觀鎖的等待與樂觀鎖的重做都痛 {討論結論} (Why)
- Partition by key 的想法是一開始就不讓兩個寫入者拿到同一份資料，讓衝突在源頭消失 {討論結論} (Why)

### What
- Partition by key：用資料的 key（例如 `order_id`）決定交給哪個 worker，同一個 key 永遠交給同一個 worker {討論結論} (What)
- Partition by key 是做到 single writer（每份資料只有一個寫入者）的一種方法 {討論結論} (What)
- Hash 分區的公式是 `hash(key) % N`，N 是 worker 數量，結果是分區編號 {討論結論} (What)
- Version hash 是對資料內容算出的 hash（例如 SHA256），內容變了 hash 就變 {討論結論} (What)
- Head-of-line blocking：同一分區前面的工作卡住，後面全部等 {討論結論} (What)
- 類比是銀行每位客戶固定一位櫃員；不同在於櫃員請假時要有人接手那個分區，客戶多的櫃員會比較忙 {討論結論} (What)

### How
- 例子：3 個 worker、key 為 `order_id`；訂單 1001 的 E1、E2 都算出 `hash(1001) % 3 = 2`，進 worker 2 的同一個佇列，依序處理 E1 → E2，無人搶 {示意} (How Step 1–5)
- 不同 key（例如訂單 1002）可能進另一個 worker，與 1001 並行處理 {示意} (How)

### 三種做法對照
- 衝突處理時機：悲觀鎖在開始前用等待處理，樂觀鎖在寫入時用重做處理，partition by key 在開始前讓衝突不發生 {討論結論} (三種做法對照)
- 後到者的代價：悲觀鎖是等，樂觀鎖是白做一次，partition by key 沒有，但同分區的工作要排隊 {討論結論} (三種做法對照)
- 所需設施：悲觀鎖要鎖加 lease，樂觀鎖要版本憑證加條件寫入，partition by key 要分區規則、通常要分區訊息系統 {討論結論} (三種做法對照)
- 同一個 key 的順序：鎖只保證不同時做、不管先後；樂觀鎖靠版本檢查擋掉舊的；partition by key 天生依序 {討論結論} (三種做法對照)
- 同一個 key 事件多、順序重要、量大、已有 Kafka 類系統時選 partition by key {討論結論} (怎麼選)
- 單與單互相獨立、事件少、處理時間差很大、只有 Postgres 時選 worker pool 加 CAS {討論結論} (怎麼選)
- 衝突少、重做便宜選樂觀鎖；重做貴選悲觀鎖或 single writer queue {討論結論} (怎麼選)

### Hash 整理：兩種用途
- 分區 hash 在處理前算 `hash(key)`，回答「誰來做」，屬於 partition by key；改 N 要重新分區 {討論結論} (Hash 整理)
- 版本 hash 在寫入時算資料內容的 hash，回答「資料變了沒」，屬於樂觀鎖（CAS）：讀到 H1，寫入時比對是否仍是 H1 {討論結論} (Hash 整理)
- 版本 hash 可以換成 version 欄位或 GCS 的 generation，角色相同，都代表「資料現在是哪一版」 {討論結論} (Hash 整理)

### 決定與規則
- 分區之外仍建議保留 CAS，因為換版時新舊 pod 可能短暫都認為自己擁有同一個分區 {討論結論} (決定與規則)
- 分區的 key 要和要保護的資源是同一種 key {討論結論} (決定與規則)
- 不同 key 寫同一個共用位置（例如全部訂單的計數）仍會撞；要對共用位置做 CAS，或讓它只有一個寫入者 {討論結論} (決定與規則)
- Partition by key 的代價：head-of-line blocking、負載可能不均、改 worker 數要重新分區 {討論結論} (決定與規則)
- 以產品類別分區時，某個分區的 pod 當機，那類工作就沒人處理 {討論結論} (決定與規則)

### 容易搞錯
- 樂觀鎖不是「寫完再復原」：寫入被拒時資料沒被改，只需丟掉自己算的結果、重讀、再做一次；原文引用 wiki `KM:optimistic-concurrency` 的 409 行為 {討論結論} (容易搞錯)
- 悲觀鎖不一定在 transaction 裡：`SELECT ... FOR UPDATE` 只是一種，程式內的 lock 也是悲觀鎖 {我的判斷} (容易搞錯)
- 分流之後仍需保護：分區只保證同一個 key，兩個 pod 寫同一個共用位置還是會撞 {討論結論} (容易搞錯)
- 分區 hash 不能發現資料被改過，它只決定誰來做；要擋過期寫入，另外用版本憑證做條件寫入 {我的判斷} (容易搞錯)

### 待決與下一步
- 未定：改 worker 數量時怎麼減少重新分區的成本，討論中尚未展開 {討論結論} (待決)
- 原文沒有分區 hash 的程式碼 {討論結論} (待決)
- 下一步：分流之後，不同 key 要寫同一個共用位置時怎麼處理 {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：worker-pool-claim（sequential / partition / worker pool 三種推進方式，本篇補 partition 細節）、pessimistic-lock、optimistic-concurrency、optimistic-concurrency-x-pessimistic-lock（本篇加入第三種做法）、single-writer（partition by key 是其實作）、versioned-write（GCS generation 當版本憑證）、seat-hold（CAS 條件寫入）、lease-reaper（鎖加 lease）、pubsub-delivery（分區訊息系統、同一 subscription 的 listener 分工）、gg-recycling-case-study、reliable-event-processing、postgres-hub（只有 Postgres 時選 worker pool 加 CAS）
- system-design raw：pessimistic-lock-vs-occ-cas-comparison、case-study-3c-recycling-service-sequential-vs-worker-pool（第 3、6、9 節）、lost-update-lock-vs-version-check-single-pod-pattern、versioned-write-gcs-generation-precondition-pattern
- ai-new-tech 概念：single-writer（guide 6.2，每份記憶只有一個寫入者）、optimistic-concurrency（版本 hash 條件寫入）、km-dreaming-design 的 analyzer worker pool（多個 agent 平行處理時依 key 分派避免互撞）、llm-wiki 的變更偵測（用內容 sha256 判斷 raw 變了沒，即版本 hash 用途）

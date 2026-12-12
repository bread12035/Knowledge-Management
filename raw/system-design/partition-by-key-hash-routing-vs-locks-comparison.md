---
source_project: system design & code style
source_file: claude/partition-by-key-hash-routing-vs-locks-comparison.md
title: Partition by key 與 hash：第三種避開 race condition 的方法
first_exported: 2026-12-13
updated: 2026-12-13
---
---
name: partition-by-key-hash-routing-vs-locks-comparison
aliases: [Partition by key, 分流, 依 key 分區, hash 分區, hash routing, 版本 hash, version hash, content_sha256]
date: 2026-12-12
sources: [Claude Code session https://claude.ai/code/session_01BNEgq9aKX4WVeVP4ce7GLn]
related: [[pessimistic-lock-vs-occ-cas-comparison]], [[case-study-3c-recycling-service-sequential-vs-worker-pool]], [[lost-update-lock-vs-version-check-single-pod-pattern]], [[versioned-write-gcs-generation-precondition-pattern]]
---

# Partition by key 與 hash：第三種避開 race condition 的方法

## 一句話版本

- 悲觀鎖：讓人等。
- 樂觀鎖：讓人重做。
- Partition by key：讓人碰不到同一份資料。
- Hash 有兩種用途。分區用 hash 決定「誰來做」。版本用 hash 判斷「資料變了沒」。

## 為什麼需要它（why）

- 兩個 worker 同時改同一份資料，會有 race condition。
- 悲觀鎖要等。樂觀鎖要重做。
- 重做很貴（例如 LLM 呼叫、付款）或衝突很多時，兩種都痛。
- 想法：一開始就不讓兩個人拿到同一份資料。衝突在源頭消失。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Partition by key（依 key 分區） | 用資料的 key（例如 `order_id`）決定交給哪個 worker。同一個 key 永遠交給同一個 worker。 |
| Single writer（單一寫入者） | 每份資料只有一個寫入者。Partition by key 是做到它的一種方法。 |
| Hash 分區 | `hash(key) % N`。N 是 worker 數量。結果是分區編號。 |
| Version hash（版本憑證） | 對資料內容算出的 hash（例如 SHA256）。內容變了，hash 就變。 |
| Head-of-line blocking | 同一分區前面的工作卡住，後面全部等。 |

類比：銀行每位客戶固定一位櫃員。
不同點：櫃員請假時，要有人接手那個分區。客戶多的櫃員會比較忙。

## 怎麼運作（how）

小例子：3 個 worker，key 是 `order_id`。訂單 1001 有兩個 event，E1 和 E2。

- Step 1：E1 進來，帶 key 1001。
- Step 2：算 `hash(1001) % 3`。假設結果是 2（示意數字）。
- Step 3：E1 放進 worker 2 的佇列。
- Step 4：E2 的 key 也是 1001，同樣算出 2，進同一個佇列。
- Step 5：worker 2 依序處理 E1、E2。沒有人跟它搶。
- 同時，訂單 1002 可能進 worker 0，兩邊並行。

輸出：1001 的處理順序是 E1 → E2。

## 三種做法對照

| | 悲觀鎖 | 樂觀鎖 | Partition by key |
|---|---|---|---|
| 衝突何時處理 | 開始前，用等待 | 寫入時，用重做 | 開始前，不讓它發生 |
| B 的代價 | 等 | 白做一次 | 無。但同分區的工作要排隊 |
| 需要什麼 | 鎖，加 lease | 版本憑證，加條件寫入 | 分區規則，通常要分區訊息系統 |
| 同一個 key 的順序 | 鎖只管「不同時做」，不管先後 | 靠版本檢查擋掉舊的 | 天生依序 |

怎麼選：

- 同一個 key 的事件很多、順序重要、量大、已有 Kafka 類系統 → Partition by key。`[已查證]`
- 單與單互相獨立、事件少、處理時間差很大、只有 Postgres → worker pool 加 CAS。`[已查證]`
- 衝突少、重做便宜 → 樂觀鎖。重做貴 → 悲觀鎖或 single writer queue。（見 [[pessimistic-lock-vs-occ-cas-comparison]]）

## Hash 整理：兩種用途

| | 分區 hash | 版本 hash |
|---|---|---|
| 算什麼 | `hash(key)` | `hash(資料內容)`，例如 SHA256 |
| 什麼時候用 | 處理前 | 寫入時 |
| 回答什麼問題 | 誰來做？ | 資料變了沒？ |
| 屬於 | Partition by key | 樂觀鎖（CAS） |
| 例子 | `hash(1001) % 3` | 讀到 H1，寫入時比對是否還是 H1 |
| 改動的代價 | 改 N 要重新分區 | 無 |

版本 hash 可以換成 version 欄位或 GCS 的 generation。它們的角色相同：代表「資料現在是哪一版」。

## 決定與規則

- `[已查證]` 分區之外，仍建議保留 CAS。原因：換版時，新舊 pod 可能短暫都認為自己擁有同一個分區。
- `[已查證]` 分區的 key 要和要保護的資源是同一種 key。
- `[已查證]` 不同 key 寫同一個共用位置（例如全部訂單的計數），還是會撞。要對共用位置做 CAS，或讓它只有一個寫入者。
- `[已查證]` 代價：head-of-line blocking、負載可能不均、改 worker 數要重新分區。以產品類別分區時，某個分區的 pod 當機，那類工作沒人處理。

來源：[[case-study-3c-recycling-service-sequential-vs-worker-pool]]，第 3、6、9 節。

## 容易搞錯

- 「樂觀鎖是寫完再復原」
  - 原因：寫入被拒時，資料根本沒被改。
  - 修法：沒有東西要復原。丟掉自己算的結果，重讀，再做一次。`[已查證]`（wiki `KM:optimistic-concurrency`，引用官方文件的 409 行為）
- 「悲觀鎖一定在 transaction 裡」
  - 原因：在 transaction 裡鎖（`SELECT ... FOR UPDATE`）只是其中一種。程式內的 lock 也是悲觀鎖。`[未查證]`
- 「分流之後就不用任何保護」
  - 症狀：兩個 pod 寫同一個共用位置，還是撞。
  - 原因：分區只保證同一個 key。
  - 修法：對共用位置做 CAS，或讓它只有一個寫入者。
- 「分區 hash 能發現資料被改過」
  - 原因：分區 hash 只決定誰來做，不比較版本。
  - 修法：要擋過期的寫入，另外用版本憑證做條件寫入。`[未查證]`（由定義推出）

## 待決與下一步

- `[待決]` 改 worker 數量時，怎麼減少重新分區的成本。討論中還沒展開。
- `[待決]` 這個 note 沒寫分區 hash 的程式碼。
- 下一步：分流之後，不同 key 要寫同一個共用位置時，怎麼處理。

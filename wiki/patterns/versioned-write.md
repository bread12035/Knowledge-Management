---
id: versioned-write
title: 版本檢查加有條件寫入（Versioned conditional write）
type: pattern
summary: 多個寫入者寫同一個 object 時，比 input version、不比較新就 skip，再用儲存端的條件寫入（GCS ifGenerationMatch）讓檢查與寫入成為同一個原子動作；412 就重讀重試，用盡交給重送
domains: [system-design]
sources: [raw/system-design/versioned-write-gcs-generation-precondition-pattern.md#1, raw/system-design/versioned-write-gcs-generation-precondition-pattern.md#3, raw/system-design/versioned-write-gcs-generation-precondition-pattern.md#4, raw/system-design/versioned-write-gcs-generation-precondition-pattern.md#5, raw/system-design/versioned-write-gcs-generation-precondition-pattern.md#6, raw/system-design/versioned-write-gcs-generation-precondition-pattern.md#8]
evidence: [討論結論, 示意]
related: [pessimistic-lock, optimistic-concurrency-x-pessimistic-lock, worker-pool-claim, idempotent-consumer, pubsub-delivery, single-source-of-truth, lost-update]
status: active
created: 2026-12-06
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# 版本檢查加有條件寫入（Versioned conditional write）

> 多個寫入者寫同一個 object 時，比 input version、不比較新就 skip，再用儲存端的條件寫入（GCS ifGenerationMatch）讓檢查與寫入成為同一個原子動作；412 就重讀重試，用盡交給重送

## 重點
- 「先檢查、再寫入」仍有空檔（TOCTOU）：兩個 pod 都在檔案不存在時通過檢查，後寫的直接覆蓋；檢查與寫入必須是同一個原子動作 {討論結論}
- GCS 做法：讀 object 的 `generation` 與 metadata `version` → 現有 `version >= 我的` 就 skip → 帶 `ifGenerationMatch=<讀到的 generation>` 寫入（不存在時用 `0`）→ 412 Precondition Failed 就重讀；重試有上限，用完 nack 讓 Pub/Sub 重送 {討論結論}
- 比的是 input version（這份結果用哪一版輸入算出來），不是 event 時間：pod 讀「當下」資料計算時，較晚的 event 可能用較舊的資料，通過時間檢查後蓋掉新結果 {討論結論}
- 比較用 `>=` 而不是 `>`：版本相同的重送 event 直接 skip，天然冪等 {討論結論}
- 能用遞增版本號就不要用時鐘時間（clock skew）；資料來源沒有版本就先加版本欄位，沒有版本就無法判斷誰比較新 {討論結論}

## 細節
- 取得 input version 的兩個方法：A 固定輸入（event 帶版本號，pod 讀該版歷史資料，如 Delta time travel）；B 記錄輸入版本（把 `input_version` 寫進 metadata 再比較）{討論結論}
- 版本放 object metadata：檢查只讀 metadata 不下載 parquet；metadata 與資料同一次上傳，不會「內容新、版本舊」{討論結論}
- 被 412 拒絕後要重讀再決定，因為搶先寫入的一方版本可能更舊 {討論結論}
- 模擬五種情境（正常、反序、B 插隊、A 插隊、重送）最後都留下較新的 B；沒有原子檢查的對照組會留下舊的 A {討論結論}
- 寄信、扣款這類無法寫成「設定」的動作，要另記已處理的 event ID，而且記錄本身也要原子（主鍵衝突或 `ifGenerationMatch=0`）{討論結論}

## 在設計中怎麼用
- 什麼情況用：多個 worker 各自計算、寫同一個 key 的完整快照（例 `items/{item_id}.parquet`）。
- 怎麼用：結果帶 input version；寫入一律走儲存端條件寫入；被拒就重讀；重試上限後交給訊息重送。
- 限制：`ifGenerationMatch` 只保證單一 object；一次要改多個 object（parquet 加 pointer）改用 Postgres transaction 或 release + pointer（[[single-source-of-truth]]）{討論結論}
- 限制：假設結果是完整快照；兩個 event 各改部分欄位時要改成 read-modify-write {討論結論}
- 真正的鎖加 lease 擋不住慢的 pod：鎖過期後它仍可能寫入，所以最後一道檢查要放在儲存端；這就是 fencing token 的想法（[[worker-pool-claim]] 用 `attempts`）{討論結論}

## 相關
- [[pessimistic-lock]]：CAS 是同一類做法
- [[optimistic-concurrency-x-pessimistic-lock]]：跨領域：`content_sha256` 與 `generation` 是同一個機制
- [[worker-pool-claim]]：fencing token 擋過期 worker
- [[idempotent-consumer]]：無法冪等的副作用要記 event ID
- [[pubsub-delivery]]：重試用盡交給重送
- [[single-source-of-truth]]：多個 object 要一起生效時改用 release + pointer
- [[lost-update]]：單 pod 版本：lock 加 version check

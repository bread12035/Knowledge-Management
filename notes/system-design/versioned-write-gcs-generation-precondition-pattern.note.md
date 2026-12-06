---
raw: raw/system-design/versioned-write-gcs-generation-precondition-pattern.md
raw_sha256: 27d1f924dbf1a6018e9b33f609213b258fc5230a5dd6a7f45830555ad2373e88
source: system-design
title: 版本檢查鎖 + 原子寫入：兩個 pod 寫同一個 GCS parquet，如何避免舊結果蓋掉新結果
generated: 2026-12-06
---
# 版本檢查鎖 + 原子寫入：兩個 pod 寫同一個 GCS parquet，如何避免舊結果蓋掉新結果（note）

## 一句話
多個 pod 寫同一個 GCS object 時，用「讀 generation 與 metadata 版本 → 版本不比較新就 skip → 帶 `ifGenerationMatch` 有條件寫入 → 412 就重讀重試，用盡則 nack」讓檢查與寫入成為同一個原子動作；比的應是 input version 而不是 event 時間，比較用 `>=` 同時處理重送。

## 主張
證據標記對照：原文是學習筆記（2026-11-30），沒有證據標記，一律標 {討論結論}；原文沒有明寫使用者決定。程式與驗證表是原文用假的 bucket 模擬的結果；`items/{item_id}.parquet`、version 1/2、時間 100/200 是教學示意。

### §1 一句話版本
- 這種「鎖」不是真的鎖，而是版本檢查：寫入前比較版本，自己不比較新就不寫 {討論結論} (§1)
- 檢查與寫入必須是同一個原子動作；分成兩步，中間會有空檔 {討論結論} (§1)
- GCS 的做法是寫入時帶 `ifGenerationMatch`，條件不成立時 GCS 回 412 Precondition Failed 拒絕寫入 {討論結論} (§1)

### §2 名詞
- TOCTOU（Time-Of-Check to Time-Of-Use）：檢查完到真正動手之間，別人可能已經改了東西 {討論結論} (§2)
- GCS `generation` 是 object 目前的版本號，每次寫入都會變 {討論結論} (§2)
- `ifGenerationMatch=0` 代表「object 必須還不存在」才准寫 {討論結論} (§2)
- Input version 指這份 result 是用哪一版輸入資料算出來的 {討論結論} (§2)

### §3 問題
- Pub/Sub event 同時進兩個 pod、各寫同一個 item 的 parquet 時，較慢的 pod 最後才寫，會把較新的結果蓋掉 {討論結論} (§3)
- 「先檢查、再寫入」仍會出事：兩個 pod 都在檔案不存在時通過檢查，後寫的直接覆蓋；空檔縮小但沒有消失 {討論結論} (§3)

### §4 解法：版本檢查 + 有條件寫入
- Step 1：讀 object 現況，取得 `generation` 與 metadata 裡的 `version`；檔案不存在時 `generation` 用 `0` {討論結論} (§4)
- Step 2：現有 `version >= 我的 version` 時回傳 skip，不寫 {討論結論} (§4)
- Step 3：用 `if_generation_match=<Step 1 的 generation>` 寫入，同時把自己的 `version` 寫進 metadata {討論結論} (§4)
- Step 4：收到 412 代表有人搶先，回 Step 1 重讀；重試有上限（範例 `retries=3`），用完仍失敗就 nack 讓 Pub/Sub 重送 {討論結論} (§4)
- Python 範例用 `google.api_core.exceptions.PreconditionFailed` 捕捉 412，回傳值為 `written`、`skip_stale`、`give_up`（呼叫端 nack） {討論結論} (§4)
- 模擬驗證：正常順序、反序、B 插隊（A 被 412 後重讀 skip）、A 插隊（B 被 412 後重讀寫入）、重送，五種情境最後都留下較新的 B {討論結論} (§4 驗證結果)
- 對照組：沒有原子檢查的版本在 B 先寫完、A 早已通過檢查時無條件寫入，檔案變成舊的 A {討論結論} (§4 驗證結果)

### §5 比較什麼版本
- result 只依賴 event 內容時，可以比 event 時間 {討論結論} (§5)
- pod 收到 event 後讀「當下」資料來算時，event 時間不可靠：較晚的 event 可能用較舊的資料算出結果，通過時間檢查後蓋掉新結果 {討論結論} (§5)
- 方法 A 固定輸入：event 帶版本號，pod 讀該版本的資料；前提是資料來源能讀歷史版本（例如 Delta time travel） {討論結論} (§5)
- 方法 B 記錄輸入版本：寫入時把 `input_version` 放進 metadata 並比較它；前提是資料來源有版本號、更新時間或 hash {討論結論} (§5)
- 兩者都沒有時，先在資料來源加版本欄位；沒有版本就無法判斷誰比較新 {討論結論} (§5)
- 時間戳有 clock skew 風險；能用遞增版本號就不要用時鐘時間 {討論結論} (§5)

### §6 冪等
- Pub/Sub 是 at-least-once，同一個 event 可能送兩次，例如處理超過 ack deadline {討論結論} (§6)
- 比較用 `>=` 而不是 `>`，版本相同的重送 event 會被跳過 {討論結論} (§6)
- 結果只依賴固定輸入時，重做結果一樣，天然冪等 {討論結論} (§6)
- 結果依賴當下資料時，目標改成收斂：最後留下的是用最新資料算的那一份 {討論結論} (§6)
- 寄信、扣款這類無法設計成「設定」的動作，要另外記錄已處理的 event ID，且記錄要用原子動作（主鍵衝突或 `ifGenerationMatch=0`） {討論結論} (§6)

### §7 設計原因
- 版本放在 object metadata，檢查時只讀 metadata，不用下載 parquet {討論結論} (§7)
- metadata 與資料同一次上傳，版本和內容一起生效，不會出現「內容新、版本舊」 {討論結論} (§7)
- 用 `generation` 當寫入條件，檢查與寫入由 GCS 一次完成，沒有空檔 {討論結論} (§7)
- 被拒絕後要重讀再決定，因為搶先寫入的一方版本可能更舊 {討論結論} (§7)
- 重試設上限避免無限迴圈，用完交給 Pub/Sub 重送 {討論結論} (§7)

### §8 限制
- `ifGenerationMatch` 只保證單一 object 的原子性；一個 item 對應一個 object 時剛好夠用 {討論結論} (§8)
- GCS 沒有跨 object 的 transaction；一次動作要更新多個 object（例如 parquet 加 pointer 檔）時，改用 Postgres transaction 或 Release / Pointer 模式 {討論結論} (§8)
- 這個流程假設 result 是 item 的完整快照；兩個 event 各改部分欄位時丟掉舊的會遺失資料，要改成 read-modify-write {討論結論} (§8)
- 真正的 lock 加 lease 擋不住慢的 pod：鎖過期後慢的 pod 仍可能寫入，最後一道檢查要放在儲存端 {討論結論} (§8)

### §9 下一步
- Fencing token 是下一個主題：用遞增號碼讓儲存端擋住 lock 過期後的慢 pod；本筆記的 `generation` 與 `version` 是同一個想法 {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- optimistic-concurrency：寫入時帶版本、不符就重讀重試，本文是 GCS 上的具體實作（目前該頁 domains 只有 AI，可補 system-design 來源）
- optimistic-concurrency-x-pessimistic-lock：本文 §8 說明 lock + lease 擋不住慢 pod，補充兩者的取捨
- pessimistic-lock：原文相關筆記 `pessimistic-lock-vs-occ-cas-comparison`
- idempotent-consumer：§6 以 `>=` 跳過重送、記錄已處理 event ID
- pubsub-delivery：at-least-once、ack deadline 重送、nack
- reliable-event-processing：at-least-once 下讓效果只發生一次的 topic
- lease-reaper：lease 過期後慢 worker 仍可能寫入的問題
- seat-hold：同樣用條件寫入讓儲存端決定唯一贏家
- single-source-of-truth：§8 的 Release / Pointer 模式
- single-writer：從結構上避免並行寫入的替代做法
- earnings-gcp-onprem-handover：結果先落地 GCS 的流程，可能適用
- 新概念候選：fencing token、TOCTOU、input version（收斂而非冪等）
- ai-new-tech 對應：optimistic-concurrency（agent 寫記憶檔時附版本 hash）、dreaming 與 producer 並行寫入時的版本檢查、km 用 raw sha256 判斷 note 是否過期（相當於 input version）

---
raw: raw/system-design/lost-update-lock-vs-version-check-single-pod-pattern.md
raw_sha256: cdd3efc8048d5c96b21c7524cf59f2e44278508e511f833c2de580cc32b00b46
source: system-design
title: Lost update：單 pod 下，為什麼 lock 和 version check 兩個都需要
generated: 2026-12-20
---
# Lost update：單 pod 下，為什麼 lock 和 version check 兩個都需要（note）

## 一句話
Lock 只管互斥（不同時做），version check 只管順序（舊的不能蓋新的）；單 pod 下要每家公司一把 lock，把「讀 version → 處理 → 寫入」包在 lock 裡，用 `event.version <= stored` 跳過過期與重送的 event。

## 主張
證據標記對照：原文是 2026-12-11 Claude Code session 的學習筆記。`[建議]` 標 {討論結論}（原文未寫明是使用者決定，故不標 {使用者決定}）；`[未查證]` 標 {我的判斷}；`[待決]` 標 {討論結論} 並寫「未定」；沒有標記的段落標 {討論結論}；公司 2330、version 1/2、程式碼是教學示意，標 {示意}。

### 一句話版本
- Lock 管「不要同時做」，version check 管「舊的不能蓋掉新的」，兩者是不同問題 {討論結論} (一句話版本)
- 只有 lock 時，同公司的 event 不會交錯，但晚到的舊 event 仍會蓋掉新結果 {討論結論} (一句話版本)
- 只有 version check 且檢查與寫入分開做時，中間有空檔，舊 event 仍可能蓋掉新結果 {討論結論} (一句話版本)
- 兩者一起用：lock 讓「檢查 → 處理 → 寫入」成為一個整體，version check 決定要不要寫 {討論結論} (一句話版本)

### Why：情境與問題
- 情境：event 帶公司編號；service 從 GCS 讀資料、打 LLM（約 20 秒）、把結果寫回 GCS；單一 pod 用 thread pool 或 asyncio，同公司的 A1（舊）與 A2（新）可能同時在處理 {討論結論} (Why)
- 症狀是 GCS 最後留下 A1 的舊結果，這叫 Lost update（一筆寫入被另一筆蓋掉、內容消失） {討論結論} (Why)
- Lost update 有兩種成因：交錯（同時讀、算、各自寫，後寫蓋先寫）與順序錯（A1 因 retry 晚到，在 A2 寫完後才寫） {討論結論} (Why)

### What：名詞
- Mutual exclusion（互斥）是同一時間只准一個人做，lock 做的就是這件事；Ordering（順序）是新資料不能被舊資料蓋掉，lock 管不到 {討論結論} (What)
- Version 表示 event 有多新，來自事件來源的遞增號碼或事件時間，不是 pod 收到它的時間 {討論結論} (What)
- TOCTOU（Time-Of-Check to Time-Of-Use）指檢查完到真正動手之間，別人可能已改了東西 {討論結論} (What)
- CAS（Compare-And-Swap）是寫入時才比較、條件成立才寫；GCS 的 `ifGenerationMatch` 屬於這一類 {討論結論} (What)

### How：四種做法對照
- 只有 lock：A1 晚到會蓋掉 A2（錯）；A1、A2 同時處理時會排隊不交錯（對） {討論結論} (How 四種做法對照)
- 只有 version check（檢查與寫入分開）：A1 晚到會看到已存的 v2 而跳過（對）；同時處理時兩者都先檢查通過，A2 寫 v2 後 A1 再寫 v1（錯，TOCTOU） {討論結論} (How 四種做法對照)
- lock + version check：兩種情況都對，排隊後面的人檢查時看得到前面的結果 {討論結論} (How 四種做法對照)
- 只有 CAS（寫入時帶條件、不用 lock）：兩種情況都對，但被拒那一方的 LLM 呼叫白做了 {討論結論} (How 四種做法對照)

### How：小例子 lock + version check
- 到達順序 A2、A1 時：A2 拿 2330 的 lock，已存 version 0、`2 > 0`，打 LLM、寫 v2、放 lock；A1 再拿 lock，已存 version 2、`1 <= 2`，直接跳過不打 LLM；GCS 留 A2 的結果 {示意} (How 小例子)
- 程式形狀：`with company_lock[cid]:` 內依序 `read_version(cid)` → `if event.version <= stored: return` → `call_llm(...)` → `write(cid, result, version=event.version)`；同公司一次只進一個，不同公司互不影響 {示意} (How 小例子)

### 決定與規則
- 單 pod：每家公司一把 lock，version check 放在 lock 裡面 {討論結論} (決定與規則)
- version 要來自事件來源（事件時間或序號），不要用 pod 收到的時間，因為亂序在到達 pod 之前就發生了 {討論結論} (決定與規則)
- 用 `<=` 判斷跳過，同一個 event 重送也會被擋住 {討論結論} (決定與規則)
- 多 pod 時 in-process lock 擋不住別的 pod，要把「檢查 + 寫入」交給儲存端（GCS generation precondition）；此時 lock 不再是正確性的必要條件，只用來避免白打 LLM {討論結論} (決定與規則)
- 未查證：`asyncio.Lock` 依等待順序放行（FIFO），`threading.Lock` 不保證順序；原文未查文件 {我的判斷} (決定與規則)
- 未查證：原文的程式碼是示意，沒有執行過 {我的判斷} (決定與規則)

### 容易搞錯
- 「一家公司一個 thread 或一把 lock 就沒問題」是誤解：它只擋交錯、不擋順序錯，A1 晚到仍會蓋掉 A2；修法是加 version check {討論結論} (容易搞錯)
- 「單 pod 就不會亂序」是誤解：亂序來自 queue 本身、retry、thread 搶 lock 的順序，與 pod 數量無關 {討論結論} (容易搞錯)
- 丟掉舊 event 只在結果是完整快照、且不依賴上一次結果時才成立；若 A2 的結果建立在 A1 之上，要保證順序、不能跳過 {討論結論} (容易搞錯)
- 若 pod 讀的是「當下」的資料來計算，event 時間不可靠，要比 input version {討論結論} (容易搞錯)
- 在 lock 裡打 LLM 會讓同公司的 event 等約 20 秒；不同公司仍平行，通常可接受 {討論結論} (容易搞錯)

### 待決與下一步
- 未定：目前的 event 是否有可靠的 version 欄位；沒有的話 version check 無法判斷誰比較新 {討論結論} (待決與下一步)
- 下一步：多 pod 下用 GCS generation precondition，讓「檢查 + 寫入」成為不可分割的動作 {討論結論} (待決與下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：versioned-write（多 pod 下比 input version、用 `ifGenerationMatch` 讓檢查與寫入原子化；原文 related 的 versioned-write-gcs-generation-precondition-pattern）、pessimistic-lock 與 optimistic-concurrency-x-pessimistic-lock（原文 related 的 pessimistic-lock-vs-occ-cas-comparison；lock vs CAS、重做 LLM 成本決定選擇）、optimistic-concurrency（寫入時附版本、不符就重讀）、partition-by-key（同公司交給同一執行者消除交錯，但仍要保留版本檢查）、seat-hold 與 worker-pool-claim（CAS 條件寫入）、idempotent-consumer（`<=` 擋住重送）、pubsub-delivery（at-least-once 重送造成晚到）、completion-marker、reliable-event-processing（topic）、single-writer
- ai-new-tech 概念：optimistic-concurrency（agent 寫記憶時附版本 hash 避免 last-write-wins）、dreaming 與 agent memory 的並行寫入（多個 analyzer 寫同一頁時的 lost update）、km-dreaming-design（analyzer worker pool 的寫入衝突）

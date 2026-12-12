---
source_project: system design & code style
source_file: claude/lost-update-lock-vs-version-check-single-pod-pattern.md
title: Lost update：單 pod 下，為什麼 lock 和 version check 兩個都需要
first_exported: 2026-12-13
updated: 2026-12-13
---
---
name: lost-update-lock-vs-version-check-single-pod-pattern
aliases: [Lost update, 舊資料蓋掉新資料, lock vs version check, 鎖與版本檢查, per-company lock, mutual exclusion vs ordering, stale overwrite]
date: 2026-12-11
sources: [Claude Code session https://claude.ai/code/session_01BNEgq8GUBhpzJdHvWP5zBF]
related: [[versioned-write-gcs-generation-precondition-pattern]], [[pessimistic-lock-vs-occ-cas-comparison]]
---

# Lost update：單 pod 下，為什麼 lock 和 version check 兩個都需要

## 一句話版本

- Lock 管「不要同時做」。Version check 管「舊的不能蓋掉新的」。這是兩件不同的事。
- 只有 lock：同公司的 event 不會交錯。但晚到的舊 event 仍會蓋掉新結果。
- 只有 version check，而且「檢查」和「寫入」分開做：中間有空檔。舊 event 仍可能蓋掉新結果。
- 兩個一起用：lock 讓「檢查 → 處理 → 寫入」變成一個整體。version check 決定要不要寫。

## 為什麼需要它（why）

情境：

- Service 收到 event。每個 event 帶一個公司編號。
- Service 從 GCS 讀資料，打 LLM（約 20 秒），把結果寫回 GCS。
- 同一家公司有兩個 event：A1（舊資料）、A2（新資料）。
- 只有一個 pod。用 thread pool 或 asyncio，A1 和 A2 都可能同時在處理。

問題：GCS 最後留下的是 A1 的舊結果。

這叫 Lost update（一筆寫入被另一筆蓋掉，內容消失）。原因有兩種：

- **交錯**：A1、A2 同時讀、同時算、各自寫。後寫的蓋掉先寫的。
- **順序錯**：A1 晚到（例如 retry），在 A2 寫完之後才寫。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Mutual exclusion（互斥） | 同一時間只准一個人做。Lock 做的就是這件事。 |
| Ordering（順序） | 新資料不能被舊資料蓋掉。Lock 管不到。 |
| Version | 這個 event 有多新。來自事件來源的遞增號碼或事件時間。不是 pod 收到它的時間。 |
| TOCTOU (Time-Of-Check to Time-Of-Use) | 檢查完到真正動手之間，別人可能已經改了東西。 |
| CAS (Compare-And-Swap) | 寫入時才比較，條件成立才寫。GCS 的 `ifGenerationMatch` 就是這一類。 |

## 怎麼運作（how）

### 四種做法對照

設定：A1 的 version = 1，A2 的 version = 2。

| 做法 | A1 晚到（A2 先寫完） | A1、A2 同時在處理 |
|---|---|---|
| 只有 lock | A1 蓋掉 A2。**錯** | 排隊，不交錯。對 |
| 只有 version check（檢查與寫入分開） | A1 看到已存的 v2，跳過。對 | A1、A2 都先檢查通過，A2 寫 v2，A1 再寫 v1。**錯**（TOCTOU） |
| lock + version check | A1 看到 v2，跳過。對 | 排隊，後面的人檢查時看得到前面的結果。對 |
| 只有 CAS（寫入時帶條件，不用 lock） | A1 被拒，重讀後跳過。對 | 後寫的被拒，重讀後判斷。對，但被拒那一方的 LLM 呼叫白做了 |

### 小例子：lock + version check

輸入：公司 2330 的 A1（version 1）和 A2（version 2）。到達順序是 A2、A1（A1 因為 retry 晚到）。

- Step 1：A2 拿到 2330 的 lock。GCS 上已存的 version 是 0。`2 > 0`，繼續。打 LLM，寫入 v2，放開 lock。
- Step 2：A1 拿到 2330 的 lock。GCS 上已存的 version 是 2。`1 <= 2`，直接跳過，不打 LLM。

輸出：GCS 上是 A2 的結果。

```python
with company_lock[cid]:                  # 同公司一次只進來一個；不同公司互不影響
    stored = read_version(cid)           # 讀 GCS 上現有結果的 version
    if event.version <= stored:
        return                           # 過期的 event，直接丟掉（也擋住重送）
    result = call_llm(...)
    write(cid, result, version=event.version)
```

## 決定與規則

- `[建議]` 單 pod：每家公司一個 lock。version check 放在 lock 裡面。
- `[建議]` version 要來自事件來源（事件時間或序號），不要用 pod 收到的時間。亂序在到達 pod 之前就發生了。
- `[建議]` 用 `<=` 判斷跳過，這樣同一個 event 重送也會被擋住。
- `[建議]` 多 pod 時，in-process lock 擋不住別的 pod。把「檢查 + 寫入」交給儲存端做（GCS generation precondition）。這時 lock 不再是正確性的必要條件，只是避免白打 LLM。細節見 [[versioned-write-gcs-generation-precondition-pattern]]。
- `[未查證]` `asyncio.Lock` 依等待順序放行（FIFO）。`threading.Lock` 不保證順序。這次沒有查文件。
- `[未查證]` 上面的程式碼是示意，這次沒有執行過。

## 容易搞錯

- 「一家公司一個 thread（或一個 lock）就不會有問題」
  - 症狀：A1 晚到，還是蓋掉 A2。
  - 原因：它只擋「交錯」，沒擋「順序錯」。
  - 修法：加 version check。
- 「單 pod 就不會亂序」
  - 原因：亂序來自 queue 本來就亂、retry、thread 搶 lock 的順序。這些跟 pod 數量無關。
- 「丟掉舊 event 一定對」
  - 只在結果是完整快照、而且不依賴上一次的結果時才成立。
  - 如果 A2 的結果要建立在 A1 的結果上，要保證順序，不能跳過。
- 「結果只依賴 event 內容，所以比 event 時間就夠」
  - 如果 pod 是讀「當下」的資料來算，event 時間不可靠，要比 input version。見 [[versioned-write-gcs-generation-precondition-pattern]]。
- 在 lock 裡打 LLM：同公司的 event 要等約 20 秒。不同公司仍然平行，通常可以接受。

## 待決與下一步

- `[待決]` 目前的 event 有沒有可靠的 version 欄位？沒有的話，version check 無法判斷誰比較新。
- 下一步：多 pod 下，用 GCS 的 generation precondition，讓「檢查 + 寫入」變成一個不可分割的動作。

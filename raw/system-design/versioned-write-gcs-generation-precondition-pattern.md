---
source_project: system design & code style
source_file: claude/versioned-write-gcs-generation-precondition-pattern.md
title: 版本檢查鎖 + 原子寫入：兩個 pod 寫同一個 GCS parquet，如何避免舊結果蓋掉新結果
first_exported: 2026-12-06
updated: 2026-12-06
---
# 版本檢查鎖 + 原子寫入：兩個 pod 寫同一個 GCS parquet，如何避免舊結果蓋掉新結果

> 學習筆記（2026-11-30）。主題：Pub/Sub event 同時進兩個 pod，處理後各寫一個 item 的 parquet 到 GCS。慢的 pod 可能最後才寫，把新結果蓋掉。
> 相關筆記：`pessimistic-lock-vs-occ-cas-comparison`（OCC / CAS 概念）、`webhook-idempotent-worker-outbox-pattern`（冪等消費）。

## 1. 一句話版本

- 這個「鎖」不是真的鎖。它是**版本檢查**：寫入前比較版本，我不比較新就不寫。
- 「檢查」和「寫入」必須是**同一個原子動作**。分成兩步，中間會有空檔。
- GCS 的做法：寫入時帶 `ifGenerationMatch`。條件不成立，GCS 回 412 拒絕。

## 2. 名詞

| 名詞 | 白話 |
|---|---|
| TOCTOU (Time-Of-Check to Time-Of-Use) | 檢查完到真正動手之間，別人可能已經改了東西。 |
| Optimistic Concurrency Control (OCC) | 先做，寫入時才檢查有沒有人先改過。 |
| `generation` | GCS object 目前的版本號。每次寫入都會變。 |
| `ifGenerationMatch` | 「現在還是這個 generation，才准寫」。`0` 代表「必須還不存在」。 |
| 412 Precondition Failed | 條件不成立，GCS 拒絕寫入。 |
| Input version | 這份 result 是用哪一版輸入資料算出來的。 |
| Idempotent（冪等） | 同一個動作做一次或多次，最後結果一樣。 |

## 3. 問題

兩個 pod 處理同一個 item 的兩個 event。Pod A 慢，Pod B 快。B 先寫，A 後寫，A 把 B 蓋掉。

### 為什麼「先檢查，再寫入」還是會出事

- Step 1：Pod A 檢查。檔案還不存在，通過。
- Step 2：Pod B 檢查。檔案還不存在，通過。
- Step 3：Pod B 寫入 result B。
- Step 4：Pod A 寫入 result A，直接覆蓋。

這個流程沒有鎖住任何東西。空檔縮小了，但沒有消失。

## 4. 解法：版本檢查 + 有條件寫入

### 流程

- Step 1：讀 object 現況，取得 `generation` 和 metadata 裡的 `version`。檔案不存在時，`generation` 用 `0`。
- Step 2：比較版本。現有 `version >= 我的 version`，回傳 skip，不寫。
- Step 3：用 `if_generation_match=<Step 1 的 generation>` 寫入，同時把我的 `version` 寫進 metadata。
- Step 4：被拒絕 (412) 代表有人搶先。回 Step 1 重讀，最多重試幾次。重試用完仍失敗，nack，讓 Pub/Sub 重送。

### 程式（已用假的 bucket 模擬驗證）

```python
from google.api_core.exceptions import PreconditionFailed

def save(bucket, item_id, data, version, retries=3):
    name = f"items/{item_id}.parquet"
    for _ in range(retries):
        blob = bucket.get_blob(name)                       # Step 1: 讀現況
        gen = blob.generation if blob else 0               # 0 = 「必須還不存在」
        current = int((blob.metadata or {}).get("version", 0)) if blob else 0
        if blob and current >= version:
            return "skip_stale"                            # Step 2: 我不比較新，不寫
        new = bucket.blob(name)
        new.metadata = {"version": str(version)}
        try:
            new.upload_from_string(data, if_generation_match=gen)   # Step 3: 有條件寫入
            return "written"
        except PreconditionFailed:
            continue                                       # 被搶先了，回 Step 1 重讀
    return "give_up"                                       # 呼叫端 nack
```

### 驗證結果（A 的 version = 1，B 的 version = 2）

| 情境 | 過程 | 結果 |
|---|---|---|
| 正常順序 | A 寫，B 寫 | 檔案是 B |
| 反序 | B 寫，A 被 skip | 檔案是 B |
| B 插隊 | A 讀完，B 先寫完；A 寫入被 412，重讀後 skip | 檔案是 B |
| A 插隊 | B 讀完，A 先寫完；B 寫入被 412，重讀後寫入成功 | 檔案是 B |
| 重送 | 同一個 event 送兩次；第二次 skip | 檔案是 B |
| 沒有原子檢查的版本 | B 先寫完，A 檢查早已通過，無條件寫入 | 檔案變成 A（舊結果蓋新結果） |

## 5. 比較什麼版本

### event 時間不一定夠

如果 result 只依賴 event 內容，可以比 event 時間。

如果 pod 收到 event 後，是去讀「當下」的資料來算，event 時間就不可靠。

- Step 1：event B（時間 200）先到。Pod B 在 t=120 讀到 X=v1，開始慢慢算。
- Step 2：event A（時間 100）的更新生效，X 變成 v2。
- Step 3：Pod A 讀到 X=v2，先算完並寫入。
- Step 4：Pod B 算完，要寫入「用 v1 算的」結果。event 時間檢查：`100 < 200`，通過，舊結果蓋掉新結果。

### 解法：比 input version

| 方法 | 做法 | 條件 |
|---|---|---|
| A. 固定輸入 | event 帶版本號，pod 讀「該版本的資料」 | 資料來源能讀歷史版本（例如 Delta time travel） |
| B. 記錄輸入版本 | 寫入時把 `input_version` 放進 metadata，比它而不是 event 時間 | 資料來源有版本號、更新時間或 hash |

兩個都沒有：先在資料來源加版本欄位。沒有版本，就無法判斷誰比較新。

時間戳要注意 clock skew（機器時鐘有誤差）。能用遞增的版本號，就不要用時鐘時間。

## 6. 冪等

- Pub/Sub 是 at-least-once。同一個 event 可能被送兩次，例如處理超過 ack deadline。
- 比較用 `>=`，不是 `>`。重送的 event 版本相同，會被跳過。
- 結果只依賴固定輸入時，重做一次結果一樣（天然冪等）。
- 結果依賴「當下資料」時，目標改成**收斂**：最後留下的是用最新資料算的那一份。
- 寄信、扣款這類無法設計成「設定」的動作，要另外記錄已處理的 event ID，且記錄要用原子動作（主鍵衝突，或 `ifGenerationMatch=0`）。

## 7. 設計原因

| 設計 | 原因 |
|---|---|
| 版本放在 object metadata | 檢查時只讀 metadata，不用下載 parquet。 |
| metadata 與資料同一次上傳 | 版本和內容一起生效，不會出現「內容新、版本舊」。 |
| 用 `generation` 當寫入條件 | 檢查和寫入由 GCS 一次完成，沒有空檔。 |
| 被拒絕後重讀再試 | 搶先的人可能版本更舊，重讀才知道要不要寫。 |
| 重試有上限 | 避免無限迴圈。上限用完交給 Pub/Sub 重送。 |
| 比 `>=` | 同時處理重複 event。 |

## 8. 限制

- `ifGenerationMatch` 只保證**單一 object** 的原子性。一個 item 一個 object，剛好夠用。
- 如果同一次動作要同時更新多個 object（例如 parquet 加一個 pointer 檔），GCS 沒有跨 object 的 transaction。這種情況要改用 Postgres transaction，或用 Release / Pointer 模式。
- 這個流程假設 result 是 item 的完整快照。如果兩個 event 各改一部分欄位，丟掉舊的會遺失資料，要改成讀最新版本再合併 (read-modify-write)。
- 真正的 lock 加 lease（過期時間）擋不住慢的 pod：鎖過期後，慢的 pod 仍可能寫入。最後一道檢查要放在儲存端。

## 9. 下一步

**Fencing token**：lock 過期後，慢的 pod 為什麼還是會寫錯，以及怎麼用遞增的號碼讓儲存端擋住它。這份筆記裡的 `generation` 和 `version`，就是同一個想法。

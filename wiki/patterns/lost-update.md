---
id: lost-update
title: Lost update：lock 管互斥、version 管順序（Lost update）
type: pattern
summary: Lock 只管不同時做，version check 只管舊的不能蓋新的；單 pod 時每個 key 一把 lock，把「讀 version → 處理 → 寫入」包在 lock 裡；多 pod 時把檢查與寫入交給儲存端
domains: [system-design]
sources: [raw/system-design/lost-update-lock-vs-version-check-single-pod-pattern.md#一句話版本, raw/system-design/lost-update-lock-vs-version-check-single-pod-pattern.md#為什麼需要它（why）, raw/system-design/lost-update-lock-vs-version-check-single-pod-pattern.md#怎麼運作（how）, raw/system-design/lost-update-lock-vs-version-check-single-pod-pattern.md#決定與規則, raw/system-design/lost-update-lock-vs-version-check-single-pod-pattern.md#容易搞錯]
evidence: [討論結論, 我的判斷, 示意]
related: [versioned-write, pessimistic-lock, partition-by-key, asyncio-vs-threads]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# Lost update：lock 管互斥、version 管順序（Lost update）

> Lock 只管不同時做，version check 只管舊的不能蓋新的；單 pod 時每個 key 一把 lock，把「讀 version → 處理 → 寫入」包在 lock 裡；多 pod 時把檢查與寫入交給儲存端

## 重點
- Lost update 有兩種成因：交錯（同時讀、算、各自寫，後寫蓋先寫）與順序錯（A1 因 retry 晚到，在 A2 寫完後才寫）{討論結論}
- Lock 管 mutual exclusion（同一時間只一個人做），管不到 ordering；只有 lock 時晚到的舊 event 仍會蓋掉新結果 {討論結論}
- 只有 version check 且檢查與寫入分開時，中間有空檔（TOCTOU），兩個都先通過檢查 {討論結論}
- 單 pod：每家公司（每個 key）一把 lock，version check 放在 lock 裡面；用 `event.version <= stored` 跳過過期與重送的 event {討論結論}
- Version 要來自事件來源（遞增序號或事件時間），不是 pod 收到的時間，因為亂序在到達 pod 之前就發生了 {討論結論}

## 細節
| 做法 | A1 晚到 | A1、A2 同時 |
| --- | --- | --- |
| 只有 lock | 錯（蓋掉 A2） | 對 |
| 只有 version check（分開做） | 對 | 錯 |
| lock + version check | 對 | 對 |
| 只有 CAS（寫入時帶條件） | 對 | 對，但被拒那一方的 LLM 呼叫白做 |

- 程式形狀：`with company_lock[cid]:` → `read_version(cid)` → `if event.version <= stored: return` → `call_llm(...)` → `write(..., version=event.version)` {示意}
- 誤解：「一家公司一個 thread 就沒問題」只擋交錯不擋順序錯；「單 pod 就不會亂序」也錯，亂序來自 queue、retry、thread 搶 lock 的順序 {討論結論}
- 丟掉舊 event 只在結果是完整快照、不依賴上一次結果時才成立；結果建立在前一次之上時要保證順序 {討論結論}
- 在 lock 裡打 LLM 會讓同公司的 event 等約 20 秒；不同公司仍平行，通常可接受 {討論結論}
- 未查證：`asyncio.Lock` 依等待順序放行，`threading.Lock` 不保證順序；原文的程式沒執行過 {我的判斷}

## 在設計中怎麼用
- 單 pod、同 key 要依序：per-key lock + version check（[[asyncio-vs-threads]] 的 thread pool 加 per-company lock）。
- 多 pod：in-process lock 擋不住別的 pod，改用儲存端條件寫入（[[versioned-write]]）；此時 lock 不再是正確性的必要條件 {討論結論}
- 或從源頭讓同一個 key 只進一個 worker（[[partition-by-key]]）{我的判斷}
- 前提：event 要有可靠的 version 欄位；沒有就先在來源加 {討論結論}

## 相關
- [[versioned-write]]：多 pod 版本，GCS generation 條件寫入
- [[pessimistic-lock]]：lock 的一般取捨
- [[partition-by-key]]：讓同 key 不會同時被處理
- [[asyncio-vs-threads]]：單 pod 內怎麼並行

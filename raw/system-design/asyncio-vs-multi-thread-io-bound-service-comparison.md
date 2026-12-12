---
source_project: system design & code style
source_file: claude/asyncio-vs-multi-thread-io-bound-service-comparison.md
title: asyncio vs multi-thread：一個「等 I/O」的 service 怎麼選
first_exported: 2026-12-13
updated: 2026-12-13
---
---
name: asyncio-vs-multi-thread-io-bound-service-comparison
aliases: [asyncio vs thread, asyncio vs multi-thread, ThreadPoolExecutor vs asyncio, I/O bound concurrency, 非同步 vs 多執行緒, event loop vs thread pool]
date: 2026-12-11
sources: [Claude Code session https://claude.ai/code/session_01BNEgq8GUBhpzJdHvWP5zBF]
related: [[lost-update-lock-vs-version-check-single-pod-pattern]], [[case-study-3c-recycling-service-sequential-vs-worker-pool]]
---

# asyncio vs multi-thread：一個「等 I/O」的 service 怎麼選

## 一句話版本

- 兩者做的是同一件事：一個工作在等的時候，讓別的工作先跑。
- 差別在兩點：誰負責切換，以及「一個等待中的工作」要花多少 memory。
- 同時處理的 event 在幾十個以內：差異小。thread pool 比較簡單。
- 同時等待的工作到數百個以上，或要串流、統一 timeout：asyncio 比較合適。
- 瓶頸是 CPU 計算：兩個都不適合，用 multi-process。

## 為什麼需要它（why）

情境：

- Service 收到 event（帶公司編號）。
- Step 1：從 GCS 讀資料，約 0.2 秒。
- Step 2：打 LLM API，約 20 秒。
- Step 3：把結果寫回 GCS，約 0.2 秒。

一個 event 大部分時間在等。CPU 是閒的。如果一次只做一個 event，3 個 event 要約 60 秒。並行處理後，3 個 event 約 20 秒。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| I/O-bound | 時間花在等網路或磁碟，不是花在計算。 |
| Concurrency（並行處理） | 多個工作交錯進行。一個在等，另一個就跑。 |
| Thread pool | 一組固定數量的 thread。工作來了就分給閒的 thread。 |
| Event loop（事件迴圈） | asyncio 裡的排程員。它在同一個 thread 上輪流跑各個 task。 |
| `await` | task 說「我要等了，先讓別人跑」的地方。只有在這裡才會切換。 |
| GIL (Global Interpreter Lock) | Python 的限制：一次只有一個 thread 能跑 Python 程式碼。等 I/O 時會放開。 |
| Semaphore（計數閘門） | 限制同時只能有 N 個工作進來。用來擋 LLM 的 rate limit。 |
| `ContextVar` | 跟著 asyncio task 走的變數。每個 task 看到自己的值。 |

## 怎麼運作（how）

兩種做法，同一個例子：3 個 event 同時進來，每個等 LLM 20 秒。

**Multi-thread**

- Step 1：thread pool 把 3 個 event 分給 3 個 thread。
- Step 2：每個 thread 卡在 LLM 的 call 上。OS（作業系統）決定何時切換。
- Step 3：回應回來，該 thread 繼續往下做。

**asyncio**

- Step 1：3 個 task 在同一個 thread 上開始。
- Step 2：每個 task 跑到 `await`，交出控制權。event loop 去跑別的 task。
- Step 3：回應回來，event loop 回到該 task 繼續。

輸出：兩種做法都約 20 秒做完，不是 60 秒。

### 比較

| 項目 | multi-thread | asyncio |
|---|---|---|
| 一個等待中的工作的成本 | 大（要有自己的 stack） | 小（只是一個物件） |
| 同時等 30 個 | 沒問題 | 沒問題 |
| 同時等 1000 個 | 吃力 | 輕鬆 |
| 切換時機 | 隨時，由 OS 決定 | 只在 `await` |
| 共用變數 | 要加 lock | 兩個 `await` 之間不會被打斷，較安全 |
| 同步 library（例如常見的 GCS client） | 直接用 | 要用 `asyncio.to_thread` 包起來，或換 async 版 |
| 一個工作卡住 | 其他 thread 照跑 | 整個 event loop 被卡住 |
| 程式碼 | 一般寫法 | 到處要 `async/await` |
| timeout、取消 | 較麻煩 | 較順手 |
| 依公司分開 log | thread 名稱設成公司編號，格式放 `%(threadName)s` | 用 `ContextVar` 存公司編號，再用 logging filter 加到每行 |

### 怎麼選

| 情況 | 適合 |
|---|---|
| 用的 library 是同步的 | thread |
| 想要簡單的程式碼 | thread |
| 同時等待的工作有數百到數千個 | asyncio |
| 串流回應、長連線 | asyncio |
| 要統一 timeout 和取消 | asyncio |
| 瓶頸是 CPU 計算 | multi-process |

## 決定與規則

- `[建議]` 這個 service（event → GCS → LLM → GCS）：先用 `ThreadPoolExecutor` 加 per-company lock。理由：同時處理的 event 數量通常被 LLM rate limit 限制住，並行數在幾十個以內，asyncio 省 memory 的優勢用不到。GCS client 是同步的，thread 直接用。
- `[建議]` 並行數明顯變大時，再改 asyncio。
- `[建議]` 不管選哪一個，都要加 Semaphore，把同時打 LLM 的數量限制在 rate limit 以內。
- `[建議]` 同公司的 event 要依序處理：用 per-company lock 或 queue，不需要「一家公司一個 thread」。公司多時，那樣會有很多閒置的 thread。
- `[未查證]` 「thread 的 stack 成本比 asyncio task 大很多」只是通則，沒有量過。
- `[未查證]` 「常見的 GCS client 是同步的」沒有查文件。
- `[未查證]` GIL 在等 I/O 時會放開，所以 thread 對 I/O-bound 有效。沒有查文件。

## 容易搞錯

- 「asyncio 比較省 CPU」
  - 原因：等待中的 thread 幾乎不用 CPU。
  - 修正：差別主要在 memory，也就是一個等待中的工作的成本。
- 「GCS 很快，所以 asyncio 在 GCS 上沒用」
  - 原因：GCS 也在等，只是等得短。
  - 修正：真正的原因是 GCS client 是同步的。放進 asyncio 要包起來，否則會卡住 event loop。
- 「只有 thread 才能分公司 log」
  - 修正：asyncio 用 `ContextVar` 加 logging filter 也能做到。thread 只是不用多設定。
- 「在 `async` 函式裡直接呼叫同步函式」
  - 症狀：所有 task 都停住。
  - 原因：同步呼叫沒有 `await`，event loop 拿不回控制權。
  - 修正：用 `asyncio.to_thread` 包起來，或換 async 版的 library。
- 「thread 或 asyncio 能防止舊資料蓋掉新資料」
  - 修正：兩者都不能。這是 lock 加 version check 的問題。見 [[lost-update-lock-vs-version-check-single-pod-pattern]]。

## 待決與下一步

- `[待決]` 這個 service 實際上同時會有多少個 event？LLM 的 rate limit 是多少？這兩個數字決定要不要用 asyncio。
- 下一步：asyncio 裡「同步呼叫卡住 event loop」，以及 `asyncio.to_thread` 的用法。這決定同步的 GCS client 怎麼放進 asyncio。

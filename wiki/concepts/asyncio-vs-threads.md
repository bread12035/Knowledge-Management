---
id: asyncio-vs-threads
title: I/O-bound 服務用 asyncio 還是 thread pool（asyncio vs threads）
type: concept
summary: 兩者都是一個工作等 I/O 時讓別的先跑，差別在誰負責切換與每個等待中工作的 memory；並行數幾十個以內用 thread pool，數百以上、串流或統一 timeout 用 asyncio，CPU-bound 用 multi-process
domains: [system-design]
sources: [raw/system-design/asyncio-vs-multi-thread-io-bound-service-comparison.md#一句話版本, raw/system-design/asyncio-vs-multi-thread-io-bound-service-comparison.md#它是什麼（what）, raw/system-design/asyncio-vs-multi-thread-io-bound-service-comparison.md#怎麼運作（how）, raw/system-design/asyncio-vs-multi-thread-io-bound-service-comparison.md#決定與規則, raw/system-design/asyncio-vs-multi-thread-io-bound-service-comparison.md#容易搞錯]
evidence: [討論結論, 我的判斷, 示意]
related: [lost-update, build-vs-buy]
status: active
created: 2026-12-20
last_dreamed: 2026-12-20
review_count: 0
next_review: 2026-12-27
---
# I/O-bound 服務用 asyncio 還是 thread pool（asyncio vs threads）

> 兩者都是一個工作等 I/O 時讓別的先跑，差別在誰負責切換與每個等待中工作的 memory；並行數幾十個以內用 thread pool，數百以上、串流或統一 timeout 用 asyncio，CPU-bound 用 multi-process

## 重點
- 情境：event → 讀 GCS 約 0.2 秒 → 打 LLM 約 20 秒 → 寫回 GCS；大部分時間在等，CPU 閒著；3 個 event 依序做約 60 秒、並行約 20 秒 {討論結論}{示意}
- Multi-thread 由 OS 決定何時切換；asyncio 的 event loop 在同一個 thread 上，只在 `await` 處切換 {討論結論}
- 等待中的 thread 有自己的 stack，asyncio task 只是一個物件；同時等 30 個兩者都沒問題，同時等 1000 個 thread 吃力（成本差異是通則，沒量過）{討論結論}{我的判斷}
- asyncio 不是比較省 CPU：等待中的 thread 幾乎不用 CPU，差別主要在 memory {討論結論}
- 瓶頸是 CPU 計算時兩者都不適合，用 multi-process {討論結論}

## 細節
| | thread pool | asyncio |
| --- | --- | --- |
| 共用變數 | 隨時可能被切換，要加 lock | 兩個 `await` 之間不會被打斷 |
| 同步 library（常見 GCS client） | 直接用 | 要 `asyncio.to_thread` 或換 async 版 |
| 一個工作卡住 | 其他 thread 照跑 | 整個 event loop 被卡住 |
| timeout 與取消 | 較麻煩 | 較順手 |
| 依公司分開 log | thread 名稱設成公司編號、格式放 `%(threadName)s` | `ContextVar` |

- GIL 讓一次只有一個 thread 跑 Python，但等 I/O 時會放開（原文未查證）{我的判斷}

## 在設計中怎麼用
- 這類 service 先用 `ThreadPoolExecutor` 加 per-company lock：並行數通常被 LLM rate limit 限在幾十個以內，用不到 asyncio 的 memory 優勢，而且 GCS client 是同步的 {討論結論}
- 並行數明顯變大、要串流或長連線時再改 asyncio {討論結論}
- 不論哪一個都加 Semaphore，把同時打 LLM 的數量限在 rate limit 內 {討論結論}
- 同公司要依序時用 per-company lock 或 queue，不需要「一家公司一個 thread」；lock 只管互斥，順序還要 version check（[[lost-update]]）{討論結論}

## 相關
- [[lost-update]]：同一個 key 的互斥與順序
- [[build-vs-buy]]：要重試與監控時改用 Celery、Dramatiq

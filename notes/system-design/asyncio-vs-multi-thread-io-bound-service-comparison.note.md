---
raw: raw/system-design/asyncio-vs-multi-thread-io-bound-service-comparison.md
raw_sha256: 0d01b99c8d13d3ac3a98e3694696882b6c17861f92e2ba88d4b5e5f4b497b41b
source: system-design
title: asyncio vs multi-thread：一個「等 I/O」的 service 怎麼選
generated: 2026-12-20
---
# asyncio vs multi-thread：一個「等 I/O」的 service 怎麼選（note）

## 一句話
asyncio 與 thread pool 都是在一個工作等 I/O 時讓別的工作先跑，差別在誰負責切換與每個等待中工作的 memory 成本；並行數在幾十個以內用 thread pool，數百個以上、串流或統一 timeout 用 asyncio，CPU-bound 用 multi-process。

## 主張
證據標記對照：原文是 2026-12-11 Claude Code session 的學習筆記。原文的 `[建議]` 標為 {討論結論}；`[未查證]` 標為 {我的判斷}；`[待決]` 寫成「未定」並標 {討論結論}；其餘沒有標記的內容標 {討論結論}。GCS 0.2 秒、LLM 20 秒、3 個 event 等數字是情境示意。原文沒有寫明是使用者決定，故不標 {使用者決定}。

### 一句話版本
- asyncio 與 multi-thread 做的是同一件事：一個工作在等的時候，讓別的工作先跑 {討論結論} (一句話版本)
- 兩者的差別在誰負責切換，以及一個等待中的工作要花多少 memory {討論結論} (一句話版本)
- 同時處理的 event 在幾十個以內時差異小，thread pool 比較簡單 {討論結論} (一句話版本)
- 同時等待的工作到數百個以上，或需要串流、統一 timeout 時，asyncio 比較合適 {討論結論} (一句話版本)
- 瓶頸是 CPU 計算時兩者都不適合，應該用 multi-process {討論結論} (一句話版本)

### Why：情境
- 情境 service 收到帶公司編號的 event 後：從 GCS 讀資料約 0.2 秒 → 打 LLM API 約 20 秒 → 結果寫回 GCS 約 0.2 秒 {示意} (Why)
- 這種 service 大部分時間在等，CPU 是閒的；一次做一個 event 時 3 個要約 60 秒，並行處理約 20 秒 {示意} (Why)

### What：名詞
- I/O-bound 指時間花在等網路或磁碟而不是計算 {討論結論} (What)
- asyncio 的 event loop 在同一個 thread 上輪流跑各個 task，只在 `await` 處切換 {討論結論} (What)
- GIL 讓一次只有一個 thread 能跑 Python 程式碼，但等 I/O 時會放開 {我的判斷} (What；原文 `[未查證]`)
- Semaphore 限制同時進入的工作數為 N，用來擋 LLM 的 rate limit {討論結論} (What)
- `ContextVar` 是跟著 asyncio task 走的變數，每個 task 看到自己的值 {討論結論} (What)

### How：運作與比較
- Multi-thread 由 OS 決定何時切換，每個 thread 卡在自己的 LLM call 上；asyncio 由 task 在 `await` 交出控制權給 event loop {討論結論} (How)
- 3 個 event 各等 LLM 20 秒時，兩種做法都約 20 秒做完 {示意} (How)
- 一個等待中的工作：thread 要有自己的 stack，成本大；asyncio task 只是一個物件，成本小 {討論結論} (How 比較)
- 同時等 30 個兩者都沒問題；同時等 1000 個時 thread 吃力、asyncio 輕鬆 {討論結論} (How 比較)
- thread 隨時可能被切換，共用變數要加 lock；asyncio 在兩個 `await` 之間不會被打斷，較安全 {討論結論} (How 比較)
- 同步 library（例如常見的 GCS client）thread 可直接用；asyncio 要用 `asyncio.to_thread` 包起來或換 async 版 {討論結論} (How 比較)
- 一個工作卡住時其他 thread 照跑；asyncio 則整個 event loop 被卡住 {討論結論} (How 比較)
- asyncio 程式碼到處要 `async/await`，但 timeout 與取消較順手；thread 是一般寫法，timeout 與取消較麻煩 {討論結論} (How 比較)
- 依公司分開 log：thread 把 thread 名稱設成公司編號並在格式放 `%(threadName)s`；asyncio 用 `ContextVar` 存公司編號，再用 logging filter 加到每行 {討論結論} (How 比較)
- 選擇規則：同步 library 或想要簡單程式碼 → thread；數百到數千個同時等待、串流回應與長連線、統一 timeout 與取消 → asyncio；CPU 瓶頸 → multi-process {討論結論} (How 怎麼選)

### 決定與規則
- 這個 service（event → GCS → LLM → GCS）建議先用 `ThreadPoolExecutor` 加 per-company lock {討論結論} (決定與規則；原文 `[建議]`)
- 理由：並行數通常被 LLM rate limit 限制在幾十個以內，用不到 asyncio 省 memory 的優勢，且 GCS client 是同步的、thread 可直接用 {討論結論} (決定與規則；原文 `[建議]`)
- 並行數明顯變大時再改 asyncio {討論結論} (決定與規則；原文 `[建議]`)
- 不論選哪一個都要加 Semaphore，把同時打 LLM 的數量限制在 rate limit 以內 {討論結論} (決定與規則；原文 `[建議]`)
- 同公司的 event 要依序處理時用 per-company lock 或 queue，不需要「一家公司一個 thread」，公司多時那樣會有很多閒置 thread {討論結論} (決定與規則；原文 `[建議]`)
- 「thread 的 stack 成本比 asyncio task 大很多」只是通則，沒有量過 {我的判斷} (決定與規則；原文 `[未查證]`)
- 「常見的 GCS client 是同步的」沒有查文件 {我的判斷} (決定與規則；原文 `[未查證]`)

### 容易搞錯
- asyncio 不是比較省 CPU：等待中的 thread 幾乎不用 CPU，差別主要在每個等待中工作的 memory {討論結論} (容易搞錯)
- GCS 也在等、只是等得短；asyncio 在 GCS 上的問題是 GCS client 是同步的，放進 asyncio 不包起來會卡住 event loop {討論結論} (容易搞錯)
- 不是只有 thread 才能分公司 log；asyncio 用 `ContextVar` 加 logging filter 也做得到，thread 只是不用多設定 {討論結論} (容易搞錯)
- 在 `async` 函式裡直接呼叫同步函式會讓所有 task 停住，因為沒有 `await`、event loop 拿不回控制權；修正是 `asyncio.to_thread` 或換 async library {討論結論} (容易搞錯)
- thread 與 asyncio 都不能防止舊資料蓋掉新資料，那是 lock 加 version check 的問題 {討論結論} (容易搞錯)

### 待決與下一步
- 未定：這個 service 實際同時有多少個 event、LLM rate limit 是多少；這兩個數字決定要不要用 asyncio {討論結論} (待決)
- 下一步：釐清 asyncio 中同步呼叫卡住 event loop 的問題與 `asyncio.to_thread` 用法，決定同步 GCS client 怎麼放進 asyncio {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：worker-pool-claim（sequential / partition / worker pool 誰推進狀態；本篇 thread pool 是同一 process 內的並行）、partition-by-key（同公司依序處理，per-company lock 或 queue 而非一家一 thread）、pessimistic-lock（per-company lock、共用變數加 lock）、versioned-write 與 optimistic-concurrency（「舊資料蓋掉新資料」要靠 lock 加 version check）、earnings-gcp-onprem-handover（GCP 上 event → GCS → LLM → GCS 的處理流程）、build-vs-buy（先用標準函式庫 `ThreadPoolExecutor`）、reliable-event-processing（topic）
- system-design raw：lost-update-lock-vs-version-check-single-pod-pattern、case-study-3c-recycling-service-sequential-vs-worker-pool
- ai-new-tech 概念：LLM API rate limit 與並行呼叫的 Semaphore 控制、agent-orchestration-patterns（多個 subagent 並行跑時的 fan-out 與並行上限）、km-dreaming-design（analyzer 做成 worker pool）

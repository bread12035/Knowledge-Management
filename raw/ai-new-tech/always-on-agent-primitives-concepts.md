---
source_project: AI new tech & studies
source_file: claude/always-on-agent-primitives-concepts.md
title: Always-on agent 的五個零件與 task + threads 設計
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: always-on-agent-primitives-concepts
aliases: [always-on agents, 全天候 agent, 常駐 agent, building always-on agents, 五個零件, five primitives, event inbox timers memory permissions outbox, task + threads, task-thread 設計, Duet task, Dream 對照]
date: 2026-12-18
updated: [2026-12-18 補充 task + threads 設計、好處與缺點、與 Dream 的對照]
sources: [對話「Building always-on agents 總結」, 2026-12-18, 對話「Duet 與 Projects 改成 task + threads 的好處」, 2026-12-18]
related: [[Anthropic Agent Memory 整理指南]], [[dream-knowledge-pipeline-pattern]]
---

# Always-on agent 的五個零件與 task + threads 設計

來源文章：[Building always-on agents](https://claude.com/blog/building-always-on-agents)（Anthropic，William Hu，2026-11-13）。

## 一句話版本

Always-on agent 不是一直在跑。它大部分時間在睡覺，被事件叫醒，做一次短的 run，存好狀態，再睡覺。外圍由五個零件控制這個循環。[已查證]

## 為什麼需要它（why）

多數 agent 只在使用者傳訊息時才動。Always-on agent 要回答三個問題：

- 它何時醒來？
- 兩次執行之間，它留下什麼？
- 結果怎麼送到使用者手上？

底層的 agent loop 和一般 agent 相同。差別在外圍架構。[已查證]

## 它是什麼（what）

- **Run**：一次短的執行。收到一個事件，做事，存狀態，結束。
- **Session**：一次 run 裡的訊息與工具呼叫紀錄。

| 零件 | 白話 | 一句重點 |
|---|---|---|
| Event inbox（事件收件匣） | 所有事件先排隊的地方 | 事件先進 durable store（通常是資料表），不直接呼叫 agent |
| Timers（計時器） | 讓 agent 主動 | follow-up 是自己設的期限，schedule 是重複任務 |
| Memory（記憶） | run 之間的連續性 | 放在獨立的 durable store，只存查不到的東西 |
| Permissions（權限） | 沒人看時的安全閘 | 每個 tool call：放行、擋下，或等人批准 |
| Outbox（寄件匣） | 把結果送給使用者 | 一次 run 可以送訊息、什麼都不送，或延後等輸入 |

這五項都是 [已查證]，來自上面那篇文章。

## 怎麼運作（how）

Step 1 → Step 6，用 GitHub 新 issue 當例子：

- Step 1：webhook 把「新 issue」寫進 Event inbox。
- Step 2：Worker 取出事件，開始 run，先讀 Memory。
- Step 3：Agent 在 session 裡工作。每個 tool call 經過 Permissions。
- Step 4：Agent 設 follow-up 計時器「兩天後再看」，把進度寫進 Memory，run 結束。
- Step 5：Outbox 送出訊息給使用者。
- Step 6：兩天後，scheduler 把「到期」推進 inbox，新的 run 醒來。

使用者的回覆會變成新的 inbox 事件。Run 也能再設新計時器。所以循環不會斷。[已查證]

### Event inbox 的規則 [已查證]

- 同一個 inbox 同時只讓一個 worker 工作。
- 用來源 ID 去重。
- 把多則快速訊息合併成一次 run。
- 一開始每個使用者一個 inbox。
- Handler 快速回應，較深的檢查（例如 prompt injection）放在 run 裡做。

### Timers [已查證]

- Timers 放在自己的 store，和 inbox 分開。
- Scheduler 是程式，不是 LLM。它輪詢到期的計時器，再把事件推進 inbox。計時器不直接啟動 run。

### Memory [已查證]

四種內容：

1. User instructions：每次 run 都載入。
2. User notes：agent 學到的使用者資訊。變多時，開頭只載入 index。
3. Past messages：已經告訴使用者的內容，避免重複。
4. Task progress：每個進行中的任務一個進度檔。

範例配置：每次載入 `instructions.md`、`index.md`、`reported.md`。`notes/` 和 `progress/` 需要時才讀。

其他規則：

- System prompt、tool definitions 和 memory 是每次 run 的固定開銷。保持精簡，用 prompt caching。
- 壓縮 session 或開新 session 都會掉細節。重要資訊要在 run 進行中寫進 memory。
- Dreaming：回顧過去的 session 來整理 memory。Managed Agents 裡是 research preview。
- Memory store 可設成唯讀。處理外部內容時很重要。

與一般 agent 的差異（Claude 的整理，不是文章原文）[未查證]：一般 agent 的記憶多半在 context window 內。Always-on agent 的 memory 要放在獨立 store，因為每次 run 都是新的開始。

### Permissions [已查證]

三個元件：

1. Credential proxy：放在 agent 環境外面。Agent 送出沒有密碼的請求，proxy 補上憑證再轉送。Agent 看不到密碼。
2. Auto mode：借自 Claude Code，用 classifier 檢查高風險動作。最重要的決定仍需要人審核。
3. Deferred tool calls：借自 Claude Code 的 hook。

Deferred tool call 的流程：

- Step 1：呼叫被延後。Run 結束，session 存在呼叫進行到一半的位置。
- Step 2：系統把請求給使用者看。
- Step 3：使用者的答案變成 inbox 事件。
- Step 4：事件啟動新 run，接回 session，繼續執行。
- 等待期間，worker 可以處理其他事件。

### Outbox（只整理文章摘要，還沒深入討論）[已查證]

- 一次 run 的結局有三種：送訊息、什麼都不送，或延後等使用者輸入。
- 簡單的 agent 用一個 send 工具就夠。需要控制節奏或錯誤復原時，才用 outbox 資料表加 dispatcher。
- 用 evals 調整訊息量。一開始保持安靜，再慢慢爭取使用者的注意力。

## Task + threads 設計（Duet 與 Projects）

一句話：Task 是一件有開始、有結束的事。Thread 是做這件事的對話。它們給上面五個零件一個掛靠的位置。

### 為什麼需要它（why）

Chat session 只是一串訊息。它沒有狀態，沒有完成條件，也沒有「稍後回來看」的位置。要知道一件事做完沒有，只能自己翻對話。

### 它是什麼（what）

- **Task**：一件有開始、有結束的事。
- **Thread**：負責一個 task 的工作對話。
- Projects 裡，一個 project 是一個協調用的對話，加上它啟動的 threads。Threads 是 workers。[已查證] 來源：[Claude Code 文件：Projects](https://code.claude.com/docs/en/claude-projects.md)
- Duet 官方的說法：它接各種大小的任務，你不在時繼續做，重要時等你同意。[已查證] 來源：[claude.com/duet](https://claude.com/duet)
- Duet 跑在雲端自己的電腦上，關掉 app 任務不會停。[已查證，第三方報導 Anthropic 的說法] 來源：[TechEnclave](https://techenclave.com/news/items/anthropic-unveils-claude-duet-an-agent-that-keeps-working-after-you-close-the-app)

類比：它像「工單系統」，不像「聊天室」。工單有狀態和完成條件。不同處：工單靠人更新狀態，這裡由 agent 自己更新。[未查證，Claude 的整理]

**Task 是容器。五個零件是讓 agent 能睡著、再醒來的機制。** [未查證，Claude 的整理]

### 怎麼運作（how）

例子：輸入「job A 昨晚失敗」。輸出：task「修復 job A」從「進行中」變成「完成」。[未查證，Claude 的整理，結構對應上面 GitHub issue 的例子]

- Step 1：事件進 Event inbox：「job A 失敗」。系統建立 task。
- Step 2：Agent 開 thread，讀 Memory，處理（例如重跑）。
- Step 3：Agent 把進度寫進這個 task 的 progress 檔，設 follow-up timer「一天後檢查」。Run 結束。
- Step 4：一天後 timer 到期，事件進 inbox，新的 run 醒來，讀 progress，檢查 job A。
- Step 5：成功，就關閉 task，Outbox 送一句「已修好」。失敗，就再處理，再設一次 timer，或請人批准。

### 好處

1. **狀態一眼看得到。** Projects 有 **Waiting on you** 區，列出需要你處理的 threads。[已查證] 來源：Projects 文件（連結同上）
2. **可以平行。** Threads 同時跑，你關掉筆電後也繼續。[已查證] 來源：Projects 文件
3. **人只在需要時介入。** Agent 在重要動作前等你同意。[已查證] 來源：claude.com/duet
4. **Context 比較乾淨。** 一件事一個 thread，不會讓一個 chat 越拖越長。[未查證，Claude 的推論]
5. **容易檢查成果。** Task 有完成條件，才能判斷做完沒有。[未查證，Claude 的推論]

### 缺點

Thread 多了，人會忘記。一位評論者早期使用 Duet 時，開了多個平行 threads 後就忘了它們，結果與請求和新工作互相搶注意力。這是單人的早期經驗，不是比率。[已查證] 來源：[implicator.ai](https://www.implicator.ai/anthropic-claude-duet-business-tasks/)

所以設計時要想：agent 怎麼提醒人？這是 Outbox 的工作。

### 與 Dream 的對照

Dream 是使用者的 cronjob 流程：cronjob 啟動，把 Project sessions 整理進 wiki，然後結束。

| | Dream | Task + thread |
|---|---|---|
| 誰決定下次醒來 | 使用者（cron 時間表） | Agent（依情況設 follow-up timer） |
| 每次做的事 | 固定 | 依上次進度而變 |
| 有沒有「完成」 | 沒有，照排程重複 | 有，做完就關閉 |
| Memory 存什麼 | 知識（wiki） | 這個 task 的進度 |

重點：「持續監控」不是一直在跑。兩者都是醒來、做事、睡覺。差別是**誰決定下次醒來**。Dream 用 schedule。Task 多了 follow-up。[未查證，Claude 的整理，依使用者對 Dream 的描述]

## 決定與規則

- `[建議]` 追蹤 YouTube 頻道時，偵測和叫醒 agent 要分開。便宜的程式先判斷，有新影片才叫 agent。理由：每次叫醒 agent 都花 token。
- `[建議]` 在 Duet 裡，最可能的做法是 scheduled task。指令寫成「抓 RSS，比對 Memory 裡的 `last_seen_video_id`，沒有新影片就什麼都不送」。使用者尚未選定這個做法。
- `[已查證]` YouTube 有兩種偵測方式。Push：PubSubHubbub，頻道上傳影片或更新標題、說明時，callback server 會收到 Atom feed 通知。Pull：讀 `https://www.youtube.com/feeds/videos.xml?channel_id=CHANNEL_ID`。來源：[YouTube Data API: Push Notifications](https://developers.google.com/youtube/v3/guides/push_notifications)。
- `[未查證]` 我沒有找到 Duet 公開支援接收外部 webhook 的資料。這不等於它不支援。
- `[未查證]` 第三方文章（HackerNoon）把 Duet 描述成「有記憶和通知頻道的排程 agent」。

## 容易搞錯

- 「Always-on」不是一直在跑 → 它大部分時間在睡覺 → 設計重點是「何時醒來、醒來後做什麼」。
- 以為 cron 應該直接叫醒 agent → 這樣沒新事件時也花 token → 讓程式先偵測，有事才寫進 inbox。
- 以為 browser 是偵測網站更新的第一選擇 → 它最貴也最脆弱 → 先找 RSS 或 API，沒有時才用 browser。
- Managed Agents 不是全包 → 它處理 memory store、vault、permission policies 和 scheduled deployments，但 follow-up 計時器、inbox 和 outbox 仍要自己建。[已查證]
- 以為 task + threads 就等於「持續監控」→ 它只是容器，agent 一樣會睡覺 → 要看有沒有 follow-up timer 和 task 進度的 memory。
- 以為 cronjob 加 agent 就是 always-on → cron 是固定時間叫醒（schedule）→ 少了 agent 自己設的 follow-up、task 進度，也沒有「完成」的概念。

## 待決與下一步

- `[待決]` Duet 是否有接收外部事件（webhook）的方式，需要查 Duet 官方文件。
- `[待決]` 官方頁面沒有明說每個 task 能不能自訂自己的 timer 和 memory。這是使用者的期待，目前沒有確認。
- `[待決]` Task 的完成條件（done 條件）怎麼定義，還沒學。
- `[待決]` 實際追蹤 YouTube 頻道時，用 Duet scheduled task 還是自建小程式加 inbox，使用者尚未決定。
- `[未查證]` 第三方提到的設計問題（批准要綁定存好的呼叫與確切參數、要有過期時間），不是 Anthropic 文章的內容。
- 下一步：學 follow-up timer，也就是 agent 怎麼決定「多久後回來看」才不浪費 token。之後再學 Outbox，包括怎麼決定「什麼時候該保持安靜」。

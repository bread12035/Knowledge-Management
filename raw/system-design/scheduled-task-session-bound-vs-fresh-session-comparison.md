---
source_project: system design & code style
source_file: claude/scheduled-task-session-bound-vs-fresh-session-comparison.md
title: Scheduled Task 兩種模式：綁定 Session vs 每次新 Session
first_exported: 2026-12-06
updated: 2026-12-06
---
# Scheduled Task 兩種模式：綁定 Session vs 每次新 Session

> 學習筆記。主題：要讓 Claude 「之後自動做事」時，任務該回到同一個 session，還是每次開新 session。
> 來源：使用者對 scheduled task 的觀察。權限與行為描述依據本環境的工具說明；未實測的地方有標「待驗證」。

## 1. 一句話版本

- **綁定 Session（Session-bound）**：到點後，訊息送回「同一個對話」。Claude 接著原本的上下文做事。
- **每次新 Session（Fresh session）**：到點後，系統開一個「全新的對話」。Claude 只看得到 prompt。
- 兩者差別只有一個：到點時，Claude 手上有沒有「上次留下的東西」（上下文與已授權的權限）。

## 2. 名詞

| 名詞 | 白話 |
|---|---|
| Scheduled task（排程任務） | 設定「之後某個時間」自動執行的工作。 |
| Session（對話環境） | 一個對話加它的工作目錄、檔案、已給過的授權。 |
| Permission（權限） | 某個動作要不要先問人。例如寫檔、呼叫外部服務。 |
| Approval（人工確認） | 動作執行前，人按「同意」。 |
| Auto approval（自動核准） | 任務設定成不再問人，直接執行。 |
| Standalone prompt（自給自足的 prompt） | 不靠任何前文，單看這段文字就能完成任務。 |

類比：綁定 session 像「回到同一位同事的座位，他還記得昨天做到哪」。新 session 像「每天叫一位新來的臨時工，只給他一張便條紙」。
不同點：臨時工可以每天準時上班。同一位同事只被叫回來一次，要再叫一次要你再安排。

## 3. 流程對照

### 綁定 Session（對應工具：`send_later`）

- Step 1：你在對話裡授權一次（例如允許寫入 project）。
- Step 2：Claude 排一則「到點送回此對話」的訊息。
- Step 3：到點。訊息進到同一個 session。
- Step 4：Claude 用已有的上下文與已有的授權做事。
- 限制：`send_later` 只有一次性時間（`at` 或 `delay_minutes`），沒有 cron。
- 要重複：每次做完，自己再排下一次（鏈式排程）。

例子：「30 分鐘後檢查 PR 的 CI」。輸入：一則提醒。輸出：Claude 記得是哪個 PR，直接去查。

### 每次新 Session（對應工具：`create_trigger`）

- Step 1：你設定 cron（或單次時間）加一段 prompt。
- Step 2：到點。系統開全新 session，不是這個對話。
- Step 3：Claude 只讀 prompt，從零開始做。
- Step 4：遇到需要人確認的動作，沒有人在場就停住。
- 例外：任務設成 Auto approval（自動核准）就不會停。此設定由 server 依組織規則決定，也可在任務設定裡手動開啟。

例子：「每週一 09:00 整理上週的文件」。輸入：cron + prompt。輸出：每週一一個新的 session，各自產出一份整理。

```mermaid
sequenceDiagram
    participant U as 使用者
    participant S as 原 Session
    participant T as Scheduler
    participant N as 新 Session
    Note over U,S: 綁定 Session
    U->>S: 授權一次
    S->>T: send_later(30 分鐘後)
    T-->>S: 到點，訊息回到同一個 session
    S->>S: 用已有上下文與授權做事
    Note over U,N: 每次新 Session
    U->>T: create_trigger(cron + prompt)
    T->>N: 到點，開新 session
    N->>N: 只讀 prompt 做事
    N-->>U: 需要確認時等待，沒人就停
```

## 4. 好處與壞處

### 綁定 Session

| | 內容 |
|---|---|
| 好處 1 | **權限只授一次**。已在這個 session 核准的動作，到點不用再問。 |
| 好處 2 | **保有上下文**。記得之前的對話、決定、檔案。prompt 可以很短。 |
| 好處 3 | **適合接續**。例如「等一下再看結果」「明天繼續做這個」。 |
| 壞處 1 | **一次性**。沒有 cron。要重複就得自己鏈式排下一次，鏈斷了就停。 |
| 壞處 2 | **上下文越滾越大**。每次接續都累積。成本上升，模型也更容易漏看重點。 |
| 壞處 3 | **錯誤會帶到下一次**。前一次的錯誤假設會留在上下文裡。 |
| 壞處 4 | **授權範圍只到「當時授權的」**。新種類的動作仍要人確認，沒人在就卡住。 |
| 壞處 5 | **不會打斷進行中的 turn**。session 正在忙，訊息要等它結束才送達。 |

### 每次新 Session

| | 內容 |
|---|---|
| 好處 1 | **真正的週期**。支援 cron，不用自己鏈式排程。 |
| 好處 2 | **每次乾淨**。沒有舊上下文污染，結果容易重現。 |
| 好處 3 | **失敗隔離**。這次壞了，不影響下一次。 |
| 好處 4 | **不依賴你在線**。你離開對話，它照跑。 |
| 壞處 1 | **沒有記憶**。prompt 必須自給自足，要把背景寫清楚。 |
| 壞處 2 | **需要人確認的權限無法預先綁定**。沒人在場就停。除非設成 Auto approval。 |
| 壞處 3 | **每次冷啟動**。要重新讀環境與檔案，多花一些成本。 |
| 壞處 4 | **跨次狀態要自己存**。要寫進 project doc、memory 或檔案，下次才讀得到。 |
| 壞處 5 | **要用本機工具時，任務要宣告 `requires_local_device`**。否則在雲端跑，碰不到本機。 |

## 5. 對使用者原本說法的校正

使用者的說法：「綁定 session 只要授權一次；每次新 session 沒辦法綁定需要人確認的權限。」

- 大方向正確。
- 補充 1：新 session 不是「一定」卡住。若任務是 Auto approval，就不問人。是否預設為 Auto，由 server 與組織規則決定，建立時無法保證。
- 補充 2：綁定 session 的「一次授權」只涵蓋已授權的動作。待驗證：授權是否在 session 內永久有效，還是有範圍或時間限制。
- 補充 3：綁定模式只有一次性。要週期，就是「每次做完再排下一次」，這是壞處 1 的來源。

## 6. 怎麼選

| 情況 | 建議 |
|---|---|
| 一次性的「等一下回來看」 | 綁定 Session |
| 需要記得前文，且很快就做完 | 綁定 Session |
| 固定週期（每天、每週） | 每次新 Session |
| 不想上下文越來越大 | 每次新 Session |
| 動作需要人確認，且人不在 | 兩者都會卡。把任務拆成「準備」與「決定」。 |
| 動作都是低風險（例如寫 project doc） | 每次新 Session，設 Auto approval |

**混合做法**：用「每次新 Session」做週期工作。需要人決定的步驟，不要執行，改成「把決策寫成清單，等人回來確認」。這樣不會卡在權限上。

觀察：本 project 裡有幾份文件標註「由排程自動整理」，看起來就是新 Session 模式。它能無人值守，是因為只做寫入 project 這類低風險動作。

## 7. 下一步

學「新 Session 怎麼把狀態交給下一次」：用 project doc 或 memory 當 checkpoint（上次做到哪），並用 idempotency key（重複執行只算一次）避免重複產出。

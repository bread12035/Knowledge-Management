---
id: scheduled-task-modes
title: 排程任務的兩種 session 模式（Scheduled task modes）
type: concept
summary: 綁定 session 到點回到同一個對話、沿用上下文與授權但只能一次性；每次新 session 支援 cron、每次乾淨，但沒有記憶、需要人確認的動作沒人在就停
domains: [system-design]
sources: [raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#1, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#3, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#4, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#5, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#6, raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md#7]
evidence: [討論結論, 我的判斷, 示意]
related: [skill-state-x-scheduled-task-modes, km-dreaming-design, idempotent-consumer, promotion-gate]
status: active
created: 2026-12-06
last_dreamed: 2026-12-06
review_count: 0
next_review: 2026-12-13
---
# 排程任務的兩種 session 模式（Scheduled task modes）

> 綁定 session 到點回到同一個對話、沿用上下文與授權但只能一次性；每次新 session 支援 cron、每次乾淨，但沒有記憶、需要人確認的動作沒人在就停

## 重點
- 兩種模式唯一的差別：到點時 Claude 手上有沒有上次留下的上下文與已授權的權限 {討論結論}
- 綁定 session（`send_later`）：到點把訊息送回同一個對話；只有一次性時間，要重複就每次做完自己再排下一次（鏈式排程，鏈斷就停）{討論結論}
- 每次新 session（`create_trigger`）：支援 cron，到點開全新對話，Claude 只看得到 prompt，所以 prompt 必須自給自足 {討論結論}
- 綁定 session 的上下文每次累積：成本上升、模型更容易漏看重點，前一次的錯誤假設也會帶到下一次 {討論結論}
- 需要人確認的動作在兩種模式都可能卡住：綁定 session 只涵蓋已授權的動作，新 session 除非設成 Auto approval 否則沒人在就停 {討論結論}

## 細節
| | 綁定 session | 每次新 session |
| --- | --- | --- |
| 排程 | 只有一次性；鏈式重複 | cron |
| 上下文 | 沿用，prompt 可以很短 | 沒有，prompt 要寫清楚背景 |
| 授權 | 已核准的動作不用再問 | 無法預先綁定，靠 Auto approval |
| 污染 | 錯誤假設會累積 | 每次乾淨、好重現 |
| 跨次狀態 | 在對話裡 | 自己存到 project doc、memory 或檔案 |
| 進行中的 turn | 要等它結束才送達 | 不受影響 |

- 是否 Auto approval 由 server 依組織規則決定，建立時無法保證 {討論結論}
- 要用本機工具的新 session 任務要宣告 `requires_local_device`，否則在雲端跑 {討論結論}
- 典型用法：綁定 session「30 分鐘後檢查 PR 的 CI」；新 session「每週一 09:00 整理上週文件」{示意}

## 在設計中怎麼用
- 一次性、需要記得前文、很快做完 → 綁定 session。
- 固定週期、不想上下文越來越大 → 每次新 session。
- 需要人決定的步驟：拆成「準備」與「決定」；排程只準備，把決策寫成清單等人回來確認，就不會卡在權限上 {討論結論}
- 新 session 之間交接狀態：用檔案當 checkpoint 記錄做到哪，加 idempotency key 讓重複執行只算一次（[[idempotent-consumer]]）{討論結論}
- 這個 repo 的 dreaming 就是「狀態都在檔案裡」的做法：`dream/state.json`、`dream/log.md`、每次從 `prompts/dream.md` 重讀規則；需要人決定的 CONFLICT 與 OPTIONAL 只寫進週報等人處理（[[km-dreaming-design]]）{我的判斷}

## 相關
- [[skill-state-x-scheduled-task-modes]]：跨領域：累積歷史 vs 每次從結構化狀態重新開始
- [[km-dreaming-design]]：本 repo 的排程
- [[idempotent-consumer]]：重複執行只算一次
- [[promotion-gate]]：需要人決定的項目先寫成待審清單

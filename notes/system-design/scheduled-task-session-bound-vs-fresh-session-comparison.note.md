---
raw: raw/system-design/scheduled-task-session-bound-vs-fresh-session-comparison.md
raw_sha256: 3923523b0163e9388a0540c8bce7f08434591893584312867520413a41a03b10
source: system-design
title: Scheduled Task 兩種模式：綁定 Session vs 每次新 Session
generated: 2026-12-06
---
# Scheduled Task 兩種模式：綁定 Session vs 每次新 Session（note）

## 一句話
排程任務到點時，綁定 session（`send_later`）回到同一個對話、沿用上下文與已給的授權但只能一次性；每次新 session（`create_trigger`）支援 cron、每次乾淨隔離但沒有記憶、需要人確認的動作沒人在就停；週期工作用新 session，需要人決定的步驟改成寫清單等人確認。

## 主張
證據標記對照：原文是學習筆記，來源是使用者對 scheduled task 的觀察，行為描述依據環境的工具說明，沒有逐條證據標記，一律標 {討論結論}；原文標「待驗證」或「看起來」的推測標 {我的判斷}；例子是教學示意。原文沒有使用者設計決定。

### §1 一句話版本
- 綁定 Session（Session-bound）：到點後訊息送回同一個對話，Claude 接著原本的上下文做事 {討論結論} (§1)
- 每次新 Session（Fresh session）：到點後系統開全新對話，Claude 只看得到 prompt {討論結論} (§1)
- 兩種模式唯一的差別是到點時 Claude 手上有沒有上次留下的上下文與已授權的權限 {討論結論} (§1)

### §2 名詞
- Session 指一個對話加上它的工作目錄、檔案與已給過的授權 {討論結論} (§2)
- Standalone prompt：不靠任何前文、單看這段文字就能完成任務的 prompt {討論結論} (§2)
- Auto approval：任務設定成不再問人、直接執行 {討論結論} (§2)

### §3 流程對照
- 綁定 Session 對應工具 `send_later`：在對話裡授權一次，排一則到點送回此對話的訊息，到點後用已有上下文與授權做事 {討論結論} (§3)
- `send_later` 只有一次性時間（`at` 或 `delay_minutes`），沒有 cron；要重複就每次做完自己再排下一次（鏈式排程） {討論結論} (§3)
- 每次新 Session 對應工具 `create_trigger`：設定 cron 或單次時間加一段 prompt，到點開新 session，Claude 只讀 prompt 從零開始 {討論結論} (§3)
- 新 session 遇到需要人確認的動作，沒有人在場就停住；任務設成 Auto approval 則不會停 {討論結論} (§3)
- 是否 Auto approval 由 server 依組織規則決定，也可在任務設定裡手動開啟 {討論結論} (§3)
- 綁定 session 的典型用法是「30 分鐘後檢查 PR 的 CI」；新 session 的典型用法是「每週一 09:00 整理上週文件」 {示意} (§3)

### §4 好處與壞處
- 綁定 session 的權限只授一次：已在該 session 核准的動作到點不用再問 {討論結論} (§4 綁定 好處 1)
- 綁定 session 保有上下文，prompt 可以很短，適合「等一下再看結果」「明天繼續做」這類接續 {討論結論} (§4 綁定 好處 2–3)
- 綁定 session 沒有 cron，鏈式排程一旦斷了就停 {討論結論} (§4 綁定 壞處 1)
- 綁定 session 的上下文每次接續都累積，成本上升，模型也更容易漏看重點 {討論結論} (§4 綁定 壞處 2)
- 綁定 session 中前一次的錯誤假設會留在上下文，帶到下一次 {討論結論} (§4 綁定 壞處 3)
- 綁定 session 的授權只涵蓋當時授權的動作，新種類的動作仍要人確認，沒人在就卡住 {討論結論} (§4 綁定 壞處 4)
- 綁定 session 的訊息不會打斷進行中的 turn，session 正在忙時要等它結束才送達 {討論結論} (§4 綁定 壞處 5)
- 新 session 支援 cron，是真正的週期，不用自己鏈式排程 {討論結論} (§4 新 好處 1)
- 新 session 每次乾淨、沒有舊上下文污染，結果容易重現；這次失敗不影響下一次 {討論結論} (§4 新 好處 2–3)
- 新 session 不依賴使用者在線，離開對話也照跑 {討論結論} (§4 新 好處 4)
- 新 session 沒有記憶，prompt 必須自給自足、把背景寫清楚 {討論結論} (§4 新 壞處 1)
- 新 session 無法預先綁定需要人確認的權限，沒人在場就停，除非設成 Auto approval {討論結論} (§4 新 壞處 2)
- 新 session 每次冷啟動，要重新讀環境與檔案，多花成本 {討論結論} (§4 新 壞處 3)
- 新 session 的跨次狀態要自己存進 project doc、memory 或檔案，下次才讀得到 {討論結論} (§4 新 壞處 4)
- 新 session 要用本機工具時，任務要宣告 `requires_local_device`，否則在雲端跑、碰不到本機 {討論結論} (§4 新 壞處 5)

### §5 對使用者原本說法的校正
- 使用者的說法「綁定 session 只要授權一次；每次新 session 沒辦法綁定需要人確認的權限」大方向正確 {討論結論} (§5)
- 新 session 不是一定卡住：任務是 Auto approval 就不問人，但是否預設為 Auto 由 server 與組織規則決定，建立時無法保證 {討論結論} (§5 補充 1)
- 綁定 session 的一次授權只涵蓋已授權的動作；授權在 session 內是否永久有效、或有範圍與時間限制，原文標為待驗證 {我的判斷} (§5 補充 2)
- 綁定模式只有一次性，要週期就得每次做完再排下一次，這是它「鏈斷就停」壞處的來源 {討論結論} (§5 補充 3)

### §6 怎麼選
- 一次性的「等一下回來看」、或需要記得前文且很快做完的工作，用綁定 session {討論結論} (§6)
- 固定週期（每天、每週）、或不想上下文越來越大的工作，用每次新 session {討論結論} (§6)
- 動作需要人確認且人不在時兩種模式都會卡，要把任務拆成「準備」與「決定」 {討論結論} (§6)
- 動作都是低風險（例如寫 project doc）時，用每次新 session 並設 Auto approval {討論結論} (§6)
- 混合做法：週期工作用新 session；需要人決定的步驟不執行，改成把決策寫成清單等人回來確認，就不會卡在權限上 {討論結論} (§6)
- project 裡標註「由排程自動整理」的文件看起來是新 session 模式，能無人值守是因為只做寫入 project 這類低風險動作 {我的判斷} (§6)

### §7 下一步
- 新 session 之間交接狀態的方向：用 project doc 或 memory 當 checkpoint 記錄上次做到哪，並用 idempotency key 讓重複執行只算一次、避免重複產出 {討論結論} (§7)

## 變更
- （首次產生）

## 候選連結
- wiki：single-writer（排程只寫 project 這類低風險、單一寫入範圍）、idempotent-consumer 與 completion-marker（§7 idempotency key、checkpoint）、event-driven-timer（排程與到點觸發）、skill-state（每次只給程序規格與結構化狀態，對應 standalone prompt 與上下文不累積）、agent-system-memory-layers-x-saga-compensation（自動化走到盡頭時停下交人）、promotion-gate（決策先寫清單待確認）、dreaming 與 km-dreaming-design（本 repo 的 dreaming 就是每週新 session 排程）
- ai-new-tech 概念：context rot／上下文累積導致漏看重點（綁定 session 壞處 2）、injected-context 與 agent-memory（新 session 靠外部記憶跨次交接狀態）、agent 權限最小化與 human-in-the-loop（dreaming-x-web-content-acquisition：關鍵動作交人）、harness 設計中的長任務 checkpoint（agent-harness-design 的 EXEC_PLAN）

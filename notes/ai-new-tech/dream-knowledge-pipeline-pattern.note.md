---
raw: raw/ai-new-tech/dream-knowledge-pipeline-pattern.md
raw_sha256: 79b1655fbabd21de02f85cc86b85f2ae60b261a3247558ca31b95927887263b3
source: ai-new-tech
title: Dream：知識自動整理與多跳查詢架構
generated: 2026-11-29
---
# Dream：知識自動整理與多跳查詢架構（note）

## 一句話
Project 對話由排程任務推進 repo 的 `raw/`，Cronjob 整理成以 `related` 為邊的 wiki 知識圖，唯讀 skill `ask-knowledge-manager` 從 `_index.md` 選頁、最多沿 `related` 多走一層再整理回答；原文自述細節多為推論，待使用者確認。

## 主張
原文第 1 節聲明「以下細節是推論，不是正式規格」，所以架構細節一律標 {我的判斷}；只有「兩個 Project、repo 名稱、skill 名稱」這類背景事實用 {討論結論}。

### §1 背景
- 知識來源是兩個 claude.ai Projects：「AI new tech & studies」與「system design & code style」{討論結論} (§1)
- Dream 把對話收進 GitHub repo `bread12035/Knowledge-Management`，整理成 LLM wiki，再用 skill `ask-knowledge-manager` 查詢 {討論結論} (§1)
- 原文明說第 2 到 5 節的細節是推論，不是正式規格，要在第 6 節確認 {討論結論} (§1)

### §2–3 流程與步驟
- 寫入路徑：Project 對話 → 排程任務（scheduled task）抓內容推到 `raw/<source>/<slug>.md` → Cronjob 讀 `raw/` 建頁、寫 `related`、更新 `_index.md` {我的判斷} (§3)
- 查詢路徑：使用者提問 → skill 先讀 `_index.md` 選 3 到 5 頁（第 1 hop）→ 需要時沿 `related` 多走一層（第 2 hop）→ 整理成新說明 {我的判斷} (§3)
- 每次回答最後都問要不要上網補充，並指出缺口 {我的判斷} (§3)

### §4 元件
- Scheduled task 只負責定時收內容，不整理（像郵差只收信）{我的判斷} (§4)
- Cronjob 定期把 `raw/` 變成 wiki 頁並寫 `related`；`related` 表示頁與頁的關係，不是分類架子 {我的判斷} (§4)
- wiki 是知識圖：每頁是 node，`related` 是 edge；連結由 LLM 判斷相關性，不是人工加 {我的判斷} (§4)
- `_index.md` 是每頁一行 summary 的入口，用語意選頁，不是關鍵字比對 {我的判斷} (§4)
- `ask-knowledge-manager` 是唯讀 skill：讀 index、選頁、沿 `related` 最多多走一層，再整理成新說明 {我的判斷} (§4)

### §5 設計理由
- `raw/` 與 `wiki/` 分開：原始資料不改，整理結果可重建 {我的判斷} (§5)
- 用 Cronjob 定期整理，不必每次討論後手動整理 {我的判斷} (§5)
- 先讀一份小的 `_index.md` 縮小範圍，不掃全部頁 {我的判斷} (§5)
- 只走一層 `related`，避免離題與讀太多 {我的判斷} (§5)
- 每次問是否上網補充，wiki 沒寫的內容不用模型自己的知識補 {我的判斷} (§5)

### §6 待確認事項
- 待確認：Cronjob 實際跑在哪裡（Claude scheduled task、GitHub Actions 或別處）{OPTIONAL} (§6)
- 待確認：scheduled task 是同時抓 transcript 與 note，還是分成兩個任務 {OPTIONAL} (§6)
- 待確認：`related` 是一次寫入，還是每次更新都重算 {OPTIONAL} (§6)
- 待確認：第 2 hop 的上限是否維持一層；第二個 Project 是否就是「system design & code style」{OPTIONAL} (§6)

### §7 下一步
- 下一個要學的是 Cronjob 怎麼判斷兩頁「相關」並寫出 `related` {討論結論} (§7)

## 變更
- （首次產生）

## 候選連結
- [[llm-wiki]]：本文就是一個 LLM wiki 的具體管線
- [[dreaming]]：Cronjob 定期整理 `raw/` 對應 dreaming 排程
- [[agent-memory]]、[[km-dreaming-design]]：Transcripts → Notes → Wiki 的分層與本 repo 的設計決定；可對照本文推論與實際規則（四層、producer/consumer）的差異
- [[progressive-disclosure]]、[[injected-context]]：先讀小入口（`_index.md`）再往下鑽
- [[ontology-knowledge-graph]]：wiki 頁為 node、`related` 為 edge 的知識圖；原文列為相關文件
- [[single-writer]]、[[single-source-of-truth]]：`raw/` 不改、wiki 可重建
- [[llm-wiki-x-knowledge-retrieval-design]]、[[knowledge-retrieval-design]]：多跳查詢、index 縮範圍、原文當證據
- [[dreaming-x-web-content-acquisition]]：「wiki 沒寫的問是否上網補充」牽涉外部內容的取得與不可信輸入
- system-design 端可能的對應概念：graph traversal 的 hop 上限（bounded BFS）、目錄 / 倒排索引（index → 明細）、ETL 管線（raw → curated，可重建）、read-only query service 與寫入管線分離（CQRS）

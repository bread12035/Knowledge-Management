---
raw: raw/system-design/medallion-architecture-vs-ssot-comparison.md
raw_sha256: 24ba4dfd1827d1622d2b6720ac5747a487381fa5c6fbf33a9b4ed9ced22a7dfd
source: system-design
title: Medallion Architecture(bronze / silver / gold)與 Single Source of Truth 比較
generated: 2026-11-29
---
# Medallion Architecture(bronze / silver / gold)與 Single Source of Truth 比較（note）

## 一句話
Medallion 是資料分層的結構（bronze → silver → gold，越往下越乾淨、越貼近業務），SSOT 是「不一致時聽誰的」規則；兩者都只允許單向流動、下游可重建，bronze 通常就是一條資料管線的 SSOT。

## 主張
證據標記對照：原文沒有標記，全部標 {討論結論}；食材類比與訂單 A1 範例是教學例子，標 {示意}。原文以 Part 1–3 分節，以 Part 與小節名稱引用。

### §Part 1 核心概念與為什麼需要
- Medallion Architecture 把資料分成 bronze、silver、gold 三層，每往下一層就更乾淨、更接近業務使用 {討論結論} (§Part 1 核心概念)
- 命名是 gold 而不是 golden；專案中的 golden（例如 golden eval）指評測用標準答案集，是另一個概念，不要混用 {討論結論} (§Part 1 核心概念)
- 直接清理並覆蓋原始檔會讓原始資料消失，清理邏輯有 bug 時無法重跑；分層後原始資料一直保留、隨時可重算 {討論結論} (§Part 1 為什麼需要)

### §Part 1 三層說明
- Bronze 是原始層，存外部系統送來的原樣資料，規則是不修改、不刪除 {討論結論} (§Part 1 三層說明)
- Silver 是清理層，負責去重、修正型別、統一格式，必須可從 bronze 重建 {討論結論} (§Part 1 三層說明)
- Gold 是業務層，依業務問題聚合，給報表、PowerBI、API 直接使用，必須可從 silver 重建 {討論結論} (§Part 1 三層說明)
- 範例：bronze 原樣存 `{"order_id":"A1","amt":"100.5 ","date":"2026/11/25"}` 含一筆重複；silver 去重成一筆 `amt=100.50 (decimal), date=2026-11-25`；gold 聚合為 `daily_sales: 2026-11-25 → 100.50` {示意} (§Part 1 流程範例)

### §Part 1 這符合 ETL 嗎
- Medallion 描述資料放在哪裡（儲存分層），ETL 描述資料怎麼移動（Extract、Transform、Load），兩者在不同層次 {討論結論} (§Part 1 這符合 ETL 嗎)
- Medallion 的每個箭頭（來源 → bronze → silver → gold）都是一次搬移加轉換，因此內含 ETL 動作 {討論結論} (§Part 1 這符合 ETL 嗎)
- Medallion 的順序通常是 ELT：先把原始資料 Load 進 bronze 再 Transform；傳統 ETL 先 Transform 再 Load，通常不保留原始資料 {討論結論} (§Part 1 這符合 ETL 嗎)
- 類比：bronze 是剛送到的食材、silver 是洗好切好的食材、gold 是做好的菜；差別在 bronze 會一直保留，所以能重做 {示意} (§Part 1 這符合 ETL 嗎)

### §Part 2 SSOT 摘要
- SSOT：同一份資料只有一個地方可以改，其他地方都是由此產生的複本，不一致時以 SSOT 為準 {討論結論} (§Part 2)
- prompt 發布設計中 Postgres 是 SSOT 且是唯一可編輯處，GCS 是由 `config_gen` 單向產生、人不能直接改的 Release，Service 只讀 GCS、不連 Postgres {討論結論} (§Part 2)

### §Part 3 兩者比較
- SSOT 回答「資料不一致時聽誰的」，Medallion 回答「資料怎麼分階段變乾淨」；兩者不是對手，可以同時使用 {討論結論} (§Part 3 核心差異)
- 共同點是資料只往一個方向流、下游都可重建、不允許人直接改下游：GCS 錯了就從 Postgres 經 `config_gen` 重新產生，gold 錯了就從 bronze 重算 {討論結論} (§Part 3 共同點)
- 要解決的問題不同：SSOT 處理兩份資料不一致，Medallion 處理原始資料不能直接用 {討論結論} (§Part 3 差異)
- 寫入者不同：SSOT 由人經 FastAPI 編輯，Medallion 由外部系統機器寫入 {討論結論} (§Part 3 差異)
- 下游形狀不同：SSOT 下游是同一份內容換成消費格式，Medallion 每層形狀不同（原始 → 乾淨 → 聚合）{討論結論} (§Part 3 差異)
- 保留歷史方式不同：SSOT 用 Release 資料夾每版完整一份，Medallion 由 bronze 保留全部原始資料 {討論結論} (§Part 3 差異)
- 業務事實的 SSOT 是來源系統（例如訂單系統）；bronze 是「收到內容」的 SSOT，不是業務事實的 SSOT {討論結論} (§Part 3 小例子)
- silver 與 gold 算錯時改邏輯再重跑，不手動改 gold {討論結論} (§Part 3 小例子)
- SSOT 是一條規則（誰說了算），Medallion 是一種結構（資料分幾層），bronze 通常扮演該資料管線的 SSOT {討論結論} (§Part 3 一句話)

### §下一步學習
- 待學：從 bronze 重跑（reprocessing）時如何保持 idempotent 避免重複寫入，以及 silver 層的 data quality 檢查規則 {討論結論} (§下一步學習)

## 變更
- （首次產生）

## 候選連結
- wiki：single-source-of-truth（SSOT 完整設計，本文只摘要）、single-writer（唯一可編輯處）、event-log-current-state（原始事實保留、下游可重算）、idempotent-consumer（reprocessing 時避免重複寫入）、golden-regression-gate（gold 與 golden 命名區分）、completion-marker（分層間何時可讀）、gateway-authn-service-authz（gold 給 PowerBI / API 使用）
- system-design note：single-source-of-truth-postgres-gcs-release-pattern、trino-gateway-oidc-watermark-pattern（Lakehouse serving）
- ai-new-tech：agent-memory 的 Transcripts → Notes → Wiki 分層（L1 raw 逐字保留不改、下層可重新產生，對應 bronze → silver → gold）、llm-wiki、dreaming（重新產生 note / wiki 即 reprocessing）、golden-dataset（golden 的另一個意思）

---
id: medallion-architecture
title: Medallion 分層（Medallion architecture）
type: concept
summary: 資料分 bronze（原樣、不改）、silver（清理）、gold（業務聚合）三層，單向流動、下游可從上游重算；它是結構，SSOT 是「聽誰的」規則，兩者可並用
domains: [system-design]
sources: [raw/system-design/medallion-architecture-vs-ssot-comparison.md#Part 1:Medallion Architecture(獎牌架構), raw/system-design/medallion-architecture-vs-ssot-comparison.md#Part 3:兩者比較]
evidence: [討論結論, 示意]
related: [single-source-of-truth, event-log-current-state, idempotent-consumer, agent-memory-x-medallion-architecture]
status: active
created: 2026-11-29
last_dreamed: 2026-11-29
review_count: 0
next_review: 2026-12-06
---
# Medallion 分層（Medallion architecture）

> 資料分 bronze（原樣、不改）、silver（清理）、gold（業務聚合）三層，單向流動、下游可從上游重算；它是結構，SSOT 是「聽誰的」規則，兩者可並用

## 重點
- Bronze 存外部系統送來的原樣資料，不修改、不刪除；silver 去重、修型別、統一格式；gold 依業務問題聚合，給報表、PowerBI、API {討論結論}
- 直接清理並覆蓋原始檔，清理邏輯有 bug 時無法重跑；分層後原始資料一直在，下游隨時可重算 {討論結論}
- 算錯時改邏輯再重跑，不手動改 gold {討論結論}
- Medallion 描述資料放哪裡，ETL 描述資料怎麼移動；Medallion 通常是 ELT（先 Load 進 bronze 再 Transform）{討論結論}
- 命名是 gold 不是 golden；golden（golden eval）指評測用的標準答案集，是另一個概念 {討論結論}

## 細節
**和 [[single-source-of-truth]] 比較** {討論結論}：
| | SSOT | Medallion |
| --- | --- | --- |
| 回答的問題 | 不一致時聽誰的 | 資料怎麼分階段變乾淨 |
| 寫入者 | 人經 FastAPI 編輯 | 外部系統機器寫入 |
| 下游形狀 | 同一份內容換消費格式 | 每層形狀不同（原始 → 乾淨 → 聚合） |
| 保留歷史 | Release 資料夾每版一份 | bronze 保留全部原始資料 |

- 共同點：只往一個方向流、下游都可重建、人不直接改下游 {討論結論}
- Bronze 是「收到了什麼」的 SSOT，不是業務事實的 SSOT；業務事實的 SSOT 是來源系統（例如訂單系統）{討論結論}
- 範例：bronze 原樣存 `{"order_id":"A1","amt":"100.5 ",...}` 含一筆重複 → silver 去重並轉 decimal → gold `daily_sales: 2026-11-25 → 100.50` {示意}

## 在設計中怎麼用
- 什麼情況用：外部資料要經清理、聚合後才能用，而且清理規則會改。
- 怎麼用：bronze 只追加、不覆蓋；silver 與 gold 都由程式從上一層產生；規則改了就從 bronze 重跑。
- 代價：多存一份原始資料；從 bronze 重跑時要保持冪等，避免重複寫入（[[idempotent-consumer]]）。

## 未解與衝突
- 原文的下一步：reprocessing 時怎麼保持 idempotent，以及 silver 層的 data quality 檢查規則 {討論結論}

## 相關
- [[single-source-of-truth]]：規則與結構的對照
- [[event-log-current-state]]：同樣是原始事實保留、下游算出
- [[idempotent-consumer]]：重跑不重複寫入
- [[agent-memory-x-medallion-architecture]]：跨領域：raw → notes → wiki 也是同一種分層

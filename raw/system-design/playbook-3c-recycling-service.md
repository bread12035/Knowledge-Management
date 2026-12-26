---
source_project: system design & code style
source_file: playbook/3c-recycling-service.md
title: Playbook：3C 回收服務（Going Green）
first_exported: 2026-12-27
updated: 2026-12-27
---
# Playbook：3C 回收服務（Going Green）

建立日期：2026-12-24。範圍只有軟體架構。

## 背景
- Going Green 回收手機等電子設備。
- 流程：估價 → 會計審核出價 → 客戶寄出 → 收貨檢查 → 付款 → 轉售或回收。
- 多個模組處理同一台手機。自動步驟可能中途當機。付款是外部副作用。

## 需求
- 估價考慮市場熱度，也考慮公司的成本與利潤。
- 付款和處置要可靠、可稽查、transactional。
- 客戶介面要記錄資料、好操作、可擴展。
- 設備收到並檢查前，不付款。
- 同一張單不能付兩次。
- 檢查結果與描述不符時，重新出價。客戶拒絕就寄回設備。
- 客戶只能操作自己的單。

## 設計目的
| 要防的問題 | 做法 |
|---|---|
| 沒人知道單走到哪一步 | 狀態機。轉換表放 DB，當單一真實來源 |
| 模組互相覆蓋狀態 | 每個狀態只有一個寫入者 |
| 兩個 worker 搶同一張單 | CAS 領單 |
| worker 當機，單卡住 | lease 加 reaper |
| 重試造成重複付款 | idempotency key |
| 慢的 worker 寫壞狀態 | fencing token（`attempts`） |
| 狀態改了，事件沒發出 | 狀態即事件。要發訊息時用 outbox |
| 事件重複送達 | idempotent consumer |
| 查不到誰改過什麼 | DB trigger 寫 audit log |
| 越權操作 | 角色 + 範圍 + 目前狀態，每一層都驗 |
| 例外只能手動改資料 | 例外做成狀態機的支線 |
| 測試要真的扣款、真的等時間 | seam 和 fake adapter |

## 骨架流程
- Step 1：模組用 CAS 改狀態。
- Step 2：trigger 查轉換表。不合法就 rollback。
- Step 3：trigger 寫 audit log。需要通知時，同一個 transaction 寫 outbox。
- Step 4：worker 或 relay 接手下一步。

例子：#1001 是 `INSPECTED`。payment worker 領單，狀態變 `PAYING`。付款成功後變 `PAID`。

## 知識點（關鍵字）
- 架構：module boundary、seam、adapter、state machine、state ownership、exception flow
- 並行：worker pool、partition by key、CAS、lease、reaper、fencing token、head-of-line blocking
- 事件：API vs event、dual write、transactional outbox、relay、at-least-once、idempotent consumer、idempotency key
- 資料庫：Postgres、`jsonb`、SSOT、trigger、`FOR UPDATE SKIP LOCKED`、append-only audit log、partial index
- 安全：AuthN、AuthZ、RLS、service account、client credentials flow、least privilege

## 可重用的判斷
- 選溝通方式：要馬上有答案就用 API。可以晚點處理、多方想知道就用 event。
- 選 DB：先列出設計需要的保證，再比較產品。
- 加例外流程：確認有唯一寫入者、有出口、權限表同步。

## 尚未解決
- 持久佇列選型。
- 時間造成的例外和客戶中途取消。
- 估價演算法的可重現性。
- 卡單偵測與告警。
- 資料保留期限。

## 來源筆記
先看 `claude/case-study-3c-recycling-service-system-design-catalog.md`。其他筆記的檔名開頭相同。欄位和 SQL 以 `database-schema-design` 為準。

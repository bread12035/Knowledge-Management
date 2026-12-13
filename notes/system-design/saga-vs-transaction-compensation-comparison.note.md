---
raw: raw/system-design/saga-vs-transaction-compensation-comparison.md
raw_sha256: c497db6b3816736110530dce51adaf65e43d153d45b3a8e73d8ffbc9f7ba536c
source: system-design
title: Saga vs Transaction：補償對應 rollback，不對應 Lock
generated: 2026-12-13
---
# Saga vs Transaction：補償對應 rollback，不對應 Lock（note）

## 一句話
Saga 把跨服務流程拆成各自提交的小交易，失敗時反向執行補償動作；補償對應的是 Transaction 的 rollback（換回 Atomicity），Lock 在 Saga 沒有對應，所以 Saga 放棄 Isolation，其他人會看到中間狀態。

## 主張
證據標記對照：原文是 2026-12-07 整理的系統設計學習筆記（Saga 第一層概念），沒有證據標記，一律標 {討論結論}；訂單 `o2`、初始庫存 1、`ship` 失敗等是教學示意。原文沒有寫明任何使用者決定，故不標 {使用者決定}。

### 前言
- 本篇是 Saga 的第一層概念（why → what → how → 比較）；Outbox、idempotency key、escalation 與結帳完整範例在 `saga-outbox-idempotent-escalation-checkout-pattern`，排程發布的 Saga 回滾在 `flash-sale-scheduled-release-pointer-saga-rollback-pattern` {討論結論} (前言)

### §1 Why
- 一張訂單跨庫存、付款、出貨三個服務，每個服務有自己的資料庫；單一資料庫的 Transaction 跨不了三個資料庫 {討論結論} (§1)
- 沒有跨庫 Transaction 時，出貨失敗會留下庫存已保留、錢已扣、客戶沒收到貨的狀態 {討論結論} (§1)

### §2 What
- Saga 兩條規則：每一步是獨立的小交易、做完就提交；每一步都有一個 compensating action，用新動作抵銷前一步的效果 {討論結論} (§2)
- 正向與補償配對：`reserve`↔`release`、`charge`↔`refund`、`ship`↔`cancel_ship` {討論結論} (§2)
- 補償順序與執行順序相反，後做的先補 {討論結論} (§2)

### §3 概念對應：補償 ↔ rollback，不是 Lock
- 對 ACID 只看兩項：Atomicity 在單一資料庫靠 rollback，Saga 對應 compensating action；Isolation 在單一資料庫靠 Lock，Saga 沒有對應 {討論結論} (§3)
- Lock 的工作是在交易進行中擋住其他人；Saga 每步提交後就放掉 Lock，所以沒有對應物 {討論結論} (§3)
- 握著 Lock 等到最後是 2PC（兩階段提交）的做法，缺點是協調者當機時所有參與者卡住 {討論結論} (§3)
- Saga 的取捨是不卡住，但其他人看得到中間狀態：用補償換回 Atomicity，放棄 Isolation {討論結論} (§3)

### §4 How：同一個失敗，兩種流程
- Transaction 版：`reserve`、`charge`、`ship` 在同一交易內未提交，`ship` 失敗後資料庫 rollback，其他人從頭到尾看不到變化 {討論結論} (§4)
- Saga 版：`reserve` 提交（其他人看到庫存 0）→ `charge` 提交（看到已扣款）→ `ship` 失敗 → 先 `refund` 再 `release`，每個補償也提交 {討論結論} (§4)
- 兩者最終狀態相同，但 Saga 中間有一段時間其他人看到的是錯的狀態 {討論結論} (§4)

### §5 類比
- Transaction 像草稿紙，畫錯整張丟掉、沒人看過；Saga 像用原子筆寫公布欄，擦不掉，只能旁邊再寫一行「更正」，路過的人會先看到錯的那行 {討論結論} (§5)
- Saga 的每一步是真的扣錢、真的保留庫存；補償是新的業務動作，有時要花成本 {討論結論} (§5)

### §6 可執行範例
- 範例用 `copy.deepcopy` 在私有副本上做 Transaction，失敗時還原 snapshot；Saga 每步成功後把對應 `undo` 推入清單，失敗時 `reversed` 依序補償 {討論結論} (§6)
- 已驗證輸出：Transaction 回 `ROLLBACK`、`others saw: []`；Saga 回 `COMPENSATED`、`others saw` 有四筆中間狀態，兩邊最終都是 `{'stock': 1, 'paid': False}` {討論結論} (§6)

### §7 優劣比較
- Transaction 適用一個資料庫；Saga 適用跨多個服務、多個資料庫 {討論結論} (§7)
- 失敗時 Transaction rollback 像沒發生過；Saga 補償，歷史紀錄會留下 {討論結論} (§7)
- Transaction 交易期間一直鎖住資源；Saga 每步提交就放掉，一個服務故障不會拖住所有服務 {討論結論} (§7)
- Transaction 開發難度低（資料庫代勞）；Saga 高，每一步要自己寫補償 {討論結論} (§7)
- 補償本身也可能失敗，Saga 要重試或交給人處理；Transaction 沒有這個問題 {討論結論} (§7)
- 有些動作無法補償，例如已寄出的實體貨無法 `cancel_ship` {討論結論} (§7)

### §8 設計提醒
- 一個資料庫能解決就用 Transaction；跨服務沒有 Transaction 可用時才用 Saga {討論結論} (§8)
- 不能補償的步驟（出貨、寄信）放在最後，前面步驟都成功後才做 {討論結論} (§8)
- 補償動作要能重複執行而只生效一次，用 idempotency key {討論結論} (§8)

### §9 下一步
- 未展開：Saga 如何處理「其他人看到中間狀態」，例如先把訂單標成 `PENDING` {討論結論} (§9)

## 變更
- （首次產生）

## 候選連結
- wiki：saga-compensation（主頁；本篇補上補償 ↔ rollback、無 Isolation 的概念對照）、reliable-event-processing（topic）、idempotent-consumer（補償要冪等、idempotency key）、transactional-outbox（進階篇的 Outbox）、pessimistic-lock 與 optimistic-concurrency-x-pessimistic-lock（Lock / Isolation 的對照、2PC 握鎖）、seat-hold（`PENDING`／暫時占住處理中間狀態）、state-machine-ownership 與 exception-state-branch（中間狀態做成狀態機的狀態與支線）、event-log-current-state（補償留下歷史、只追加更正）、single-source-of-truth（排程發布的 pointer 回滾）、agent-system-memory-layers-x-saga-compensation（補償失敗交人）、gg-recycling-case-study
- system-design raw：saga-outbox-idempotent-escalation-checkout-pattern（進階）、flash-sale-scheduled-release-pointer-saga-rollback-pattern（排程發布回滾）
- ai-new-tech 概念：agent 工具呼叫的副作用不可回滾、只能補償（先做可逆步驟、不可逆動作放最後或交人確認）、agent 長流程的 escalation／停止條件、optimistic-concurrency（版本衝突重讀重試，對照不持鎖）

---
source_project: system design & code style
source_file: claude/saga-vs-transaction-compensation-comparison.md
title: Saga vs Transaction：補償對應 rollback，不對應 Lock
first_exported: 2026-12-13
updated: 2026-12-13
---
# Saga vs Transaction：補償對應 rollback，不對應 Lock

> 整理日期：2026-12-07。這是 Saga 的第一層概念：why → what → how → 比較。
> 進階（Outbox、idempotency key、escalation、結帳完整範例）見 `saga-outbox-idempotent-escalation-checkout-pattern`。
> 排程發布的 Saga 回滾見 `flash-sale-scheduled-release-pointer-saga-rollback-pattern`。

## 1. Why：要解決什麼問題

一張訂單要跨三個服務：庫存、付款、出貨。每個服務有自己的資料庫。

單一資料庫有 **Transaction**（交易，全部成功，或全部撤銷）。跨三個資料庫沒有這個功能。

問題：出貨失敗時，庫存已被保留，錢也已被扣。客戶沒收到貨，卻被收了錢。

## 2. What：Saga 是什麼

**Saga**（把長流程拆成多個小交易，失敗時用反向動作抵銷）有兩條規則：

1. 每一步是一個獨立的小交易。做完就提交。
2. 每一步都有一個 **compensating action**（補償動作，用新動作抵銷前一步的效果）。

| 正向步驟 | 補償動作 |
|---|---|
| reserve（保留庫存） | release（釋放庫存） |
| charge（扣款） | refund（退款） |
| ship（出貨） | cancel_ship（取消出貨） |

補償的順序和執行順序相反。後做的先補。

## 3. 概念對應：補償 ↔ rollback，不是 Lock

Transaction 的 **ACID** 保證中，我們只看兩個：

- **Atomicity**（原子性）：全部成功，或全部撤銷。
- **Isolation**（隔離性）：交易做到一半時，其他人看不到中間狀態。

| ACID | 單一資料庫的工具 | Saga 的對應 |
|---|---|---|
| Atomicity | rollback | compensating action（補償動作） |
| Isolation | Lock（鎖） | 沒有對應 |

- 補償對應的是 rollback。
- Lock 的工作是在交易進行中擋住其他人。Saga 每步提交後就放掉 Lock，所以沒有對應。
- 握著 Lock 等到最後，是 2PC（兩階段提交）的做法。缺點：協調者當機時，大家卡住。
- Saga 的取捨：不卡住，但其他人看得到中間狀態。

一句話：Saga 用補償換回 Atomicity，但放棄了 Isolation。

## 4. How：同一個失敗，兩種流程

小例子：訂單 `o2`，初始庫存 1，`ship` 失敗。

**Transaction（一個資料庫）**

- Step 1：`reserve`、`charge`、`ship` 都在同一個交易裡。都還沒提交。
- Step 2：`ship` 失敗。
- Step 3：資料庫 rollback。資料回到開始前。
- 其他人從頭到尾沒看到任何變化。

**Saga（三個資料庫）**

- Step 1：`reserve` 提交。其他人看到庫存 0。
- Step 2：`charge` 提交。其他人看到已扣款。
- Step 3：`ship` 失敗。
- Step 4：補償，先 `refund`，再 `release`。每個補償也提交。
- 最後狀態和 Transaction 一樣。但中間有三段時間，其他人看到的是錯的。

## 5. 類比

- Transaction 像在草稿紙上畫畫。畫錯了，整張丟掉。沒有人看過這張紙。
- Saga 像用原子筆寫在公布欄上。寫錯了，擦不掉。你只能在旁邊再寫一行「更正」。路過的人，會先看到錯的那一行。
- 不一樣的地方：Saga 的每一步是真的扣錢、真的保留庫存。補償是新的業務動作，有時要花成本。

## 6. 可執行範例（已驗證輸出）

```python
import copy

def fail(db):
    raise RuntimeError("ship service down")

def transaction(db, steps, seen):
    snapshot = copy.deepcopy(db)          # one DB: work on a private copy
    work = copy.deepcopy(db)
    try:
        for do in steps:
            do(work)
        db.clear(); db.update(work); seen.append(dict(db))
        return "COMMIT"
    except Exception:
        db.clear(); db.update(snapshot)   # rollback: nobody saw 'work'
        return "ROLLBACK"

def saga(db, steps, seen):
    done = []
    for do, undo in steps:
        try:
            do(db); seen.append(dict(db)); done.append(undo)   # each step commits, others can read it
        except Exception:
            for u in reversed(done):
                u(db); seen.append(dict(db))
            return "COMPENSATED"
    return "OK"

reserve = lambda d: d.update(stock=d["stock"] - 1)
release = lambda d: d.update(stock=d["stock"] + 1)
charge  = lambda d: d.update(paid=True)
refund  = lambda d: d.update(paid=False)
```

輸出：

```
Transaction: ROLLBACK | final: {'stock': 1, 'paid': False} | others saw: []
Saga       : COMPENSATED | final: {'stock': 1, 'paid': False}
  others saw #1: {'stock': 0, 'paid': False}
  others saw #2: {'stock': 0, 'paid': True}
  others saw #3: {'stock': 0, 'paid': False}
  others saw #4: {'stock': 1, 'paid': False}
```

兩邊的最終狀態相同。差別在 `others saw`：Transaction 是空的，Saga 有四筆。

## 7. 優劣比較

| 項目 | Transaction | Saga |
|---|---|---|
| 適用範圍 | 一個資料庫 | 跨多個服務、多個資料庫 |
| 失敗時 | rollback，像沒發生過 | 補償，歷史紀錄會留下 |
| 中間狀態 | 其他人看不到 | 其他人看得到 |
| 資源鎖定 | 交易期間一直鎖住 | 每步提交就放掉，不卡住 |
| 開發難度 | 低，資料庫幫你做 | 高，每一步要自己寫補償 |
| 補償也失敗 | 不會發生 | 要重試，或交給人處理 |

Saga 的優點：

- 跨服務也能保持一致。
- 不會長時間鎖住資源。
- 一個服務故障，不會拖住所有服務。

Saga 的缺點：

- 沒有 Isolation，其他人會看到中間狀態。
- 每一步都要自己寫補償。
- 有些動作不能補償。例如已經寄出的實體貨，無法 `cancel_ship`。

## 8. 設計提醒

- 一個資料庫能解決，就用 Transaction。跨服務沒有 Transaction 可用時，才用 Saga。
- 不能補償的步驟（出貨、寄信）放在最後。前面的步驟都成功後，才做它。
- 補償動作要能重複執行。重送兩次，只能生效一次（idempotency key）。

## 9. 下一步學習

最自然的下一個概念：**Saga 如何處理「其他人看到中間狀態」**（例如先把訂單標成 `PENDING`）。

---
source_project: system design & code style
source_file: claude/event-driven-mediator-vs-broker-topology-comparison.md
title: Mediator topology vs Broker topology
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: event-driven-mediator-vs-broker-topology-comparison
aliases: [mediator topology, broker topology, 中介式事件驅動架構, 代理式事件驅動架構, orchestration vs choreography]
date: 2026-12-22
sources: ["對話：中介式事件驅動架構與 Broker topology（claude.ai Project system design & coding style）, 2026-12-22"]
related: [[mediator-progress-reply-queue-vs-task-table-comparison]], [[saga-vs-transaction-compensation-comparison]], [[pubsub-vs-nats-jetstream-comparison]], [[always-on-agent-coordinator-mediator-usage-deviation-pattern]]
---

# Mediator topology vs Broker topology

## 一句話版本
Mediator 有一個中央角色決定下一步。Broker 沒有；每個服務聽事件、做事、再發事件。

## 為什麼需要它（why）
一張訂單要收款、做餐、外送。步驟有順序。某步失敗時，要有人處理。兩種架構用不同方式回答「誰決定下一步」。

## 它是什麼（what）
| 名詞 | 白話 |
|---|---|
| Initiating event | 啟動流程的事件 |
| Event mediator | 知道步驟和順序、記錄進度的中央角色 |
| Event broker | 只轉送事件，不知道流程 |
| Event processor | 只做自己一件事的服務或函式 |
| Subject / Topic | 事件發送的名稱。NATS 叫 subject，Pub/Sub 叫 topic |
| Queue group | NATS 同一組訂閱者分工，一則訊息只給其中一個 |

- 決定是不是 mediator 的，是「有沒有中央角色決定下一步」。跟有沒有 queue 無關。
- Mediator 可以和 function 在同一包 codebase（直接呼叫）。也可以和服務分開（透過 queue 或 API）。

## 怎麼運作（how）
案例：線上訂便當。新需求：外送失敗要退款。

**Mediator 版**
- Step 1：mediator 依序呼叫 `pay` → `cook` → `deliver`。
- Step 2：`deliver` 回傳失敗。
- Step 3：mediator 呼叫付款方的 `refund`。
- mediator 決定「何時退」。付款 processor 決定「怎麼退」。

**Broker 版**
- Step 1：`訂單成立` → `pay` → `收款成功` → `cook` → `餐點做好` → `deliver`。
- Step 2：`deliver` 發出 `外送失敗`。它不知道誰會收。
- Step 3：`refund` 自己訂閱 `外送失敗`。

```python
# mediator
if not step(order):
    if step == deliver:
        refund(order)
    return f"{order['id']}: 停在 {step.__name__}"

# broker
publish("已送達" if ok else "外送失敗", order)   # deliver 裡
subscribe("外送失敗", refund)
```

輸入：A3 沒有地址。輸出：兩版都印「外送: 失敗」「退款 100」。Mediator 版多一行「A3: 停在 deliver」。
`[已查證]` 兩版都跑過（單一 Python 程式、直接呼叫函式，沒有接真的 broker）。

## 比較
| 問題 | Mediator | Broker |
|---|---|---|
| 流程寫在哪 | 集中一處 | 分散在訂閱和發送 |
| 調整步驟順序 | 改一處 | 改多個訂閱 |
| 加旁支工作（寄信） | 要改 mediator | 加一個訂閱者 |
| 查做到哪一步 | 問 mediator | 要串各服務紀錄 |
| 主要風險 | 瓶頸或單點 | 流程沒人看得清楚 |

## 決定與規則
- `[建議]` 步驟有順序、失敗要撤銷：用 mediator。工作彼此獨立、常常新增：用 broker。可以混用。
- `[建議]` 事件用「發生了什麼」命名（`order.delivery.failed`），不用命令命名（`refund`）。
- `[建議]` 退款寫成獨立的 `refund`，不要塞進 `pay`。

## 容易搞錯 / 失敗診斷
- 「mediator 一定和 function 同一包」→ 不一定。教科書的 mediator topology 通常分開並用 queue。`[未查證]`
- 「同一包 codebase 就好處理錯誤」→ 刷卡 timeout 時仍不知道錢扣了沒。程式當掉時，記憶體裡的進度會消失。
- 「broker 改什麼都快」→ 只有加訂閱者和各自部署快。改事件欄位要小心。
- Broker 版發出的事件沒人訂閱 → 不報錯，也沒有紀錄。
- Core NATS 不保存訊息 → 訂閱者停機就漏掉。不能掉的事件用 JetStream。`[未查證]`
- Pub/Sub 用 subscription 的 filter 比對訊息 attributes 來挑訊息。`[未查證]`

## 待決與下一步
- 下一步：ack（處理完才告訴 broker「收到了」），它決定何時重送。

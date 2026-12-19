---
source_project: system design & code style
source_file: claude/db study - uuid-random-vs-time-ordered-id-btree-comparison.md
title: db study - 隨機 UUID 的代價，與時間有序 ID（UUIDv7、Snowflake）
first_exported: 2026-12-20
updated: 2026-12-20
---
---
name: db study - uuid-random-vs-time-ordered-id-btree-comparison
aliases: [uuid-random-vs-time-ordered-id-btree-comparison, random-uuid-btree-insert-cost-concepts, uuidv7-vs-snowflake-time-ordered-id-comparison, UUIDv4, 隨機 UUID, 隨機 key, UUIDv7, UUID v7, Snowflake, Snowflake ID, 時間有序 ID, time-ordered ID, 分散式 ID, ID Generator, page split, RFC 9562]
date: 2026-12-16
updated: [2026-12-16 把「隨機 UUID 的代價」與「UUIDv7 與 Snowflake」兩份合併成一份]
sources: [UUID 隨機 key 與 B Tree 寫入、UUIDv7 與 Snowflake 學習對話, 2026-12-16, https://www.rfc-editor.org/rfc/rfc9562.html, https://en.wikipedia.org/wiki/Snowflake_ID]
related: [[btree-vs-lsm-tree-db-selection]] [[system-design-component-cheatsheet]]
---

# db study - 隨機 UUID 的代價，與時間有序 ID（UUIDv7、Snowflake）

## 一句話版本

隨機 UUID 讓寫入散在整棵 B Tree，每次都要讀寫硬碟。UUIDv7 和 Snowflake 把時間放在 ID 最前面，讓寫入回到最右邊的頁。

## 為什麼需要它（why）

- 系統常常要在寫入前就先產生 ID，不想每次問 DB「下一個編號」。
- UUID 可以由任何機器自己產生。最常見的 v4 版本完全隨機。
- 主鍵的 index 通常是 B Tree。B Tree 把 key 排好序。
- 隨機 key 讓寫入散在整棵樹。這有代價。
- 目標：保留「自己產生 ID」的好處，同時讓 ID 越來越大。

## 它是什麼（what）

- **UUID（Universally Unique Identifier）**：128 位元的 ID。任何機器都能自己產生，幾乎不會重複。
- **UUIDv4**：完全隨機的 UUID。
- **Leaf page（葉子頁）**：B Tree 最底層、固定大小的資料區塊。新 key 必須放進「排序後它該在的那一頁」。
- **Page split**：那一頁滿了，就拆成兩頁。
- **Time-ordered ID（時間有序 ID）**：前面是時間戳，後面是避免重複的位元。
- **UUIDv7**：RFC 9562 定義的 UUID 版本。`[已查證]`
- **Snowflake ID**：Twitter 在 2010 年 6 月提出的 64 位元 ID 格式。`[已查證]`

類比：按姓氏排序的通訊錄。新名字要插進對應的字母位置。不同點：B Tree 的頁在硬碟上，要先讀進記憶體才能改。

## 怎麼運作（how）

### A. 隨機 key 的代價

例子（數字為示意）：index 有 1000 個 leaf page，每頁 4 個 key。記憶體只放得下 10 頁。插入 1000 筆新 key。

| | 順序 key | 隨機 key |
|---|---|---|
| 寫入落在哪 | 都在最右邊那一頁 | 平均分散在 1000 頁 |
| 讀硬碟 | 約 0 次 | 約 990 次（命中記憶體只有 10/1000 = 1%） |
| 寫回硬碟 | 約 250 次（每頁累積 4 筆才寫一次） | 約 1000 次（頁很快被擠出，一頁只帶 1 筆改動就寫回） |

這是簡化計算，沒算 split 和上層節點。

三個代價，依重要性排序：

- **隨機讀**：目標頁不在記憶體，每次寫入都先讀硬碟。這是主因。
- **隨機寫**：被改過的頁散在各處，寫回時是隨機寫。
- **Page split**：順序 key 的舊頁保持全滿。隨機 key split 後兩頁各約半滿，所以 split 比較頻繁，index 也變大。這是次要的。

### B. 時間有序 ID 怎麼解

位元配置：

| | UUIDv7（128 位元） | Snowflake（64 位元） |
|---|---|---|
| 時間 | 48 位元，Unix 毫秒 | 41 位元，毫秒，從自訂起點 epoch 算起（Twitter 的 epoch 是 Unix 毫秒 1288834974657） |
| 版本與符號 | 4 位元 version（值 7）、2 位元 variant | 1 位元符號，恆為 0 |
| 避免重複 | 12 位元隨機（rand_a）加 62 位元隨機（rand_b），共 74 位元隨機 | 10 位元機器 ID 加 12 位元序號 |

來源：RFC 9562 第 5.7 節；Snowflake 維基百科頁。`[已查證]`

Snowflake 的 10 位元機器 ID 可以由各實作自行再分。已封存的 Scala 版本用 5 位元 datacenter ID 加 5 位元 worker ID。`[已查證]`

**Snowflake 例子**（時間為示意，單位是距離 epoch 的毫秒數）：

- Step 1：ID = 時間 × 2^22 + 機器 × 2^12 + 序號。
- Step 2：時間 = 5、機器 = 3、序號 = 0 → ID = 20,983,808。
- Step 3：同一毫秒再產生一個，序號 = 1 → 20,983,809。
- Step 4：下一毫秒（時間 = 6），序號歸零 → 25,178,112。

**UUIDv7 例子**：

- 時間 = 1000 毫秒 → `00000000-03e8-7...`
- 時間 = 1001 毫秒 → `00000000-03e9-7...`
- 前 12 個十六進位字元是時間，所以字串排序就是時間順序。RFC 說 v7 的文字形式可以直接按字典序排序。`[已查證]`

ID 一直變大，寫入 B Tree 時都落在最右邊的頁。RFC 也說明時間有序 UUID 的 B Tree index locality 比隨機 UUID 好。RFC 提到實際差異可以到一個數量級以上。`[已查證]`

## 兩者怎麼選

| | UUIDv7 | Snowflake |
|---|---|---|
| 長度 | 16 bytes | 8 bytes，可放進 bigint |
| 事先要分配什麼 | 不用 | 每台機器要有不重複的機器 ID |
| 同一毫秒內的順序 | 預設不保證。規格有選用的計數器可補 | 序號保證遞增 |

- `[建議]` 不想管理機器 ID，或 ID 要跨系統通用：用 UUIDv7。
- `[建議]` 要 64 位元整數，而且能控制機器 ID：用 Snowflake。
- 以上兩點是 Claude 的建議，使用者還沒選。

## 決定與規則

這次討論沒有使用者做出的設計決定。

## 容易搞錯

- 「隨機會平均分散負擔，所以很好」
  - 原因：分散在多台機器或多個 CPU 是好事，因為各有自己的資源。但同一個 B Tree 的所有頁共用同一塊記憶體。
  - 修法：在單一 B Tree 裡，要讓寫入集中在少數「熱」頁，這些頁才能一直留在記憶體。
- 「頻繁 split 是主要代價」
  - 原因：split 的主要成本仍然是那一頁不在記憶體。
  - 修法：先看「碰到幾個不同的頁」，再看 split。
- 如果整個 index 放得進記憶體，隨機 key 幾乎沒差。
- UUIDv7 的同一毫秒內，預設不保證順序，因為時間戳之後的位元是隨機的。`[已查證]`
- Snowflake 要注意機器 ID 重複和時鐘倒退。`[未查證]` 維基百科頁沒有講這兩點，這裡是既有知識。
- 位元數的衍生數字：序號 12 位元，即每毫秒每台最多 4096 個；機器 10 位元，即最多 1024 台。這是由位元數算出來的。
- `[未查證]` 隨機 key 那一節的所有數字都是示意。「split 次數約為兩倍」也沒有查證。

## 待決與下一步

- `[待決]` Snowflake 時鐘倒退時怎麼處理，這次沒有討論。
- `[待決]` UUIDv7 在 PostgreSQL 等 DB 的內建支援，這次沒有查。
- 下一步：Replication lag。Read Replica 主題留下的下一步，見 [[db study - read-replica-primary-replica-read-write-splitting-pattern]]。

---
raw: raw/system-design/db-study-uuid-random-vs-time-ordered-id-btree-comparison.md
raw_sha256: e0a1f69ee4a23f3fe6eaa5257445623e91c69dc6436421b1a51cbaefa758d958
source: system-design
title: db study - 隨機 UUID 的代價，與時間有序 ID（UUIDv7、Snowflake）
generated: 2026-12-27
---
# db study - 隨機 UUID 的代價，與時間有序 ID（UUIDv7、Snowflake）（note）

## 一句話
隨機 UUID（v4）讓寫入散在整棵 B Tree，目標頁多半不在記憶體，每次寫入都要先讀硬碟；UUIDv7 與 Snowflake 把時間戳放在 ID 最前面，ID 一直變大，寫入回到最右邊的熱頁，同時保留「任何機器自己產生 ID」的好處。

## 主張
證據標記對照：原文的 `[已查證]` 依查證來源分兩種：查自 RFC 9562 的標 {官方文件}，查自 Snowflake 維基百科頁的標 {第三方}；`[建議]` 原文明說是 Claude 的建議、使用者還沒選，標 {我的判斷}；`[未查證]` 標 {我的判斷}；原文明說是示意的數字與例子標 {示意}；`[待決]` 是討論留下的未解問題，標 {討論結論} 並註明待決；其餘沒有標記的一律 {討論結論}。原文明說「這次討論沒有使用者做出的設計決定」，故不標 {使用者決定}。

### 為什麼需要它（why）
- 系統常要在寫入前就先產生 ID，不想每次問 DB「下一個編號」；UUID 可由任何機器自己產生，最常見的 v4 完全隨機 {討論結論} (why)
- 主鍵 index 通常是 B Tree，B Tree 把 key 排序，隨機 key 讓寫入散在整棵樹，這有代價 {討論結論} (why)
- 目標是保留「自己產生 ID」的好處，同時讓 ID 越來越大 {討論結論} (why)

### 它是什麼（what）
- UUID 是 128 位元的 ID，任何機器都能自己產生、幾乎不會重複；UUIDv4 是完全隨機的版本 {討論結論} (what)
- Leaf page 是 B Tree 最底層、固定大小的資料區塊；新 key 必須放進排序後它該在的那一頁，那頁滿了就 page split 成兩頁 {討論結論} (what)
- Time-ordered ID 的結構是前面時間戳、後面避免重複的位元 {討論結論} (what)
- UUIDv7 是 RFC 9562 定義的 UUID 版本 {官方文件} (what)
- Snowflake ID 是 Twitter 在 2010 年 6 月提出的 64 位元 ID 格式 {第三方} (what)
- 類比按姓氏排序的通訊錄；差別是 B Tree 的頁在硬碟上，要先讀進記憶體才能改 {討論結論} (what)

### 怎麼運作 A：隨機 key 的代價
- 例子：1000 個 leaf page、每頁 4 個 key、記憶體只放得下 10 頁，插入 1000 筆；順序 key 讀硬碟約 0 次、寫回約 250 次，隨機 key 讀硬碟約 990 次（命中率 10/1000 = 1%）、寫回約 1000 次；簡化計算，未算 split 與上層節點 {示意} (How A)
- 三個代價依重要性排序：隨機讀（目標頁不在記憶體，每次寫入先讀硬碟）是主因，其次是隨機寫（被改過的頁散在各處），page split 是次要 {討論結論} (How A)
- 順序 key 的舊頁保持全滿；隨機 key split 後兩頁各約半滿，所以 split 較頻繁、index 也變大 {討論結論} (How A)

### 怎麼運作 B：時間有序 ID 怎麼解
- UUIDv7 位元配置：48 位元 Unix 毫秒時間戳、4 位元 version（值 7）、2 位元 variant、12 位元 rand_a 加 62 位元 rand_b，共 74 位元隨機（RFC 9562 §5.7） {官方文件} (How B)
- Snowflake 位元配置：1 位元符號恆為 0、41 位元毫秒時間戳（從自訂 epoch 起算，Twitter 的 epoch 是 Unix 毫秒 1288834974657）、10 位元機器 ID、12 位元序號 {第三方} (How B)
- Snowflake 的 10 位元機器 ID 可由各實作再分；已封存的 Scala 版本用 5 位元 datacenter ID 加 5 位元 worker ID {第三方} (How B)
- Snowflake ID = 時間 × 2^22 + 機器 × 2^12 + 序號；例：時間 5、機器 3、序號 0 → 20,983,808，同毫秒序號 1 → 20,983,809，下一毫秒序號歸零 → 25,178,112 {示意} (How B)
- UUIDv7 前 12 個十六進位字元是時間（例：1000 毫秒 → `00000000-03e8-7...`，1001 毫秒 → `00000000-03e9-7...`），所以字串排序就是時間順序 {示意} (How B)
- RFC 說 UUIDv7 的文字形式可以直接按字典序排序 {官方文件} (How B)
- ID 一直變大，寫入 B Tree 都落在最右邊的頁；RFC 說明時間有序 UUID 的 B Tree index locality 比隨機 UUID 好，實際差異可達一個數量級以上 {官方文件} (How B)

### 兩者怎麼選
- 長度：UUIDv7 16 bytes；Snowflake 8 bytes，可放進 bigint {討論結論} (怎麼選)
- 事先分配：UUIDv7 不用；Snowflake 每台機器要有不重複的機器 ID {討論結論} (怎麼選)
- 同一毫秒內的順序：UUIDv7 預設不保證，規格有選用的計數器可補；Snowflake 的序號保證遞增 {討論結論} (怎麼選)
- 不想管理機器 ID、或 ID 要跨系統通用時用 UUIDv7；要 64 位元整數且能控制機器 ID 時用 Snowflake；這是 Claude 的建議，使用者還沒選 {我的判斷} (怎麼選)

### 容易搞錯
- 「隨機會平均分散負擔」是誤解：分散到多台機器或多個 CPU 才有各自的資源，同一個 B Tree 的所有頁共用同一塊記憶體；單一 B Tree 要讓寫入集中在少數熱頁，熱頁才能一直留在記憶體 {討論結論} (容易搞錯)
- 「頻繁 split 是主要代價」是誤解：split 的主要成本仍是那一頁不在記憶體；先看碰到幾個不同的頁，再看 split {討論結論} (容易搞錯)
- 如果整個 index 放得進記憶體，隨機 key 幾乎沒差 {討論結論} (容易搞錯)
- UUIDv7 在同一毫秒內預設不保證順序，因為時間戳之後的位元是隨機的 {官方文件} (容易搞錯)
- Snowflake 要注意機器 ID 重複與時鐘倒退；維基百科頁沒講這兩點，是既有知識 {我的判斷} (容易搞錯)
- 由位元數推得：序號 12 位元即每毫秒每台最多 4096 個 ID，機器 ID 10 位元即最多 1024 台 {討論結論} (容易搞錯)
- 隨機 key 一節的所有數字都是示意，「split 次數約為兩倍」也沒有查證 {我的判斷} (容易搞錯)

### 待決與下一步
- 待決：Snowflake 時鐘倒退時怎麼處理，這次沒有討論 {討論結論} (待決)
- 待決：UUIDv7 在 PostgreSQL 等 DB 的內建支援，這次沒有查 {討論結論} (待決)
- 下一步主題是 Replication lag，承接 read-replica-primary-replica-read-write-splitting-pattern 留下的下一步 {討論結論} (下一步)

## 變更
- （首次產生）

## 候選連結
- wiki：btree-vs-lsm（B Tree 原地更新、隨機寫的代價；原文 related 指向 btree-vs-lsm-tree-db-selection）、write-ahead-log（同樣在講順序寫 vs 隨機寫、data page 在記憶體與硬碟之間）、partition-by-key（「分散到多台機器才有好處」的對照：hash 分區分散的是 worker 資源，單一 B Tree 內分散反而傷 cache）、build-vs-buy（UUIDv7 內建支援 vs 自建 ID generator 的選擇）、knowledge-retrieval-design（精確欄位與排序依賴 key 結構）
- system-design raw：btree-vs-lsm-tree-db-selection、system-design-component-cheatsheet、read-replica-primary-replica-read-write-splitting-pattern（下一步 Replication lag 的來源）
- ai-new-tech 概念：injected-context / progressive-disclosure（小而熱的常駐層才能一直留在 context，類比熱頁留在記憶體）、pass-by-reference（ID / handle 的設計）、memory-salience（只把常被碰到的東西放在最近的層）

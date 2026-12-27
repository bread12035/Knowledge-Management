---
id: time-ordered-id
title: 隨機 UUID 與時間有序 ID（UUIDv4 vs UUIDv7 / Snowflake）
type: concept
summary: 隨機 UUIDv4 讓寫入散在整棵 B Tree，目標頁多半不在記憶體、每次寫入先讀硬碟；UUIDv7 與 Snowflake 把時間戳放在最前面，ID 一直變大、寫入集中在最右邊的熱頁，同時保留各機器自己產生 ID 的好處
domains: [system-design]
sources: [raw/system-design/db-study-uuid-random-vs-time-ordered-id-btree-comparison.md#為什麼需要它（why）, raw/system-design/db-study-uuid-random-vs-time-ordered-id-btree-comparison.md#它是什麼（what）, raw/system-design/db-study-uuid-random-vs-time-ordered-id-btree-comparison.md#A. 隨機 key 的代價, raw/system-design/db-study-uuid-random-vs-time-ordered-id-btree-comparison.md#B. 時間有序 ID 怎麼解, raw/system-design/db-study-uuid-random-vs-time-ordered-id-btree-comparison.md#兩者怎麼選, raw/system-design/db-study-uuid-random-vs-time-ordered-id-btree-comparison.md#容易搞錯]
evidence: [官方文件, 第三方, 討論結論, 我的判斷, 示意]
related: [btree-vs-lsm, partition-by-key]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 隨機 UUID 與時間有序 ID（UUIDv4 vs UUIDv7 / Snowflake）

> 隨機 UUIDv4 讓寫入散在整棵 B Tree，目標頁多半不在記憶體、每次寫入先讀硬碟；UUIDv7 與 Snowflake 把時間戳放在最前面，ID 一直變大、寫入集中在最右邊的熱頁，同時保留各機器自己產生 ID 的好處

## 重點
- 系統常在寫入前就要 ID、不想每次問 DB；UUID 任何機器都能產生，但 v4 完全隨機，主鍵 B Tree 的寫入就散在整棵樹 {討論結論}
- 隨機 key 的代價依重要性：隨機讀（目標頁不在記憶體，每次寫入先讀硬碟）是主因，其次隨機寫，page split 是次要 {討論結論}
- 「隨機會平均分散負擔」是誤解：同一棵 B Tree 的頁共用同一塊記憶體，寫入要集中在少數熱頁才留得住；整個 index 放得進記憶體時隨機 key 幾乎沒差 {討論結論}
- UUIDv7（RFC 9562）：48 位元 Unix 毫秒時間戳在前，文字形式可直接按字典序排；RFC 說時間有序 UUID 的 B Tree locality 比隨機好，差異可達一個數量級以上 {官方文件}
- Snowflake（Twitter，2010）：64 位元 = 1 位元 0 + 41 位元毫秒時間戳 + 10 位元機器 ID + 12 位元序號；每毫秒每台最多 4096 個、最多 1024 台 {第三方}{討論結論}

## 細節
- 示意計算：1000 個 leaf page、每頁 4 key、記憶體放 10 頁、插入 1000 筆；順序 key 讀硬碟約 0 次，隨機 key 約 990 次（命中率 1%）；未算 split 與上層節點 {示意}
- 順序 key 的舊頁保持全滿；隨機 key split 後兩頁各約半滿，index 變大 {討論結論}
- UUIDv7 同一毫秒內預設不保證順序（時間戳後是隨機位元），規格有選用的計數器 {官方文件}{討論結論}
- Snowflake 要注意機器 ID 重複與時鐘倒退（既有知識，未查證）{我的判斷}

| | UUIDv7 | Snowflake |
| --- | --- | --- |
| 長度 | 16 bytes | 8 bytes（bigint） |
| 事先分配 | 不用 | 每台要有不重複的機器 ID |
| 同毫秒順序 | 預設不保證 | 序號保證遞增 |

## 在設計中怎麼用
- 新表主鍵要在應用端產生時，預設用 UUIDv7；要 64 位元整數且能管理機器 ID 時用 Snowflake（Claude 的建議，使用者未選）{我的判斷}
- 這是單一 B Tree 的寫入熱點問題；要把寫入分到多台機器，反而要分散 key（[[partition-by-key]]）{我的判斷}

## 未解與衝突
- 未查：Snowflake 時鐘倒退怎麼處理；PostgreSQL 等 DB 對 UUIDv7 的內建支援 {討論結論}

## 相關
- [[btree-vs-lsm]]：B Tree 的頁與寫入成本
- [[partition-by-key]]：跨機器時刻意分散 key

---
source_project: AI new tech & studies
source_file: claude/session-next-page-recommendation-pattern.md
title: 用 session 紀錄推薦下一頁：提案
first_exported: 2026-12-19
updated: 2026-12-19
---
---
name: session-next-page-recommendation-pattern
aliases: [next-page 推薦, session-based 推薦, co-visitation, 看完這頁接著看哪頁, llm-wiki 推薦系統, 共同瀏覽計數]
date: 2026-12-16
sources: [OpenViking 檢索與 L0/L1 改善提案討論, 2026-12-16]
related: [[openviking-retrieval-concepts]], [[openviking-concepts]], [[dream-knowledge-pipeline-pattern]], [[Ontology 與 Knowledge Graph 指南]]
---

# 用 session 紀錄推薦下一頁：提案

## 一句話版本

用 session 紀錄，數「看完 A 之後，接著看 B」的次數。有人查到 A 時，推薦次數最高的 B。

這是使用者的提案，討論中，尚未實作。

## 為什麼需要它（why）

- llm-wiki 的 `link` 是人或 LLM 寫的「應該相關」。
- session 紀錄是「實際上接著看了什麼」。
- 兩者不同，可以互補。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| session-based next-item recommendation | 用瀏覽順序預測下一個項目。`[未查證]`（一般知識） |
| co-visitation 計數 | 最簡單的做法：數 A 之後接 B 的次數。`[未查證]`（一般知識） |
| 轉移表 | 每個頁面 A 後面，各頁面 B 出現幾次 |
| `link()` / `relations()` | OpenViking 的有方向關係與查詢。見 [[openviking-retrieval-concepts]] |

## 怎麼運作（how）

Step 1：從每個 session 取出看過的頁面順序。
Step 2：對每一對相鄰頁面 A→B，累計次數，得到轉移表。
Step 3：有人查到 A 時，列出次數最高的 B。

小例子（示意）：
- 輸入：三個 session，`[A,B]`、`[A,B]`、`[A,C]`。
- 轉移表：A→B 有 2 次，A→C 有 1 次。
- 輸出：看完 A，推薦 B（67%），其次 C（33%）。

## 決定與規則

- `[建議]` 內部系統使用者少，「多數人」的計數會很稀疏。可以把 agent 的 session 也算進去，資料量大很多。
- `[建議]` 只取答案被判定正確的 agent session。否則會學到 agent 走錯的路。
- `[建議]` 結果可以用 `link()` 寫成關係，reason 寫「co-visited N 次」。
- `[待決]` OpenViking 的搜尋會不會用 relations 還不確定。所以先當成 agent 呼叫 `relations()` 時的線索。

## 容易搞錯

- 計數只反映「接著看了」，不代表「看了有幫助」。
- 人的 session 與 agent 的 session 行為不同。合併前要分開看。
- 熱門頁面可能永遠排第一。這會讓新頁面難被推薦。`[未查證]`（一般知識，下一步要學）

## 待決與下一步

- `[待決]` 一個 session 怎麼切：以對話為單位，還是以時間為單位？
- `[待決]` 轉移表要存在哪裡：OpenViking 的 relation，還是另外的表。
- `[待決]` agent session 要怎麼判定「答案正確」。
- 下一步：學 co-visitation 計數怎麼把 session 變成轉移表，以及怎麼處理熱門偏差。

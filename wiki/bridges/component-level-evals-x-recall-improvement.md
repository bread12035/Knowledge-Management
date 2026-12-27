---
id: component-level-evals-x-recall-improvement
title: 分段測試 ↔ 檢索漏文件的診斷（Component-level evals × Recall improvement）
type: bridge
summary: 兩邊都先診斷「壞在哪裡」再選修法：分段測試先找出是 retrieval、generation 還是 tool call 壞了，檢索側再用 Recall@k 判斷是 index 沒記下還是說法接不到；修錯地方的成本比診斷高
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/ai-evals-component-level-concepts.md#怎麼運作（how）, raw/ai-new-tech/ai-evals-component-level-concepts.md#容易搞錯 / 失敗診斷, raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#決定與規則, raw/system-design/db-study-hybrid-search-recall-improvement-methods-comparison.md#容易搞錯]
evidence: [原文, 討論結論, 我的判斷]
related: [component-level-evals, recall-improvement, error-analysis-loop]
status: active
created: 2026-12-27
last_dreamed: 2026-12-27
review_count: 0
next_review: 2027-01-03
---
# 分段測試 ↔ 檢索漏文件的診斷

> 兩邊都先診斷「壞在哪裡」再選修法：分段測試先找出是 retrieval、generation 還是 tool call 壞了，檢索側再用 Recall@k 判斷是 index 沒記下還是說法接不到；修錯地方的成本比診斷高

## 對照
| | AI new tech：[[component-level-evals]] | System design：[[recall-improvement]] |
| --- | --- | --- |
| 解決的問題 | 答案錯了但不知道哪一段錯，常常去改 prompt {討論結論} | 文件沒被找到，常常直接換 embedding model {討論結論} |
| 機制 | 依序看 retrieval → generation → tool call，記下第一個壞的段落 {討論結論} | 先量 Recall@k，把漏掉的分成字不同、意思接不到、要跨文件 {討論結論} |
| 代價 / 限制 | 要存完整 trace 與中間結果 {我的判斷} | 要有 golden queries 與標好的相關文件 {我的判斷} |

## 共同原理
- 先定位、再修：例 B1 是 retrieval 拿錯文件、generation 照著回答，該修檢索不是 prompt；同樣地 chunk 太大把細節抹平時，換 model 沒用 {原文}{討論結論}
- 兩頁接在一起就是一條診斷路徑：分段測試判定 retrieval 壞了 → Recall@k 判定是哪一種洞 → 選最便宜的修法 {我的判斷}

## 差異
- 粒度：分段測試看單筆 trace 的段落；Recall@k 看一批查詢的比例 {我的判斷}
- 修法的排序：分段測試只說修哪一段；recall 側還依成本排序（更完整 → 多入口 → 換 model → fine-tune）{討論結論}

## 在設計中怎麼用
- RAG 答錯時，先用 [[component-level-evals]] 分段；歸到 retrieval 的案例再用 [[recall-improvement]] 分類，計數後先修最多的一類（[[error-analysis-loop]] 的計數排序）{我的判斷}

## 相關
- [[component-level-evals]]：哪一段壞了
- [[recall-improvement]]：檢索壞了之後的分類與修法
- [[error-analysis-loop]]：分類、計數、排序

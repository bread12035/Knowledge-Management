---
id: injected-context-x-cache-invalidation
title: 常駐層的錯誤擴散 ↔ Cache 分層與失效
type: bridge
summary: 兩邊都是「從 source 衍生、放在讀取端附近的複本」；越靠近讀取端越快、影響越廣、越難修，所以要小、要有失效機制，source 變了就整批重建而不是就地修補
domains: [ai-new-tech, system-design]
sources: [raw/ai-new-tech/anthropic-agent-memory-guide.md#5, raw/ai-new-tech/contextualize-faq-index-plan.md#6, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#3, raw/system-design/cache-invalidation-stampede-penetration-layers-pattern.md#7]
evidence: [原文, 討論結論, 我的判斷]
related: [injected-context, cache-invalidation, contextual-chunk-index, dreaming, single-source-of-truth, dimension-reduction]
status: active
created: 2026-11-29
last_dreamed: 2026-12-13
review_count: 1
next_review: 2026-12-20
---
# 常駐層的錯誤擴散 ↔ Cache 分層與失效

> 兩邊都是「從 source 衍生、放在讀取端附近的複本」；越靠近讀取端越快、影響越廣、越難修，所以要小、要有失效機制，source 變了就整批重建而不是就地修補

## 對照
| | AI new tech：[[injected-context]] | System design：[[cache-invalidation]] |
| --- | --- | --- |
| 解決的問題 | 每個 session 都要用的關鍵規則，不想每次搜尋 {原文} | 讀多寫少的資料，不想每次查 DB {討論結論} |
| 機制 | 每個 session 開頭載入一小批筆記與指標；dreaming 把細節往下搬、把關鍵內容往上提 {原文} | 從 DB 回填到 Redis、pod 記憶體、CDN、瀏覽器；DB 更新後刪 cache {討論結論} |
| 代價 / 限制 | 錯的筆記被帶進每個 session；越長越不被遵守 {原文} | 舊值最久留一個 TTL；靠近使用者的層刪不到 {討論結論} |

## 共同原理
- 衍生複本不是 source：錯了回 source 重建，不手改複本（PRIMER 由 wiki 整理、wiki 由 raw 整理；cache 由 DB 回填）{我的判斷}
- 越靠近讀取端，命中越快、影響範圍越大、越難收回：injected context 影響所有 session，browser cache 只能等 TTL 或換網址 {原文}{討論結論}
- 所以靠近讀取端的層要小、壽命要短或能整批替換：PRIMER 有字數上限且每週重寫；靠近使用者的 cache 用短 TTL 或版本化網址 {我的判斷}
- 失效用「刪掉重建」比「就地更新」安全：cache 刪除避免並行更新順序錯亂；note 在 raw 變更時整份重產；chunk 的 context 與問題在文件變更時整批重產（[[contextual-chunk-index]]）{討論結論}{我的判斷}

## 差異
- Cache 的內容和 source 一模一樣，只是位置不同；injected context 是經 LLM 篩選、壓縮過的內容，錯誤可能是整理時產生的，不只是過期 {我的判斷}
- Cache 有 TTL 自動兜底；injected context 沒有自動過期，要靠 [[dreaming]] 定期對照下層重寫 {我的判斷}
- Cache 失效的觸發點明確（DB 寫入）；記憶的「source 變了」常常是環境變了、沒有事件可以觸發 {原文}{我的判斷}

## 在設計中怎麼用
設計任何衍生層（cache、摘要、常駐 prompt、預先產生的索引欄位）時，回答：
- 它的 source 是哪一層？錯了從哪裡重建？
- 有幾份？每份怎麼失效？
- 最久可以舊多久？沒有 TTL 的話，誰定期重建？
- 它被多少讀取者用？影響越廣越要小、越要有檢查。

## 相關
- [[injected-context]]、[[cache-invalidation]]：兩端的細節
- [[contextual-chunk-index]]：文件變更時衍生欄位整批重產
- [[dreaming]]：沒有 TTL 的記憶靠定期重整
- [[single-source-of-truth]]：複本可重建、不回寫
- [[dimension-reduction]]：PCA 重新 fit 就要整批重建向量索引

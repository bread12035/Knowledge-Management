---
source_project: system design & code style
source_file: claude/web-game-client-storage-cache-save-concepts.md
title: 網頁遊戲：檔案和進度放在哪裡
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: web-game-client-storage-cache-save-concepts
aliases: [網頁遊戲存檔, localStorage, 瀏覽器快取, HTTP cache, Cache API, storage vs memory, 快閃記憶體, web game save]
date: 2026-12-23
sources: ["網頁遊戲存檔、快取與渲染討論, 2026-12-23"]
related: [[cache-invalidation-stampede-penetration-layers-pattern]]
---

# 網頁遊戲：檔案和進度放在哪裡

## 一句話版本
遊戲檔案的正本在伺服器，手機只留副本。進度常常只在手機，清掉就找不回來。

## 為什麼需要它（why）
重新整理網頁後，記憶體裡的資料會消失。每次都重新下載，開遊戲很慢。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| Storage（儲存空間） | 斷電後資料還在。iPhone 用 NAND flash（快閃記憶體），不是會轉的硬碟 |
| Memory（記憶體） | DRAM。遊戲執行時才用。關掉分頁就沒了 |
| localStorage | 你的程式寫入的小量文字，例如進度 |
| HTTP cache（瀏覽器快取） | 瀏覽器自動保存下載過的檔案。程式控制不了 |
| Cache API | 存檔案。由你的程式決定存什麼、刪什麼 |
| IndexedDB | 瀏覽器裡容量較大的資料儲存區 |
| Service Worker | 在網頁和網路之間攔截請求的小程式。可做離線遊玩 |
| Quota | 一個網站最多能用的空間 |

快取像影印本，正本在伺服器。localStorage 像手寫筆記，只有一份。不同點：兩者都由瀏覽器管理，都可能被清掉。

## 怎麼運作（how）
- Step 1：打開遊戲。儲存空間有 `skeleton.png` 就直接用，沒有就從伺服器下載。
- Step 2：從 localStorage 讀進度，例如 `{"level":3}`。
- Step 3：圖和進度載入記憶體。圖再傳給 GPU。
- Step 4：過關時，把 `{"level":4}` 寫回 localStorage。

只在重要時刻存檔，例如過關。不要每一幀寫入。

## 容量與清除
- `[未查證]` localStorage 約 5 MB。
- `[未查證]` HTTP cache 沒有固定容量，瀏覽器依剩餘空間決定。
- `[已查證]` Safari 這類瀏覽器，單一網站最多約可用總磁碟 60%（[MDN](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)）。這是上限，不是保證。
- 用 `navigator.storage.estimate()` 查 `usage` 和 `quota`。
- `[已查證]` Safari 對程式可寫入的儲存區有 7 天上限（[web.dev](https://web.dev/articles/storage-for-the-web)）。長期沒使用該網站，進度可能被清掉。
- `[未查證]` 「加入主畫面」可降低上述風險。

## 決定與規則
- `[建議]` 只有一份的資料，要想好備份。
- `[建議]` 換裝置接著玩、排行榜、防改分數，需要後端。

## 容易搞錯 / 失敗診斷
- 以為快取在 memory → 其實在 storage。memory 只在遊戲執行時使用。
- 以為只有遊戲檔案會被清掉 → localStorage 進度也會。
- 更新後玩家仍看到舊圖 → 快取保存太久，或 Service Worker 沒換版 → 快取加版本號。

## 待決與下一步
- 下一步：雲端存檔。要先想：兩台裝置進度不同時，保留哪一份。
- 之後可學：Cache-Control、Eviction、PWA。

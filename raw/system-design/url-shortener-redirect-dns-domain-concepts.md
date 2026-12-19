---
source_project: system design & code style
source_file: claude/url-shortener-redirect-dns-domain-concepts.md
title: 短網址與轉址（URL shortener 與 redirect）
first_exported: 2026-12-20
updated: 2026-12-20
---
---
name: url-shortener-redirect-dns-domain-concepts
aliases: [短網址, URL shortener, 轉址, redirect, 短代碼, short code, Location header]
date: 2026-12-14
sources: [短網址與轉址對話（system design & coding style Project）, 2026-12-14]
related: [[onprem-to-gcp-traffic-flow-dns-proxy-gateway-mesh-pattern]], [[system-design-component-cheatsheet]]
---

# 短網址與轉址（URL shortener 與 redirect）

## 一句話版本

短網址（URL shortener）把長網址換成短代碼。使用者點短網址時，伺服器用轉址（redirect）把瀏覽器送到長網址，並在途中數一次點擊。

## 為什麼需要它（why）

- 長網址難輸入。貼進簡訊或 QR code 很佔位置，也可能被截斷。
- 分享者想知道「哪個管道帶來幾次點擊」。目的地伺服器分不出來（見「容易搞錯」）。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| 短網址 | `https://s.co/aB3x` 這種短連結 |
| 短代碼（short code） | 路徑裡的 `aB3x`。一小段隨機字元，是對照表的 key |
| 對照表 | 短代碼 → 長網址，另記點擊次數 |
| 轉址（redirect） | 伺服器不回網頁，只回「請改去另一個網址」。瀏覽器自動跳過去 |
| 狀態碼 301 / 302 | 轉址碼。放在回應裡，告訴瀏覽器這是轉址 |
| Location 標頭（header） | 回應裡的附加資訊，寫著要去的長網址 |
| DNS | 把網域換成 IP 的電話簿 |

類比：公司總機。

| 總機 | 短網址 |
|---|---|
| 總機號碼 | 網域（`s.co`） |
| 分機 | 短代碼 |
| 查分機表 | 查對照表 |
| 「請改打這支手機」 | 轉址 |

哪裡不一樣：總機轉接後，通話還會經過總機。轉址是伺服器只回一句話就結束，之後瀏覽器直接連長網址。

## 怎麼運作（how）

例子：朋友點 `https://s.co/aB3x`，對照表裡是 `https://shop.com/p/12345?utm=ad`。

- Step 1（建立）：使用者貼上長網址。伺服器產生短代碼，存進對照表。輸出：`https://s.co/aB3x`。
- Step 2（找伺服器）：瀏覽器取出網域 `s.co`，問 DNS。DNS 回一個 IP，例如 `203.0.113.5`（文件用的範例 IP）。
- Step 3（請求）：瀏覽器連到這個 IP，送出 `GET /aB3x`。
- Step 4（查表並回轉址）：伺服器查表，點擊數加 1，回 302 加 `Location: https://shop.com/p/12345?utm=ad`。沒有網頁內容。
- Step 5（跳轉）：瀏覽器再問 DNS 查 `shop.com`，再發一次請求。網址列變成長網址，商品頁顯示出來。

## 網域與 DNS 的角色

- 網域決定「點擊先送到誰那裡」。短網址用自己的網域，點擊才會先到短網址伺服器，才能計數。
- DNS 只做「網域換 IP」。它看不到路徑 `/aB3x`。
- DNS 結果會被快取（cache，暫存）。所以 DNS 查詢次數不等於點擊次數。
- 一次點擊的路徑上，DNS 出現兩次：`s.co` 一次，`shop.com` 一次。
- 「短」有兩個來源：短網域加短代碼。
- DNS 不在資料路徑上，只回答「對方在哪」。同一觀念見 [[onprem-to-gcp-traffic-flow-dns-proxy-gateway-mesh-pattern]]。

## 相關技術比較

比較角度：使用者怎麼被送到另一個地方。

| 技術 | 做法 | 網址列 |
|---|---|---|
| Redirect（轉址） | 瀏覽器自己跳 | 會變 |
| Reverse proxy（反向代理） | 伺服器代跑 | 不變 |
| DNS | 網域換 IP，不看路徑 | 不變 |

- `[建議]` 想縮短連結並統計點擊：用短網址。
- `[建議]` 想讓舊網址自動指向新網址：直接用 redirect，不需要短代碼。
- `[建議]` 想讓使用者看到同一個網址，內部卻送到不同伺服器：用 reverse proxy。
- `[建議]` 想把整個網域換到另一台機器：改 DNS。

## 決定與規則

- `[建議]` 想分管道統計：每個管道產生不同的短代碼，各自計數。例：簡訊 `aB3x`，Facebook `cD4y`。
- 這次沒有 `[決定]`。

## 容易搞錯

- 誤解：「長網址的伺服器不知道有人點過。」
  - 更正：目的地伺服器（例如 shop.com）看得到每次來訪，會記在伺服器日誌（access log）。`[未查證]`
  - 它分不出這次來訪是從哪個分享管道來的。三個管道送來的請求長得一樣。
  - 分享者通常也拿不到對方的日誌。
  - 短網址的價值：點擊必經過短網址伺服器，所以能依短代碼分管道計數。
- 誤解：「DNS 能數點擊。」
  - 更正：DNS 看不到路徑，結果又會被快取。

## 待決與下一步

- `[待決]` 短代碼怎麼產生，怎麼避免重複。
- `[待決]` 301 與 302 的差別。這次沒有展開。
- `[待決]` 對照表存在哪裡、欄位怎麼設計。這次沒有討論。
- 下一步：短代碼的產生與去重。

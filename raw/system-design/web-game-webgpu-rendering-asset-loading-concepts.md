---
source_project: system design & code style
source_file: claude/web-game-webgpu-rendering-asset-loading-concepts.md
title: 網頁遊戲：渲染與素材載入
first_exported: 2026-12-27
updated: 2026-12-27
---
---
name: web-game-webgpu-rendering-asset-loading-concepts
aliases: [WebGPU, 網頁遊戲渲染, game loop, texture, sprite sheet, 素材載入, survivor 類遊戲]
date: 2026-12-23
sources: ["網頁遊戲存檔、快取與渲染討論, 2026-12-23"]
related: [[web-game-client-storage-cache-save-concepts]]
---

# 網頁遊戲：渲染與素材載入

## 一句話版本
畫面不用存，只存狀態。JavaScript 管邏輯，GPU 負責畫。

## 為什麼需要它（why）
3D 或大量物件的畫面，每一幀要算很多東西。GPU 能同時處理很多小工作。

## 它是什麼（what）

| 名詞 | 白話 |
|---|---|
| State | 描述遊戲現況的少量資料 |
| Rendering | 讀 state，畫出畫面 |
| Canvas | 網頁上的畫布 |
| WebGPU | 讓 JavaScript 指揮 GPU 的介面 |
| Shader | 在 GPU 上跑的小程式，WebGPU 用 WGSL 寫 |
| Texture | 放在 GPU 記憶體裡的圖 |
| Sprite sheet | 多個動作畫格排在一張大圖上 |

## 怎麼運作（how）

### 一幀
- Step 1：JavaScript 更新 state，例如滑板 `x = 10` 變 `x = 11`。用 `requestAnimationFrame` 重複。
- Step 2：把 `x = 11` 傳給 GPU。
- Step 3：Shader 算出位置和顏色。
- Step 4：GPU 畫到 Canvas。

### 載入素材
- Step 1：`fetch` 下載圖檔。
- Step 2：`createImageBitmap` 解碼。
- Step 3：上傳成 texture。
- Step 4：每幀只畫需要的那一格。

例子：`skeleton.png` 寬 256、高 64，有 4 格。第 3 格的起點 x = 2 × 64 = 128。100 隻骷髏可共用一張 texture。

## 決定與規則
- `[建議]` 做遊戲先用 Three.js 或 Babylon.js，不直接寫 WebGPU。
- `[建議]` 小型 2D 遊戲用 Canvas 就夠。
- `[建議]` 偵測不到 `navigator.gpu` 時，改用 WebGL 或顯示提示。
- `[建議]` 不要用 Diablo 2 原版素材公開發布（版權屬 Blizzard）。改用自製或授權允許的素材。
- `[已查證]` Chrome、Edge、Firefox、Safari 都已支援 WebGPU，部分平台仍不完整（[web.dev，2025-11](https://web.dev/blog/webgpu-supported-major-browsers)）。

## 容易搞錯 / 失敗診斷
- 120 Hz 螢幕上遊戲跑太快 → 移動量沒乘 delta time（兩幀之間經過的時間）。
- 以為圖檔小，記憶體就小 → 解碼後約 寬 × 高 × 4 bytes。2048×2048 約 16 MB。
- iPhone 分頁自己重新載入 → 可能是解碼後的圖太多，記憶體不夠。
- survivor 類遊戲卡頓 → `[未查證]` 瓶頸常在繪圖指令數和碰撞計算。

## 待決與下一步
- 下一步：Game Loop 與 delta time。
- 之後可學：Render Pipeline、Instancing、Texture Compression（例如 ASTC）。

---
id: shared-model-pvc
title: 用 RWX PVC 共用大模型檔（Shared model PVC）
type: pattern
summary: 大模型由一個 Job 從 MinIO 下載一次到 ReadWriteMany 的 PVC，多個 Pod 唯讀掛載共用；省下載次數與磁碟空間，但每個 Pod 的 memory 仍要各放一整份
domains: [system-design]
sources: [raw/system-design/k8s-pvc-shared-model-mount-concepts.md#1, raw/system-design/k8s-pvc-shared-model-mount-concepts.md#3, raw/system-design/k8s-pvc-shared-model-mount-concepts.md#4, raw/system-design/k8s-pvc-shared-model-mount-concepts.md#5, raw/system-design/k8s-pvc-shared-model-mount-concepts.md#6]
evidence: [討論結論, 我的判斷]
related: [single-source-of-truth, single-writer]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# 用 RWX PVC 共用大模型檔（Shared model PVC）

> 大模型由一個 Job 從 MinIO 下載一次到 ReadWriteMany 的 PVC，多個 Pod 唯讀掛載共用；省下載次數與磁碟空間，但每個 Pod 的 memory 仍要各放一整份

## 重點
- Pod 會重啟、換節點，Pod 內建磁碟跟著消失；PVC 申請的磁碟在 Pod 外，資料還在 {討論結論}
- 每個 Pod 啟動都從 MinIO 下載 20GB 模型：下載很多次、啟動很久、網路與 MinIO 受壓；目標是下載一次、多個 Pod 共用 {討論結論}
- PV 是真正的磁碟、PVC 是申請單、Pod 只認 PVC；StorageClass 決定磁碟種類，PVC 依它自動建 PV {討論結論}
- accessMode：RWO 一次一個節點讀寫、ROX 多節點唯讀、RWX 多節點讀寫；一般雲端區塊磁碟通常只支援 RWO，RWX 要靠 NFS、CephFS 或雲端檔案服務 {討論結論}
- PVC 是磁碟不是 memory：3 個 Pod 共用 20GB 模型，磁碟 20GB，memory 是 3 × 20GB；PVC 省的是下載與磁碟，不省 memory {討論結論}

## 細節
**流程** {討論結論}：建 RWX PVC `model-cache`（請求容量大於模型，例 20GB 模型請求 `30Gi`）→ 一次性 Job 用 `minio/mc` 執行 `mc mirror` 寫入 → Deployment 的 Pod 唯讀掛載到 `/models`。

- MinIO 連線資訊放在 Secret（例 `minio-credentials`），用 `envFrom.secretRef` 注入，不寫在 YAML {討論結論}
- 只有下載 Job 可寫；推論 Deployment 在 `volumeMounts` 與 `persistentVolumeClaim` 都設 `readOnly: true` {討論結論}
- `resources.requests.memory` 要放得下整個模型（例 20GB 模型設 `24Gi`）{討論結論}
- Job 要先跑完再起 Deployment，否則 Pod 找不到檔案；StorageClass 不支援 RWX 時 PVC 會一直 `Pending` {討論結論}

## 在設計中怎麼用
- MinIO 是原始來源（[[single-source-of-truth]]），PVC 是 Pod 旁邊的共用副本；只有下載 Job 寫入，是 [[single-writer]] 的形式 {討論結論}{我的判斷}
- 換新版模型寫到新資料夾（例 `/models/qwen-v2`），再讓 Pod 改指向新路徑，不覆蓋正在使用的檔案；和 release + pointer 同一個想法 {討論結論}{我的判斷}
- 先確認 StorageClass 支援哪些 accessMode {討論結論}

## 未解與衝突
- 未比較：每個 Pod 啟動時下載（`initContainer`）、共用 RWX PVC、直接掛載 MinIO（S3 FUSE）三種方式 {討論結論}

## 相關
- [[single-source-of-truth]]：來源與可重建複本；新版寫新資料夾再切換
- [[single-writer]]：只有下載 Job 寫入

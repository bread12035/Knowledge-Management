---
raw: raw/system-design/k8s-pvc-shared-model-mount-concepts.md
raw_sha256: 2e4d6a37cc98ccb88c125f575897fb8ddea4dda6c19263af5cb035ce1b7df388
source: system-design
title: K8S PVC 概念與「模型從 MinIO 下載到 PVC，多個 Pod 共用」範例
generated: 2026-12-13
---
# K8S PVC 概念與「模型從 MinIO 下載到 PVC，多個 Pod 共用」範例（note）

## 一句話
PVC 是放在 Pod 外的磁碟申請單；大模型由一個 Job 從 MinIO 下載一次到 RWX 的 PVC，多個 Pod 唯讀掛載共用，省下載次數與磁碟空間，但每個 Pod 的 memory 仍要各放一整份模型。

## 主張
證據標記對照：原文是與 Claude 問答整理的學習筆記，沒有證據標記，一律標 {討論結論}；原文未標任何使用者決定。20GB、3 個 Pod、`30Gi`、`24Gi`、`models/qwen`、`model-cache` 等是教學示意值。

### §1–2 一句話版本與 Why
- Pod 會重啟、會換節點，Pod 內建的磁碟會跟著消失；PVC 申請的磁碟放在 Pod 外，Pod 消失後資料還在 {討論結論} (§1)
- 多個 Pod 共用同一塊磁碟，PVC 要用 `ReadOnlyMany` 或 `ReadWriteMany`，且儲存系統要支援 {討論結論} (§1)
- 大檔（例如 20GB 模型）若每個 Pod 啟動都從 MinIO 下載，會下載很多次、啟動等很久、網路與 MinIO 受壓；目標是下載一次、多個 Pod 共用 {討論結論} (§2)

### §3 What：PV、PVC、StorageClass、accessMode
- `PV` 是真正的磁碟；`PVC` 是申請單（多大、怎麼存取）；Pod 只認 PVC、不認 PV {討論結論} (§3)
- `StorageClass` 是磁碟的種類與來源（NFS、CephFS、雲端檔案服務），PVC 依它自動建立 PV；沒有 StorageClass 就建不出來 {討論結論} (§3)
- `accessMode` 決定幾個節點可同時掛載與能否寫：RWO 一次一個節點可讀寫（一對一）、ROX 多節點唯讀、RWX 多節點可讀寫（一對多） {討論結論} (§3.1)
- 一般雲端區塊磁碟（block disk）通常只支援 RWO；RWX 要靠共用檔案系統（NFS、CephFS、雲端檔案服務） {討論結論} (§3.1)
- 用 PVC 前先確認所用 `StorageClass` 支援哪些 accessMode {討論結論} (§3.1)

### §3.2 常見誤解的更正：PVC 是磁碟，不是 memory
- 原文更正了一個誤解：PVC 是磁碟（放檔案），不是 memory；memory 是 Pod 執行時放正在使用資料的工作空間 {討論結論} (§3.2)
- Pod 讀檔時把 PVC 內容複製到自己的 memory，PVC 裡的檔案仍在；模型跑在 GPU 上時載入位置是 GPU memory {討論結論} (§3.2)
- 3 個 Pod 共用 20GB 模型：磁碟用 20GB（1 份共用），memory 用 3 × 20GB（每個 Pod 各 1 份） {討論結論} (§3.2)
- PVC 省的是下載次數與磁碟空間，不省 memory；每個 Pod 的 memory 要放得下整個模型 {討論結論} (§3.2)

### §4 How：MinIO → PVC → 多個 Pod
- 流程：建立 RWX PVC `model-cache` → 一次性 `Job` 從 MinIO 下載模型寫入 PVC → Deployment 的多個 Pod 唯讀掛載 `model-cache` 到 `/models` → 各 Pod 載入模型到自己的 memory 開始推論 {討論結論} (§4 Step 1–4)
- 例：MinIO `models/qwen` 20GB，Job 下載一次、3 個 Pod 掛載同一個 PVC，磁碟只用 20GB（不是 60GB），新 Pod 啟動不用等下載 {討論結論} (§4)

### §5 範例 YAML
- PVC 設 `accessModes: ["ReadWriteMany"]`、`storageClassName` 指向支援 RWX 的 StorageClass，請求容量要大於模型（例：模型 20GB 請求 `30Gi`） {討論結論} (§5.1)
- 下載 Job 用 `minio/mc` image 執行 `mc alias set` 再 `mc mirror src/models/qwen /models/qwen`，`backoffLimit: 2`、`restartPolicy: OnFailure` {討論結論} (§5.2)
- MinIO 連線資訊放在名為 `minio-credentials` 的 Secret，以 `envFrom.secretRef` 注入 `MINIO_ENDPOINT`、`MINIO_ACCESS_KEY`、`MINIO_SECRET_KEY`，不寫在 YAML 裡 {討論結論} (§5.2)
- 只有下載 Job 用可讀寫掛載；推論 Deployment 在 `volumeMounts` 與 `persistentVolumeClaim` 都設 `readOnly: true`，Pod 不會改到模型檔 {討論結論} (§5.2, §5.3)
- Deployment 的 `resources.requests.memory` 要放得下整個模型（例：20GB 模型設 `24Gi`），數字依模型大小調整 {討論結論} (§5.3)

### §6 注意事項
- PVC 要先有模型 Pod 才能載入：Job 要先跑完再起 Deployment，Pod 先起會找不到檔案 {討論結論} (§6)
- `StorageClass` 不支援 RWX 時，PVC 會一直停在 `Pending` {討論結論} (§6)
- MinIO 是原始來源，PVC 是 Pod 旁邊的共用副本 {討論結論} (§6)
- 換新版模型時寫到新資料夾（例如 `/models/qwen-v2`），再讓 Pod 改指向新路徑；不要直接覆蓋正在使用的檔案 {討論結論} (§6)

### §7 下一步
- 未定：比較三種把模型放進 Pod 的方式——每個 Pod 啟動時下載（`initContainer`）、共用 RWX PVC、直接掛載 MinIO（S3 FUSE） {討論結論} (§7)

## 變更
- （首次產生）

## 候選連結
- single-source-of-truth：MinIO 是唯一原始來源，PVC 是單向產生、可重建的副本；新版寫到新路徑再切換指向，對應「不可變 release + 切換 pointer」
- single-writer：只有下載 Job 可寫 PVC，推論 Pod 全部唯讀掛載
- completion-marker：Job 要先跑完 Deployment 才能起；可延伸為用明確完成信號判斷模型可讀，而不是靠啟動順序或時間
- cache-invalidation / injected-context-x-cache-invalidation：PVC 是放在讀取端附近、從 source 衍生的複本；換版時整批寫新路徑而非就地覆蓋
- pessimistic-lock / versioned-write：「不要覆蓋正在使用的檔案」與多寫入者衝突的關係（較弱）
- ai-new-tech 對應概念：LLM 推論服務的模型權重部署與快取（模型載入時間、GPU memory 容量規劃）；pass-by-reference（大資料留在儲存端，只傳路徑 `--model-path`）
- 可能新頁：`shared-model-volume`（pattern：下載一次、RWX PVC 唯讀共用）或 `k8s-pvc`（concept），以及 §7 三種模型載入方式比較

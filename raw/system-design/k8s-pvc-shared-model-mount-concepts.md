---
source_project: system design & code style
source_file: claude/k8s-pvc-shared-model-mount-concepts.md
title: K8S PVC 概念與「模型從 MinIO 下載到 PVC，多個 Pod 共用」範例
first_exported: 2026-12-06
updated: 2026-12-06
---
# K8S PVC 概念與「模型從 MinIO 下載到 PVC，多個 Pod 共用」範例

> 學習筆記。主題：PVC（PersistentVolumeClaim）是什麼、accessMode 怎麼決定「一對一」或「一對多」，以及在 K8S 上起模型時，怎麼把模型放在 MinIO 和 PVC。
> 來源：與 Claude 的問答整理。包含一個常見誤解的更正（PVC 是磁碟，不是 memory）。

## 1. 一句話版本

- Pod 會重啟，也會換節點。Pod 內建的磁碟會跟著消失。
- PVC 是「我要一塊磁碟」的申請單。磁碟放在 Pod 外面，Pod 消失後資料還在。
- 多個 Pod 要共用同一塊磁碟，PVC 要用 `ReadOnlyMany` 或 `ReadWriteMany`，而且儲存系統要支援。

## 2. Why：要解決什麼問題

- 資料要活得比 Pod 久。
- 有些資料很大，例如模型檔 20GB。
- 如果每個 Pod 啟動都從 MinIO 下載，會下載很多次。每次啟動都要等很久。網路和 MinIO 也有壓力。
- 目標：下載一次，多個 Pod 共用。

## 3. What：用到哪些東西

| 名詞 | 白話 |
|---|---|
| `PV`（PersistentVolume） | 一塊真正的磁碟。由管理員或系統建立。 |
| `PVC`（PersistentVolumeClaim） | 申請單。說「我要多大、怎麼存取」。Pod 只認 PVC，不認 PV。 |
| `StorageClass` | 磁碟的種類與來源（例如 NFS、CephFS、雲端檔案服務）。PVC 依它自動建立 PV。 |
| `accessMode` | PVC 上的欄位。決定幾個節點可以同時掛載，以及能不能寫。 |

類比：PVC 像租儲物櫃的申請單。Pod 是租客。租客搬走，櫃子還在。
不同點：櫃子要有 `StorageClass` 才建得出來。不是自動永遠存在。

### 3.1 accessMode：一對一和一對多

| 模式 | 白話 | 對應 |
|---|---|---|
| `ReadWriteOnce`（RWO） | 一次只能一個節點掛載，可讀寫 | 一對一 |
| `ReadOnlyMany`（ROX） | 多個節點同時掛載，只能讀 | 一對多 |
| `ReadWriteMany`（RWX） | 多個節點同時掛載，可讀寫 | 一對多 |

- 一般雲端區塊磁碟（block disk）通常只支援 RWO。
- RWX 要靠共用檔案系統，例如 NFS、CephFS、雲端的檔案服務。
- 用 PVC 前，先確認你們的 `StorageClass` 支援哪些 accessMode。

### 3.2 常見誤解：PVC 是磁碟，不是 memory

- PVC 是磁碟（disk）。放檔案。
- Memory（RAM）是 Pod 執行時用的工作空間。放正在使用的資料。
- Pod 讀檔時，把 PVC 裡的內容複製到自己的 memory。PVC 裡的檔案還在。
- 如果模型跑在 GPU 上，載入的位置是 GPU memory。

類比：PVC 像教室的書櫃。Memory 像每個人的書桌。3 個小朋友讀同一本書，書櫃只放 1 本，每張書桌上各有 1 本打開的書。

| 項目 | PVC（磁碟） | 每個 Pod 的 memory |
|---|---|---|
| 放什麼 | 模型檔 | 載入後的模型 |
| 份數 | 1 份，大家共用 | 每個 Pod 各 1 份 |
| 例：3 個 Pod、模型 20GB | 磁碟用 20GB | memory 用 3 × 20GB |

所以 PVC 省了「下載次數」和「磁碟空間」。PVC 沒有省 memory。每個 Pod 的 memory 要放得下整個模型。

## 4. How：模型從 MinIO 到多個 Pod

```mermaid
flowchart LR
    M["MinIO<br/>models/qwen"] -->|"Step 1<br/>Job 下載一次"| V["PVC model-cache<br/>RWX 磁碟"]
    V -->|"Step 2<br/>唯讀掛載 /models"| P1["Pod 1"]
    V --> P2["Pod 2"]
    V --> P3["Pod 3"]
    P1 -->|"Step 3<br/>載入"| R1["Pod 1 memory"]
    P2 --> R2["Pod 2 memory"]
    P3 --> R3["Pod 3 memory"]
```

- Step 1：建立 RWX 的 PVC，名字是 `model-cache`。
- Step 2：跑一個 `Job`（一次性任務）。它從 MinIO 下載模型，寫進 `model-cache`。
- Step 3：Deployment 的多個 Pod 都掛載 `model-cache` 到 `/models`，設成唯讀。
- Step 4：Pod 從 `/models` 載入模型到自己的 memory，開始推論。

小例子：

- 輸入：MinIO 的 `models/qwen` 有 20GB。
- 動作：Job 下載一次。3 個 Pod 掛載同一個 PVC。
- 輸出：磁碟只用 20GB（不是 60GB）。新 Pod 啟動時不用等下載。

## 5. 範例 YAML

### 5.1 PVC（RWX）

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: model-cache
spec:
  accessModes: ["ReadWriteMany"]
  storageClassName: <支援 RWX 的 StorageClass>
  resources:
    requests:
      storage: 30Gi
```

### 5.2 Job：從 MinIO 下載一次

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: model-download
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: downloader
          image: minio/mc
          command: ["/bin/sh", "-c"]
          args:
            - |
              mc alias set src "$MINIO_ENDPOINT" "$MINIO_ACCESS_KEY" "$MINIO_SECRET_KEY" &&
              mc mirror src/models/qwen /models/qwen
          envFrom:
            - secretRef: { name: minio-credentials }
          volumeMounts:
            - { name: models, mountPath: /models }
      volumes:
        - name: models
          persistentVolumeClaim: { claimName: model-cache }
```

- `minio-credentials` 是一個 Secret，放 `MINIO_ENDPOINT`、`MINIO_ACCESS_KEY`、`MINIO_SECRET_KEY`。
- 這個 Job 要有寫入權限，所以用可讀寫的掛載。

### 5.3 Deployment：多個 Pod 唯讀共用

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: model-server
spec:
  replicas: 3
  selector:
    matchLabels: { app: model-server }
  template:
    metadata:
      labels: { app: model-server }
    spec:
      containers:
        - name: server
          image: <你的推論服務 image>
          args: ["--model-path", "/models/qwen"]
          resources:
            requests:
              memory: 24Gi        # 要放得下整個模型
          volumeMounts:
            - { name: models, mountPath: /models, readOnly: true }
      volumes:
        - name: models
          persistentVolumeClaim:
            claimName: model-cache
            readOnly: true
```

- `readOnly: true`：Pod 只讀，不會改到模型檔。
- `memory` 的數字依你的模型大小調整。

## 6. 注意事項

- PVC 要先有模型，Pod 才能載入。Job 要先跑完，再起 Deployment。如果 Pod 先起，會找不到檔案。
- RWX 要 `StorageClass` 支援。不支援時，PVC 會一直停在 `Pending`。
- MinIO 的角色是原始來源。PVC 是 Pod 旁邊的共用副本。
- 換新版模型時，建議寫到新資料夾（例如 `/models/qwen-v2`），再讓 Pod 改指向新路徑。不要直接覆蓋正在使用的檔案。

## 7. 下一步

比較三種把模型放進 Pod 的方式：每個 Pod 啟動時下載（`initContainer`）、共用 RWX PVC、直接掛載 MinIO（S3 FUSE）。

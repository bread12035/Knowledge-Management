---
source_project: system design & code style
source_file: claude/git-merge-squash-rebase-ff-comparison.md
title: Git 合併方式：Merge (no-ff) vs Squash vs Rebase + Fast-forward
first_exported: 2026-12-06
updated: 2026-12-06
---
# Git 合併方式：Merge (no-ff) vs Squash vs Rebase + Fast-forward

> 學習筆記。主題：feat branch 要放回 master（或 dev）時，三種合併方式的差別、怎麼選，以及 rebase 常見的誤解。
> 來源：一次由淺入深的問答。順序是三種方式 → 一般建議 → 為什麼 rebase + force push 會壞 → rebase 的方向 → dev / feat 兩條線的圖解。

## 1. 一句話版本

- 三種方式的程式碼結果通常一樣。差別只有一個：**commit history（提交歷史）的長相**。
- **Merge (no-ff)**：新增一個 merge commit，保留分叉。
- **Squash merge**：把 feat 的所有 commit 壓成一個新 commit。
- **Rebase + Fast-forward**：把 feat 的 commit 複製到目標 branch 最新位置後面，再移動指標。歷史是一直線。
- 一般預設選 **Squash**。團隊要求歷史乾淨且 commit 寫得好，才選 Rebase + FF。

## 2. 名詞

| 名詞 | 白話 |
|---|---|
| Commit hash | commit 的身分證號碼。由「內容 + parent + 作者 + 時間」算出。內容一樣、parent 不同，hash 就不同。 |
| Branch（分支） | 貼在某個 commit 上的**標籤**。像書籤。commit 不屬於任何 branch。 |
| Merge commit | 有兩個 parent 的 commit。代表「這裡把兩條線接起來」。 |
| Fast-forward (FF) | 目標 branch 沒有新 commit 時，Git 只把標籤往前移，不建新 commit。 |
| `--no-ff` | 即使可以 fast-forward，也強制建 merge commit。 |
| Rebase（重新接枝） | 把「你這邊獨有」的 commit 複製一份，接到對方最新位置後面。複製品的 hash 是新的。 |
| `--force-with-lease` | 比 `--force` 安全的強制推送。遠端有你不知道的新 commit 時會拒絕。 |

類比：commit 像日記的一頁，branch 像書籤。書籤可以移動，頁面不屬於任何書籤。
不同點：真實的書籤不會在複製頁面時改變頁碼，但 rebase 複製出來的 commit 會有新的 hash。

## 3. 流程對照

共同起點：master 和 feat 都從 B 分出去。master 後來多了 E，feat 有 C、D。

```
master:   A---B---E
               \
feat:           C---D
```

### Merge (no-ff)

指令：`git merge --no-ff feat`

- Step 1：Git 建立 merge commit M，parent 是 E 和 D。
- Step 2：C、D 原樣保留。

```
A---B---E-------M   ← master
     \         /
      C-------D
```

- 優點：歷史完整，看得到「這組 commit 屬於 feat」。revert M 就能整組撤回。
- 缺點：圖形有分叉，歷史比較雜。

### Squash merge

指令：`git merge --squash feat`，然後 `git commit`

- Step 1：Git 把 C + D 的改動壓成一份。
- Step 2：master 多一個新 commit S。

```
A---B---E---S   ← master
(C、D 不在 master 的歷史裡)
```

- 優點：master 乾淨，一個 feature 一個 commit。
- 缺點：C、D 的細節消失。Git 不認為 feat 已合併，合完要刪掉 feat。

### Rebase + Fast-forward

指令：

```
git checkout feat
git rebase master
git checkout master
git merge --ff-only feat
```

- Step 1：rebase 把 C、D 複製成 C'、D'，接在 E 後面。
- Step 2：master 沒有分叉了，fast-forward 只移指標。

```
A---B---E---C'---D'   ← master
```

- 優點：歷史一直線，沒有 merge commit，每個 commit 都保留。
- 缺點：C'、D' 是新 commit。如果 feat 已推到遠端且別人在用，要 force push，會影響別人。

### 對照表

| 方式 | 歷史 | feat 的 commit | 合併點 |
|---|---|---|---|
| Merge (no-ff) | 有分叉 | 保留 | 有 merge commit |
| Squash | 一直線 | 壓成 1 個 | 沒有 |
| Rebase + FF | 一直線 | 保留（hash 會變） | 沒有 |

## 4. 怎麼選

一個判斷問題：**feat 裡的每個 commit 值得留在 master 嗎？**

| 答案 | 選擇 | 原因 |
|---|---|---|
| 不值得（多是 WIP、小修） | Squash | master 乾淨，一個 feature 一個 commit |
| 值得（每個 commit 都清楚、可獨立運作） | Rebase + FF | 一直線，細節又保留 |
| 值得，且要看出「這是一組」 | Merge (no-ff) | 有 merge commit，整組可一次 revert |

實務搭配：

- 個人專案或小團隊：Squash。GitHub / GitLab 的 PR 頁面都內建這個選項。
- 團隊要求歷史很乾淨：Rebase + FF。前提是大家習慣在 feat 上整理 commit。
- 大型功能或長期分支（例如 release branch）：Merge (no-ff)。

## 5. 為什麼 rebase + force push 會讓別人的 branch 壞掉

**原因**：Git 靠 hash 認 commit。Rebase 會產生新 hash。Force push 會把遠端的舊 commit 換成新 commit。別人手上還有舊 commit，Git 就認為兩邊是不同的歷史。

小例子：Alice 和 Bob 都有遠端 `feat`（A-B-C-D）。

- Step 1：Bob 在自己的 D 後面加了 commit F，還沒推。Bob 本機：A-B-C-D-F。
- Step 2：Alice 把 feat rebase 到 master 的 E 後面。C、D 變成 C'、D'。
- Step 3：Alice 做 `git push --force`。遠端變成 A-B-E-C'-D'，舊的 C、D 被丟掉。
- Step 4：Bob 做 `git pull`。Git 看到遠端沒有 C、D，本機沒有 C'、D'，只能嘗試合併。

```
Bob 本機:  A---B---C---D---F-------M
                \              /
                 E---C'---D'--
```

壞在哪裡：

1. 重複的 commit：C 和 C' 內容一樣，但 Git 當成兩個。
2. 假衝突：C 和 C' 改了同樣的行，Git 以為是兩個人改同一處。
3. 舊工作被帶回來：Bob 的 F 蓋在舊的 D 上。Bob 若推回去，被丟掉的 C、D 又回到遠端。

Squash 和 merge 不會有這個問題。它們不改寫舊 commit，只在後面加新 commit。

實務規則：

- 還沒推出去的 commit：隨便 rebase。
- 已推出去、別人可能在用的 branch：不要 rebase。
- 一定要時：先跟組員講好，並用 `--force-with-lease`。

## 6. Rebase 的方向（容易搞錯）

情境：遠端和本機都是 A-B。本機從 B 開了 feature（commit C）。master 繼續走成 A-B-D-E-F，並已推到遠端。

**常見的錯誤想法**：把 master 的 D、E、F 改寫成 D'、E'、F'，再接 C。

```
A---B---D'---E'---F'---C     ← 錯
```

這會改寫已推出去的 commit，就是第 5 節的問題。

**正確做法**：在 feature 上執行 `git rebase master`。

- Rebase 複製的是「你站的那一邊獨有」的 commit，也就是 C。
- D、E、F 已經在 master 的歷史裡，Git 不複製，直接沿用。
- 結果是 A-B-D-E-F-C'。D、E、F 的 hash 不變，只有 C 變成 C'。

快速記法：**Rebase 的意思是「我（目前 branch）搬家，搬到對方最新位置後面」。** 被搬家的永遠是你站的那一邊。

對照：

| 被改寫的 commit | 有沒有推出去過 |
|---|---|
| C（變成 C'） | 沒有，只在本機 |
| D、E、F | 有，但沒被改寫 |

只改寫「沒推出去」的 commit，就不會影響別人。

## 7. 圖解：dev 與 feat 兩條 branch（目標是 dev）

起點：dev = A-B-D-E-F，feat = A-B-C。

```
① 起點
dev:   A---B---D---E---F          ← dev
            \
feat:        C                    ← feat

② 在 feat 上 rebase dev（只有 C 被複製）
dev:   A---B---D---E---F          ← dev
                        \
feat:   (舊 C，無人使用)  C'      ← feat

③ 在 dev 上 merge feat（fast-forward，dev 標籤往前移）
dev:   A---B---D---E---F---C'     ← dev, feat
```

指令：

```
git checkout feat
git rebase dev
git checkout dev
git merge --ff-only feat
git push origin dev        # 普通 push，不需要 force
```

為什麼不用 force：遠端的 F 是 C' 的祖先，所以只是往前推。

## 8. 下一步

學 rebase 遇到衝突怎麼辦：C 和 F 改到同一行時，Git 會停下來等你解。要學 `git rebase --continue`、`--abort`，以及怎麼判斷該留哪一邊。

---
id: git-merge-strategies
title: Merge、Squash 與 Rebase + FF（Git merge strategies）
type: concept
summary: 三種把 feat 放回主線的方式程式碼結果通常一樣，差別只在 history；預設 Squash，commit 寫得好且要一直線才 Rebase + FF，要看出一組並整組 revert 才 Merge no-ff；只 rebase 還沒推出去的 commit
domains: [system-design]
sources: [raw/system-design/git-merge-squash-rebase-ff-comparison.md#1, raw/system-design/git-merge-squash-rebase-ff-comparison.md#2, raw/system-design/git-merge-squash-rebase-ff-comparison.md#3, raw/system-design/git-merge-squash-rebase-ff-comparison.md#4, raw/system-design/git-merge-squash-rebase-ff-comparison.md#5, raw/system-design/git-merge-squash-rebase-ff-comparison.md#6]
evidence: [討論結論, 我的判斷]
related: [optimistic-concurrency, km-dreaming-design]
status: active
created: 2026-12-13
last_dreamed: 2026-12-13
review_count: 0
next_review: 2026-12-20
---
# Merge、Squash 與 Rebase + FF（Git merge strategies）

> 三種把 feat 放回主線的方式程式碼結果通常一樣，差別只在 history；預設 Squash，commit 寫得好且要一直線才 Rebase + FF，要看出一組並整組 revert 才 Merge no-ff；只 rebase 還沒推出去的 commit

## 重點
- 判斷只有一個問題：feat 裡的每個 commit 值得留在主線嗎？不值得（多是 WIP）→ Squash；值得 → Rebase + FF；值得且要看出「這是一組」→ Merge (no-ff) {討論結論}
- Commit hash 由內容 + parent + 作者 + 時間算出；rebase 把「你這邊獨有」的 commit 複製到對方最新位置後面，複製品是新 hash {討論結論}
- Rebase 後 force push 已推出去的 branch，手上有舊 commit 的人會遇到重複 commit、假衝突，舊 commit 還可能被推回來；Squash 與 merge 只加新 commit，沒有這個問題 {討論結論}
- 規則：還沒推出去的 commit 可以 rebase；已推出去、別人可能在用的不要 rebase；一定要時先講好並用 `--force-with-lease`（遠端有你不知道的新 commit 時會拒絕）{討論結論}

## 細節
| | Merge (no-ff) | Squash | Rebase + FF |
| --- | --- | --- | --- |
| 指令 | `git merge --no-ff feat` | `git merge --squash feat` + commit | `git rebase master` 再 `git merge --ff-only feat` |
| 形狀 | 有分叉、有 merge commit | 一直線、壓成 1 個 | 一直線、保留（hash 變） |
| 好處 | 整組 revert 一個 merge commit | 一個 feature 一個 commit | 保留每個 commit |
| 代價 | 圖形雜 | 細節消失；Git 不認為 feat 已合併，要刪 feat | 已推出去要 force push |

- Branch 是貼在某個 commit 上、可移動的標籤；merge commit 有兩個 parent；fast-forward 只移標籤不建 commit {討論結論}
- 常見誤解：在 feat 上 `git rebase master` 不會改寫 master 已推出去的 commit，只複製目前 branch 獨有的；記法是「我（目前 branch）搬到對方最新位置後面」{討論結論}
- 合併後推 dev 是普通 push：遠端的 commit 是新 commit 的祖先，只是往前推 {討論結論}

## 在設計中怎麼用
- 個人專案與小團隊用 Squash（PR 頁面內建）；團隊習慣整理 commit 且要乾淨歷史用 Rebase + FF；大型功能或 release branch 用 Merge (no-ff) {討論結論}
- 這個 repo 的 dreaming 推送失敗時用 `git pull --rebase`：只 rebase 自己還沒推出去的 dream commit，不改寫別人的 raw commit，符合上面的規則；這也是 [[optimistic-concurrency]] 的 git 版 {我的判斷}

## 未解與衝突
- 下一步：rebase 遇到衝突時的處理（`--continue`、`--abort`、該留哪一邊）{討論結論}

## 相關
- [[optimistic-concurrency]]：push 被拒、rebase 再 push 是同一個機制
- [[km-dreaming-design]]：本 repo 的 push 與 rebase 重試

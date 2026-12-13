---
raw: raw/system-design/git-merge-squash-rebase-ff-comparison.md
raw_sha256: 6879c71321059df573cd0ec26e656128e528289fa1096f35975577f22706355c
source: system-design
title: Git 合併方式：Merge (no-ff) vs Squash vs Rebase + Fast-forward
generated: 2026-12-13
---
# Git 合併方式：Merge (no-ff) vs Squash vs Rebase + Fast-forward（note）

## 一句話
三種把 feat 放回 master / dev 的方式程式碼結果通常一樣，差別只在 commit history 的長相；預設選 Squash，commit 寫得好且要一直線才選 Rebase + FF，要看出「一組」並可整組 revert 選 Merge (no-ff)；rebase 只改寫還沒推出去的 commit。

## 主張
證據標記對照：原文是一次問答整理成的學習筆記，沒有證據標記，一律標 {討論結論}；A–F、C'、Alice / Bob 等是教學示意的例子。原文的「一般預設選 Squash」是一般建議，未寫明是使用者決定，故不標 {使用者決定}。

### §1 一句話版本
- Merge (no-ff)、Squash、Rebase + Fast-forward 三種方式的程式碼結果通常一樣，差別只在 commit history 的長相 {討論結論} (§1)
- Merge (no-ff) 新增一個 merge commit 並保留分叉 {討論結論} (§1)
- Squash merge 把 feat 的所有 commit 壓成一個新 commit {討論結論} (§1)
- Rebase + FF 把 feat 的 commit 複製到目標 branch 最新位置後面再移動指標，歷史是一直線 {討論結論} (§1)
- 一般預設選 Squash；團隊要求歷史乾淨且 commit 寫得好，才選 Rebase + FF {討論結論} (§1)

### §2 名詞
- Commit hash 由「內容 + parent + 作者 + 時間」算出；內容一樣、parent 不同，hash 就不同 {討論結論} (§2)
- Branch 是貼在某個 commit 上、可移動的標籤；commit 不屬於任何 branch {討論結論} (§2)
- Merge commit 是有兩個 parent 的 commit {討論結論} (§2)
- Fast-forward 是目標 branch 沒有新 commit 時只把標籤往前移、不建新 commit；`--no-ff` 即使可以 fast-forward 也強制建 merge commit {討論結論} (§2)
- Rebase 把「你這邊獨有」的 commit 複製一份接到對方最新位置後面，複製品的 hash 是新的 {討論結論} (§2)
- `--force-with-lease` 在遠端有你不知道的新 commit 時會拒絕，比 `--force` 安全 {討論結論} (§2)

### §3 流程對照
- Merge (no-ff) 指令是 `git merge --no-ff feat`；建立 parent 為 E 與 D 的 merge commit M，C、D 原樣保留 {討論結論} (§3)
- Merge (no-ff) 的好處是看得到「這組 commit 屬於 feat」且 revert M 就能整組撤回；代價是圖形有分叉、歷史較雜 {討論結論} (§3)
- Squash 指令是 `git merge --squash feat` 後再 `git commit`；master 一個 feature 一個 commit，但 C、D 的細節消失 {討論結論} (§3)
- Squash 後 Git 不認為 feat 已合併，合完要刪掉 feat branch {討論結論} (§3)
- Rebase + FF 指令序列：`git checkout feat`、`git rebase master`、`git checkout master`、`git merge --ff-only feat` {討論結論} (§3)
- Rebase + FF 保留每個 commit 且歷史一直線，但 C'、D' 是新 commit；feat 已推到遠端且別人在用時要 force push，會影響別人 {討論結論} (§3)
- 對照：Merge (no-ff) 有分叉、保留 commit、有 merge commit；Squash 一直線、壓成 1 個、沒有合併點；Rebase + FF 一直線、保留（hash 會變）、沒有合併點 {討論結論} (§3 對照表)

### §4 怎麼選
- 判斷問題只有一個：feat 裡的每個 commit 值得留在 master 嗎 {討論結論} (§4)
- 不值得（多是 WIP、小修）選 Squash；值得（每個 commit 清楚、可獨立運作）選 Rebase + FF；值得且要看出「這是一組」選 Merge (no-ff) {討論結論} (§4)
- 個人專案或小團隊用 Squash，GitHub / GitLab 的 PR 頁面都內建 {討論結論} (§4)
- 團隊要求歷史很乾淨用 Rebase + FF，前提是大家習慣在 feat 上整理 commit {討論結論} (§4)
- 大型功能或長期分支（例如 release branch）用 Merge (no-ff) {討論結論} (§4)

### §5 為什麼 rebase + force push 會讓別人的 branch 壞掉
- Git 靠 hash 認 commit；rebase 產生新 hash，force push 把遠端舊 commit 換掉，手上還有舊 commit 的人會被 Git 視為不同的歷史 {討論結論} (§5)
- 後果一：C 與 C' 內容一樣卻被當成兩個 commit，產生重複 commit {討論結論} (§5)
- 後果二：C 與 C' 改同樣的行，Git 以為兩人改同一處，產生假衝突 {討論結論} (§5)
- 後果三：別人蓋在舊 commit 上的工作若再推回去，被丟掉的舊 commit 會回到遠端 {討論結論} (§5)
- Squash 和 merge 不改寫舊 commit、只在後面加新 commit，所以沒有這個問題 {討論結論} (§5)
- 規則：還沒推出去的 commit 可以隨便 rebase；已推出去、別人可能在用的 branch 不要 rebase；一定要時先跟組員講好並用 `--force-with-lease` {討論結論} (§5)

### §6 Rebase 的方向
- 常見誤解是 rebase 會把 master 已推出去的 D、E、F 改寫成 D'、E'、F' 再接 C；那樣就是 §5 的問題 {討論結論} (§6)
- 在 feature 上執行 `git rebase master` 只複製目前 branch 獨有的 commit（C），master 既有的 D、E、F hash 不變，結果是 A-B-D-E-F-C' {討論結論} (§6)
- 記法：rebase 是「我（目前 branch）搬家，搬到對方最新位置後面」，被搬的永遠是你站的那一邊 {討論結論} (§6)
- 只改寫沒推出去的 commit，就不會影響別人 {討論結論} (§6)

### §7 圖解：dev 與 feat（目標是 dev）
- 目標是 dev 時的指令：`git checkout feat`、`git rebase dev`、`git checkout dev`、`git merge --ff-only feat`、`git push origin dev` {討論結論} (§7)
- 合併後推 dev 是普通 push、不需要 force，因為遠端的 F 是 C' 的祖先，只是往前推 {討論結論} (§7)

### §8 下一步
- 未涵蓋：rebase 遇到衝突時的處理（`git rebase --continue`、`--abort`、判斷該留哪一邊）是下一步要學的 {討論結論} (§8)

## 變更
- （首次產生）

## 候選連結
- wiki：single-source-of-truth（遠端共享 branch 是大家共用的真實來源，改寫已發布的東西會讓複本分歧）、event-log-current-state（commit 歷史是只追加的明細；rebase / force push 等於改寫已發布的明細）、optimistic-concurrency（`--force-with-lease` 是「附上預期的遠端狀態，不符就拒絕」的條件寫入）、versioned-write（同上，類比 GCS ifGenerationMatch 的條件寫入）、golden-regression-gate（每個 commit 可獨立運作才值得保留，與可回溯、可 revert 的品質關卡相關）
- ai-new-tech 概念：agent memory 的 transcript 層（原樣保留、不改寫的底層；改寫已發布歷史會破壞下游的對照）、optimistic-concurrency（agent 寫入附版本 hash）、single-writer（多人共用 branch 時誰能改寫歷史）

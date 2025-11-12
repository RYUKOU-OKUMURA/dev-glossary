# Git応用

より高度なGitの使い方を学びます。

## リベース (Rebase)

**説明**: ブランチの分岐点（ベース）を変更すること。履歴を整理できる。

**英語**: Rebase

**仕組み**:
```bash
# マージの場合
main:    A -- B -- C --------- M
              \               /
feature:       D -- E -- F --

# リベースの場合
main:    A -- B -- C
                      \
feature:               D' -- E' -- F'
```

**コマンド**:
```bash
# feature ブランチを main の最新に付け替える
git checkout feature
git rebase main

# または
git rebase main feature
```

**マージ vs リベース**:
- **マージ**: 履歴をそのまま残す
- **リベース**: 履歴を一直線にする

**注意**:
- プッシュ済みのコミットはリベースしない
- チームで共有しているブランチでは使わない

---

## インタラクティブリベース

**説明**: コミット履歴を編集できるリベース。

**英語**: Interactive Rebase

**コマンド**:
```bash
# 最新3件のコミットを編集
git rebase -i HEAD~3
```

**できること**:
```bash
pick abc123 コミット1
pick def456 コミット2
pick ghi789 コミット3

# コマンド:
# p, pick   = そのまま使用
# r, reword = メッセージを変更
# e, edit   = コミット内容を編集
# s, squash = 前のコミットに統合（メッセージも統合）
# f, fixup  = 前のコミットに統合（メッセージは破棄）
# d, drop   = コミットを削除
```

**使用例**:
```bash
# 複数のコミットを1つにまとめる
pick abc123 機能追加
squash def456 タイポ修正
squash ghi789 インデント修正
# → 1つのコミットになる
```

---

## チェリーピック (Cherry-pick)

**説明**: 特定のコミットだけを別のブランチに取り込む。

**英語**: Cherry-pick

**コマンド**:
```bash
# 特定のコミットを現在のブランチに適用
git cherry-pick abc123

# 複数のコミット
git cherry-pick abc123 def456

# 範囲指定
git cherry-pick abc123..def456
```

**使用例**:
```bash
main:    A -- B -- C
              \
feature:       D -- E -- F

# Eだけmainに持ってくる
git checkout main
git cherry-pick E

main:    A -- B -- C -- E'
```

---

## git reflog

**説明**: すべての操作履歴を表示する。reset で消したコミットも復元できる。

**英語**: Reference Log

**コマンド**:
```bash
# 操作履歴を表示
git reflog

# 特定の状態に戻る
git reset --hard HEAD@{2}
```

**出力例**:
```
abc123 HEAD@{0}: commit: 新機能追加
def456 HEAD@{1}: checkout: moving from main to feature
ghi789 HEAD@{2}: commit: バグ修正
```

**使用例（削除したコミットの復元）**:
```bash
# コミットを削除してしまった
git reset --hard HEAD~3

# reflogで確認
git reflog

# 元に戻す
git reset --hard HEAD@{1}
```

---

## git bisect

**説明**: バグが混入したコミットを二分探索で特定する。

**英語**: Bisect

**コマンド**:
```bash
# 開始
git bisect start

# 現在（バグあり）をマーク
git bisect bad

# 正常だったコミットをマーク
git bisect good abc123

# 自動でコミットを選んでくれるので、テスト
# バグあり → git bisect bad
# バグなし → git bisect good

# 繰り返すと問題のコミットが特定される

# 終了
git bisect reset
```

---

## git blame

**説明**: ファイルの各行を誰がいつ変更したか確認する。

**英語**: Blame

**コマンド**:
```bash
# ファイルの変更者を表示
git blame file.txt

# 特定の行範囲
git blame -L 10,20 file.txt

# コミットハッシュとメッセージも表示
git blame -s file.txt
```

**出力例**:
```
abc123 (太郎 2023-10-01 10:00:00) function login() {
def456 (花子 2023-10-15 14:30:00)   // 認証処理
ghi789 (太郎 2023-10-20 09:15:00)   authenticate();
```

---

## git clean

**説明**: 追跡されていないファイルを削除する。

**英語**: Clean

**コマンド**:
```bash
# 削除されるファイルを確認（dry-run）
git clean -n

# ファイルを削除
git clean -f

# ディレクトリも削除
git clean -fd

# .gitignore に書かれているファイルも削除
git clean -fx
```

---

## サブモジュール (Submodule)

**説明**: 他のリポジトリを自分のリポジトリ内に含める機能。

**英語**: Submodule

**コマンド**:
```bash
# サブモジュールを追加
git submodule add https://github.com/user/lib.git libs/lib

# サブモジュールを含めてクローン
git clone --recurse-submodules https://github.com/user/repo.git

# サブモジュールを初期化
git submodule init
git submodule update

# サブモジュールを更新
git submodule update --remote
```

---

## git worktree

**説明**: 同じリポジトリの複数のブランチを同時に作業できる。

**英語**: Worktree

**コマンド**:
```bash
# 新しい作業ツリーを作成
git worktree add ../feature-login feature-login

# 一覧
git worktree list

# 削除
git worktree remove ../feature-login
```

**使用例**:
```bash
repo/
  main/       # mainブランチの作業ディレクトリ
  feature/    # featureブランチの作業ディレクトリ

# 両方で同時に作業できる
```

---

## git grep

**説明**: リポジトリ内のファイルを検索する。

**英語**: Grep

**コマンド**:
```bash
# 文字列を検索
git grep "function"

# 行番号付き
git grep -n "function"

# ファイル名のみ
git grep -l "function"

# 正規表現
git grep -E "function|class"
```

---

## git archive

**説明**: リポジトリをアーカイブ（zip/tarなど）にする。

**英語**: Archive

**コマンド**:
```bash
# zipファイルを作成
git archive --format=zip --output=project.zip HEAD

# tarファイルを作成
git archive --format=tar --output=project.tar main

# 特定のディレクトリのみ
git archive --format=zip --output=src.zip HEAD:src/
```

---

## フック (Hooks)

**説明**: Gitの操作の前後に自動で実行されるスクリプト。

**英語**: Git Hooks

**場所**: `.git/hooks/`

**主要なフック**:
- `pre-commit`: コミット前
- `commit-msg`: コミットメッセージ作成後
- `pre-push`: プッシュ前
- `post-merge`: マージ後

**例** (pre-commit):
```bash
#!/bin/sh
# .git/hooks/pre-commit

# テストを実行
npm test

# テストが失敗したらコミットを中止
if [ $? -ne 0 ]; then
  echo "テストに失敗したためコミットを中止"
  exit 1
fi
```

---

## git filter-branch

**説明**: リポジトリの履歴を書き換える（非推奨、git filter-repo を推奨）。

**英語**: Filter Branch

**使用例**:
```bash
# すべての履歴からファイルを削除
git filter-branch --tree-filter 'rm -f passwords.txt' HEAD

# メールアドレスを変更
git filter-branch --commit-filter '
  if [ "$GIT_AUTHOR_EMAIL" = "old@example.com" ]; then
    GIT_AUTHOR_EMAIL="new@example.com"
  fi
' HEAD
```

**注意**: 危険な操作なので、git filter-repo の使用を推奨

---

## 大きなファイルの扱い (Git LFS)

**説明**: 大きなファイルを効率的に管理する仕組み。

**英語**: Git LFS (Large File Storage)

**コマンド**:
```bash
# Git LFS をインストール
git lfs install

# 追跡するファイルタイプを指定
git lfs track "*.psd"
git lfs track "*.mp4"

# .gitattributesが作成される
git add .gitattributes

# 通常通りコミット
git add large-file.psd
git commit -m "大きなファイルを追加"
git push
```

---

## コンフリクト解決のコツ

**説明**: マージコンフリクトを効率的に解決する方法。

**戦略**:

### 1. マージツールを使う
```bash
# マージツールを起動
git mergetool

# VS Code を使う
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
```

### 2. 特定のブランチの変更を優先
```bash
# 現在のブランチを優先
git checkout --ours file.txt

# マージしようとしているブランチを優先
git checkout --theirs file.txt

# ステージング
git add file.txt
```

### 3. コンフリクトを確認
```bash
# コンフリクトしているファイル一覧
git diff --name-only --diff-filter=U

# 詳細を確認
git diff
```

---

## リモートブランチの管理

**説明**: リモートブランチの操作。

**コマンド**:
```bash
# リモートブランチ一覧
git branch -r

# すべてのブランチ
git branch -a

# リモートの削除されたブランチを整理
git fetch --prune
git remote prune origin

# リモートブランチを削除
git push origin --delete feature-branch

# ローカルで追跡しているリモートブランチを削除
git branch -dr origin/feature-branch
```

---

## エイリアス (Alias)

**説明**: よく使うコマンドに短縮名をつける。

**英語**: Alias

**設定**:
```bash
# エイリアスを設定
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status

# 複雑なコマンド
git config --global alias.lg "log --graph --oneline --all"
git config --global alias.unstage "reset HEAD --"

# 使用
git co main
git lg
```

---

## git restore

**説明**: ファイルを復元する（Git 2.23以降）。

**英語**: Restore

**コマンド**:
```bash
# 作業ディレクトリの変更を破棄
git restore file.txt

# ステージングを取り消す
git restore --staged file.txt

# 特定のコミットから復元
git restore --source=HEAD~2 file.txt
```

---

## git switch

**説明**: ブランチを切り替える（Git 2.23以降）。

**英語**: Switch

**コマンド**:
```bash
# ブランチを切り替え
git switch main

# 新しいブランチを作成して切り替え
git switch -c feature-login

# リモートブランチから作成
git switch -c feature-login origin/feature-login

# 直前のブランチに戻る
git switch -
```

**checkout との違い**:
- `switch`: ブランチ切り替え専用
- `restore`: ファイル復元専用
- `checkout`: 両方できるが複雑

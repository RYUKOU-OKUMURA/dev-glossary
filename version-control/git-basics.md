# Git基礎

Gitの基本的な使い方を学びます。

## Gitとは

**説明**: ソースコードの変更履歴を管理する分散型バージョン管理システム。

**英語**: Git

**特徴**:
- 変更履歴を記録できる
- 過去の状態に戻せる
- 複数人で並行して作業できる
- ローカルで完結（オフラインでも使える）

---

## リポジトリ (Repository)

**説明**: プロジェクトのファイルと変更履歴を保存する場所。

**英語**: Repository (略: repo)

**種類**:
- **ローカルリポジトリ**: 自分のPCにあるリポジトリ
- **リモートリポジトリ**: サーバー（GitHubなど）にあるリポジトリ

**初期化**:
```bash
# 新しいリポジトリを作成
git init

# 既存のリポジトリをコピー
git clone https://github.com/user/repo.git
```

---

## コミット (Commit)

**説明**: ファイルの変更を履歴として記録すること。

**英語**: Commit

**コマンド**:
```bash
# ファイルをステージング
git add file.txt
git add .  # すべてのファイル

# コミットを作成
git commit -m "コミットメッセージ"

# addとcommitを同時に（追跡済みファイルのみ）
git commit -am "メッセージ"
```

**良いコミットメッセージ**:
```bash
# 良い例
git commit -m "ユーザー登録機能を追加"
git commit -m "バグ修正: ログイン時のエラーを解消"

# 悪い例
git commit -m "修正"
git commit -m "あああ"
```

---

## ステージング (Staging)

**説明**: コミットする変更を選択する中間エリア。

**英語**: Staging Area / Index

**仕組み**:
```
作業ディレクトリ → ステージング → コミット
   (変更)      git add   (記録)
```

**コマンド**:
```bash
# ファイルをステージング
git add file.txt

# すべての変更をステージング
git add .

# ステージングを取り消す
git reset file.txt

# ステージングエリアの確認
git status
```

---

## ブランチ (Branch)

**説明**: 開発の流れを分岐させる機能。並行して複数の作業ができる。

**英語**: Branch

**イメージ**:
```
main:    A -- B -- C -- F
              \       /
feature:       D -- E
```

**コマンド**:
```bash
# ブランチ一覧
git branch

# 新しいブランチを作成
git branch feature-login

# ブランチを切り替え
git checkout feature-login

# 作成と切り替えを同時に
git checkout -b feature-login
# または
git switch -c feature-login

# ブランチの削除
git branch -d feature-login
```

**命名規則**:
- `feature/user-auth`: 新機能
- `fix/login-bug`: バグ修正
- `hotfix/security-patch`: 緊急修正

---

## マージ (Merge)

**説明**: 別のブランチの変更を現在のブランチに統合すること。

**英語**: Merge

**コマンド**:
```bash
# feature ブランチを main にマージ
git checkout main
git merge feature-login
```

**マージの種類**:

### Fast-forward マージ
```bash
# 分岐がない場合（履歴が一直線）
main:    A -- B -- C
              \
feature:       D -- E

# マージ後
main:    A -- B -- C -- D -- E
```

### 3-way マージ
```bash
# 分岐がある場合（マージコミットが作られる）
main:    A -- B -- C --------- M
              \               /
feature:       D -- E -- F --

# Mはマージコミット
```

---

## コンフリクト (Conflict)

**説明**: 同じ箇所を異なる方法で変更した時に発生する衝突。

**英語**: Conflict / Merge Conflict

**発生例**:
```bash
# feature ブランチでの変更
const name = "太郎";

# main ブランチでの変更
const name = "花子";

# マージすると...
<<<<<<< HEAD
const name = "花子";
=======
const name = "太郎";
>>>>>>> feature
```

**解決方法**:
```bash
# 1. コンフリクトしているファイルを編集
# 2. マーカー（<<<<<<<, =======, >>>>>>>）を削除
# 3. 正しいコードを残す

# 編集後
const name = "太郎";  # または適切な解決

# 4. ステージングしてコミット
git add file.js
git commit -m "コンフリクトを解決"
```

---

## プッシュ (Push)

**説明**: ローカルの変更をリモートリポジトリに送信すること。

**英語**: Push

**コマンド**:
```bash
# リモートにプッシュ
git push origin main

# 初回プッシュ（上流ブランチを設定）
git push -u origin feature-login

# 以降は省略可能
git push
```

---

## プル (Pull)

**説明**: リモートリポジトリの変更をローカルに取り込むこと。

**英語**: Pull

**コマンド**:
```bash
# リモートから取得してマージ
git pull origin main

# または
git pull  # 上流ブランチが設定済みの場合
```

**内部的には**:
```bash
# pull は fetch + merge
git pull
# ↓ これと同じ
git fetch
git merge origin/main
```

---

## フェッチ (Fetch)

**説明**: リモートの変更を取得するが、マージはしない。

**英語**: Fetch

**コマンド**:
```bash
# リモートの変更を取得
git fetch origin

# 確認してからマージ
git diff main origin/main
git merge origin/main
```

---

## リモート (Remote)

**説明**: リモートリポジトリの参照。

**英語**: Remote

**コマンド**:
```bash
# リモートの一覧
git remote -v

# リモートを追加
git remote add origin https://github.com/user/repo.git

# リモートを削除
git remote remove origin

# リモートのURLを変更
git remote set-url origin https://github.com/user/new-repo.git
```

**慣習**:
- `origin`: クローン元のリポジトリ
- `upstream`: フォーク元のリポジトリ

---

## git status

**説明**: 現在の状態を確認するコマンド。

**英語**: Status

**コマンド**:
```bash
git status
```

**出力例**:
```
On branch main
Changes not staged for commit:
  modified:   file1.txt

Untracked files:
  file2.txt

nothing added to commit
```

---

## git log

**説明**: コミット履歴を表示するコマンド。

**英語**: Log

**コマンド**:
```bash
# 基本
git log

# 1行表示
git log --oneline

# グラフ表示
git log --graph --oneline --all

# 最近のN件
git log -5

# 特定ファイルの履歴
git log file.txt
```

**出力例**:
```
commit abc123 (HEAD -> main)
Author: 太郎 <taro@example.com>
Date:   Mon Oct 23 10:00:00 2023

    ユーザー登録機能を追加
```

---

## git diff

**説明**: 変更内容を確認するコマンド。

**英語**: Diff / Difference

**コマンド**:
```bash
# 作業ディレクトリとステージングの差分
git diff

# ステージングとコミットの差分
git diff --staged

# ブランチ間の差分
git diff main feature

# 特定ファイルの差分
git diff file.txt
```

---

## .gitignore

**説明**: Gitで追跡しないファイルを指定するファイル。

**英語**: gitignore

**例**:
```.gitignore
# 環境変数
.env

# 依存関係
node_modules/
vendor/

# ビルド成果物
dist/
build/
*.exe

# ログファイル
*.log

# OSファイル
.DS_Store
Thumbs.db

# エディタ
.vscode/
.idea/
```

---

## git stash

**説明**: 作業中の変更を一時的に退避させる。

**英語**: Stash

**コマンド**:
```bash
# 変更を退避
git stash

# メッセージ付き
git stash save "作業中の変更"

# 一覧
git stash list

# 復元（退避を保持）
git stash apply

# 復元（退避を削除）
git stash pop

# 特定のstashを復元
git stash apply stash@{0}

# stashを削除
git stash drop
git stash clear  # すべて削除
```

**使用例**:
```bash
# 作業中に別のブランチに切り替える必要が
git stash
git checkout other-branch
# 作業...
git checkout original-branch
git stash pop
```

---

## git reset

**説明**: コミットやステージングを取り消す。

**英語**: Reset

**コマンド**:
```bash
# ステージングを取り消す（変更は保持）
git reset file.txt

# 最新のコミットを取り消す（変更は保持）
git reset HEAD~1

# 変更も含めて取り消す（危険！）
git reset --hard HEAD~1

# 特定のコミットまで戻る
git reset abc123
```

**オプション**:
- `--soft`: コミットのみ取り消し（ステージングは保持）
- `--mixed` (デフォルト): コミットとステージングを取り消し
- `--hard`: すべて取り消し（変更も削除）

---

## git revert

**説明**: コミットを打ち消す新しいコミットを作る。

**英語**: Revert

**コマンド**:
```bash
# 特定のコミットを打ち消す
git revert abc123

# 複数のコミットを打ち消す
git revert abc123 def456
```

**reset vs revert**:
- `reset`: 履歴を書き換える（危険）
- `revert`: 新しいコミットで打ち消す（安全）

---

## HEAD

**説明**: 現在作業しているコミットへの参照。

**英語**: HEAD

**使用例**:
```bash
# 1つ前のコミット
HEAD~1
HEAD^

# 2つ前のコミット
HEAD~2
HEAD^^

# 差分を見る
git diff HEAD~1

# 戻る
git reset HEAD~1
```

---

## タグ (Tag)

**説明**: 特定のコミットに名前をつける機能。バージョン管理に便利。

**英語**: Tag

**コマンド**:
```bash
# 軽量タグ
git tag v1.0.0

# 注釈付きタグ（推奨）
git tag -a v1.0.0 -m "バージョン 1.0.0"

# タグ一覧
git tag

# タグをプッシュ
git push origin v1.0.0

# すべてのタグをプッシュ
git push --tags

# タグを削除
git tag -d v1.0.0
git push origin :refs/tags/v1.0.0  # リモートから削除
```

---

## 基本的なワークフロー

**説明**: Gitの典型的な使い方の流れ。

**例**:
```bash
# 1. リポジトリをクローン
git clone https://github.com/user/repo.git
cd repo

# 2. ブランチを作成
git checkout -b feature-login

# 3. ファイルを編集
# ... コーディング ...

# 4. 変更を確認
git status
git diff

# 5. ステージングしてコミット
git add .
git commit -m "ログイン機能を追加"

# 6. リモートにプッシュ
git push -u origin feature-login

# 7. プルリクエストを作成（GitHubなど）

# 8. マージ後、mainに戻る
git checkout main
git pull

# 9. 不要なブランチを削除
git branch -d feature-login
```

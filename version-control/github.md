# GitHub

Gitのホスティングサービスとコラボレーション機能について学びます。

## GitHubとは

**説明**: Gitリポジトリをホスティングし、コラボレーション機能を提供するWebサービス。

**英語**: GitHub

**主な機能**:
- リポジトリのホスティング
- プルリクエスト
- イシュー管理
- CI/CD (Actions)
- プロジェクト管理

**類似サービス**: GitLab, Bitbucket

---

## プルリクエスト (Pull Request)

**説明**: 変更を本流ブランチに取り込んでもらうための依頼。

**英語**: Pull Request (PR)

**流れ**:
```bash
1. フォーク/ブランチ作成
2. 変更をコミット
3. プッシュ
4. GitHubでPRを作成
5. レビュー
6. マージ
```

**コマンド例**:
```bash
# ブランチ作成
git checkout -b feature-login

# 変更をコミット
git add .
git commit -m "ログイン機能を追加"

# プッシュ
git push -u origin feature-login

# → GitHubでPRを作成
```

**良いPR**:
- タイトルが明確
- 説明が詳細
- スクリーンショット（UI変更の場合）
- テストの説明
- 関連イシューへのリンク

**PRテンプレート例**:
```markdown
## 概要
ユーザーログイン機能を追加しました。

## 変更内容
- ログインフォームの実装
- 認証APIの追加
- セッション管理

## テスト
- [ ] ログイン成功
- [ ] ログイン失敗
- [ ] セッション維持

## スクリーンショット
（画像を添付）

Fixes #123
```

---

## コードレビュー

**説明**: 他の人の変更内容を確認してフィードバックすること。

**英語**: Code Review

**GitHubでの操作**:
```markdown
1. PRの「Files changed」タブを開く
2. 行をクリックしてコメント
3. 「Start a review」でレビュー開始
4. 複数のコメントをまとめて送信
```

**レビューの種類**:
- **Comment**: 質問・提案
- **Approve**: 承認
- **Request changes**: 変更を要求

**良いレビュー**:
```markdown
# 👍 良い例
「このロジックは理解しやすいですが、エッジケースとして
ユーザー名が空の場合の処理も追加した方がいいと思います。」

# 👎 悪い例
「これは間違ってる」
```

---

## イシュー (Issue)

**説明**: バグ報告、機能要望、タスクなどを管理する仕組み。

**英語**: Issue

**使い方**:
```markdown
# バグ報告の例
## バグの内容
ログインボタンをクリックしてもログインできない

## 再現手順
1. ログインページを開く
2. メールアドレスとパスワードを入力
3. ログインボタンをクリック

## 期待される動作
ダッシュボードに遷移する

## 実際の動作
エラーメッセージが表示される

## 環境
- ブラウザ: Chrome 118
- OS: macOS 14.0
```

**ラベル**:
- `bug`: バグ
- `enhancement`: 機能追加
- `documentation`: ドキュメント
- `good first issue`: 初心者向け

**イシューの参照**:
```bash
# コミットメッセージから参照
git commit -m "ログインバグを修正 #123"

# イシューをクローズ
git commit -m "Fixes #123"
git commit -m "Closes #123"
```

---

## フォーク (Fork)

**説明**: 他人のリポジトリを自分のアカウントにコピーすること。

**英語**: Fork

**使い方**:
```bash
1. GitHubで「Fork」ボタンをクリック
2. 自分のアカウントにコピーされる
3. ローカルにクローン
   git clone https://github.com/yourname/repo.git
4. 元のリポジトリを追加
   git remote add upstream https://github.com/original/repo.git
5. 最新を取得
   git fetch upstream
   git merge upstream/main
```

**オープンソースへの貢献**:
```bash
1. フォーク
2. ブランチ作成
3. 変更
4. プッシュ
5. プルリクエスト作成
```

---

## GitHub Actions

**説明**: GitHubに組み込まれたCI/CD（自動化）ツール。

**英語**: GitHub Actions

**用途**:
- 自動テスト
- 自動ビルド
- 自動デプロイ
- コードの自動チェック

**例** (.github/workflows/test.yml):
```yaml
name: Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test

      - name: Run linter
        run: npm run lint
```

**トリガー**:
- `push`: プッシュ時
- `pull_request`: PR作成時
- `schedule`: 定期実行
- `workflow_dispatch`: 手動実行

---

## GitHub Pages

**説明**: 静的サイトを無料でホスティングできる機能。

**英語**: GitHub Pages

**使い方**:
```bash
1. リポジトリ設定で Pages を有効化
2. ブランチ（mainなど）を指定
3. https://username.github.io/repo-name でアクセス可能
```

**例**:
```bash
# docs/ ディレクトリを公開
repo/
  docs/
    index.html
    style.css

# Settings → Pages → Source: main branch /docs
```

---

## README.md

**説明**: リポジトリの説明を書くファイル。

**英語**: README

**良いREADMEの構成**:
```markdown
# プロジェクト名

簡潔な説明

## 特徴
- 特徴1
- 特徴2

## インストール
\`\`\`bash
npm install project-name
\`\`\`

## 使い方
\`\`\`javascript
const project = require('project-name');
project.run();
\`\`\`

## ドキュメント
詳細なドキュメントへのリンク

## 貢献
プルリクエストを歓迎します

## ライセンス
MIT
```

---

## .github ディレクトリ

**説明**: GitHub固有の設定ファイルを置くディレクトリ。

**英語**: .github directory

**構成**:
```
.github/
  workflows/          # GitHub Actions
    test.yml
    deploy.yml
  ISSUE_TEMPLATE/     # イシューテンプレート
    bug_report.md
    feature_request.md
  PULL_REQUEST_TEMPLATE.md  # PRテンプレート
  CODEOWNERS          # コードオーナー
  dependabot.yml      # 依存関係の自動更新
```

---

## GitHub CLI

**説明**: GitHubをコマンドラインから操作できるツール。

**英語**: GitHub CLI (gh)

**インストール**:
```bash
# macOS
brew install gh

# 認証
gh auth login
```

**コマンド例**:
```bash
# リポジトリをクローン
gh repo clone owner/repo

# PRを作成
gh pr create --title "機能追加" --body "説明"

# PR一覧
gh pr list

# PRをチェックアウト
gh pr checkout 123

# イシューを作成
gh issue create --title "バグ" --body "詳細"

# イシュー一覧
gh issue list

# リポジトリを表示
gh repo view
```

---

## Gist

**説明**: コードスニペットを共有できる機能。

**英語**: Gist

**使い方**:
```bash
# Web: https://gist.github.com で作成

# CLI
gh gist create file.js
gh gist list
```

**用途**:
- コード共有
- 設定ファイルの共有
- メモ

---

## リリース (Release)

**説明**: バージョンを管理し、ダウンロード可能な形で公開する機能。

**英語**: Release

**使い方**:
```bash
# タグを作成
git tag -a v1.0.0 -m "Version 1.0.0"
git push --tags

# GitHubでリリースを作成
1. 「Releases」タブ
2. 「Create a new release」
3. タグを選択
4. リリースノートを記入
5. ファイルを添付（オプション）
6. Publish
```

**セマンティックバージョニング**:
- `1.0.0`: MAJOR.MINOR.PATCH
- MAJOR: 互換性のない変更
- MINOR: 後方互換性のある機能追加
- PATCH: バグ修正

---

## GitHub Projects

**説明**: プロジェクト管理機能。カンバンボードで管理。

**英語**: GitHub Projects

**使い方**:
```
1. 「Projects」タブ
2. 「New project」
3. テンプレートを選択（Kanban, Table, etc.）
4. イシューやPRをカードとして追加
```

**カラム例**:
- Todo
- In Progress
- Review
- Done

---

## コードスペース (Codespaces)

**説明**: ブラウザで動く開発環境。

**英語**: GitHub Codespaces

**使い方**:
```bash
1. リポジトリで「Code」→「Codespaces」
2. 「Create codespace on main」
3. VS Code がブラウザで起動
```

---

## セキュリティ機能

**説明**: GitHubが提供するセキュリティ関連機能。

**主な機能**:

### Dependabot
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
```
依存関係の脆弱性を検知し、自動で更新PRを作成

### Security Advisories
セキュリティ脆弱性を非公開で報告・修正

### Secret Scanning
コミットされたシークレット（API キーなど）を検出

---

## .gitignore テンプレート

**説明**: GitHub が提供する.gitignore テンプレート。

**使い方**:
```bash
# リポジトリ作成時に選択可能
# または
# https://github.com/github/gitignore

# Node.js のテンプレート
# Python のテンプレート
# など多数
```

---

## ブランチ保護

**説明**: 重要なブランチへの直接プッシュを防ぐ設定。

**英語**: Branch Protection

**設定方法**:
```
1. Settings → Branches
2. Add rule
3. ブランチ名パターン（例: main）
4. 保護ルールを設定
```

**主なルール**:
- PRなしでの直接プッシュを禁止
- レビュー承認を必須にする
- ステータスチェック（CI）の成功を必須にする
- 管理者も従う

---

## Wiki

**説明**: プロジェクトのドキュメントを書ける機能。

**英語**: Wiki

**使い方**:
```
1. リポジトリの「Wiki」タブ
2. 「Create the first page」
3. Markdownで記述
```

**用途**:
- 詳細なドキュメント
- チュートリアル
- FAQ

---

## GitHub Sponsors

**説明**: オープンソース開発者を金銭的に支援する機能。

**英語**: GitHub Sponsors

**使い方**:
```
1. プロフィールで「Sponsor」ボタンを設定
2. 支援者が月額でサポート可能
```

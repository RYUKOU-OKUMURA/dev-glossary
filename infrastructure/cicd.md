# CI/CD

CI/CD（Continuous Integration / Continuous Delivery/Deployment）は、コードの変更を自動的にテスト・ビルド・デプロイするための開発手法です。
手動作業を減らし、バグを早期に発見し、リリースを高速化します。

## 📦 基本概念

### CI (Continuous Integration / 継続的インテグレーション)
**読み**: シーアイ、継続的インテグレーション
**意味**: コードの変更を頻繁にメインブランチに統合し、自動的にテストを実行する開発手法

```yaml
# GitHub Actionsの例
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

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
        run: npm ci
      - name: Run tests
        run: npm test
      - name: Run linter
        run: npm run lint
```

**なぜ重要？**
- バグを早期に発見できる
- コードの品質を保つ
- チーム全体で一貫した開発環境を維持

---

### CD (Continuous Delivery / 継続的デリバリー)
**読み**: シーディー、継続的デリバリー
**意味**: コードの変更をいつでも本番環境にリリースできる状態に保つ手法。最終的なデプロイは手動で承認

```yaml
# ステージング環境への自動デプロイ例
name: CD - Staging

on:
  push:
    branches: [develop]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build
        run: npm run build
      - name: Deploy to Staging
        run: |
          aws s3 sync ./dist s3://my-app-staging
          aws cloudfront create-invalidation --distribution-id XXX
```

---

### CD (Continuous Deployment / 継続的デプロイメント)
**読み**: シーディー、継続的デプロイメント
**意味**: テストに合格したコードを自動的に本番環境にデプロイする手法。人間の承認なしで完全自動化

```yaml
# 本番環境への自動デプロイ例
name: CD - Production

on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: npm test
      - name: Build
        run: npm run build
      - name: Deploy to Production
        if: success()
        run: |
          docker build -t my-app:${{ github.ref_name }} .
          docker push my-app:${{ github.ref_name }}
          kubectl set image deployment/my-app app=my-app:${{ github.ref_name }}
```

**Delivery vs Deployment の違い**:
- **Delivery**: 手動承認が必要（ボタンを押してデプロイ）
- **Deployment**: 完全自動（テストが通れば自動でデプロイ）

---

## 🔧 主要なツール・サービス

### GitHub Actions
**意味**: GitHubに統合されたCI/CDサービス。リポジトリに `.github/workflows/` ディレクトリを作成して設定

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [16, 18, 20]

    steps:
      - uses: actions/checkout@v3

      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}

      - name: Cache dependencies
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test -- --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

**メリット**:
- GitHubと完全統合
- 無料枠が大きい（パブリックリポジトリは無制限）
- 豊富なマーケットプレイスアクション

---

### GitLab CI/CD
**意味**: GitLabに統合されたCI/CDサービス。`.gitlab-ci.yml` で設定

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

test:
  stage: test
  image: node:18
  script:
    - npm ci
    - npm test
  only:
    - merge_requests
    - main

build:
  stage: build
  script:
    - npm run build
  artifacts:
    paths:
      - dist/

deploy:
  stage: deploy
  script:
    - echo "Deploying to production"
    - ./deploy.sh
  only:
    - main
  when: manual
```

---

### その他の主要ツール

- **Jenkins**: 老舗のオープンソースCI/CDツール。柔軟性が高いがセットアップが複雑
- **CircleCI**: 高速で使いやすいクラウドCI/CD
- **Travis CI**: GitHub統合が簡単。オープンソースプロジェクトで人気
- **Azure Pipelines**: Microsoftが提供。Azure統合が強力

---

## 🎯 CI/CDパイプラインの構成要素

### 1. トリガー (Trigger)
**意味**: パイプラインを起動する条件

```yaml
# プッシュ時に実行
on:
  push:
    branches: [main, develop]

# プルリクエスト時に実行
on:
  pull_request:
    branches: [main]

# 定期実行（毎日午前0時）
on:
  schedule:
    - cron: '0 0 * * *'

# 手動実行
on:
  workflow_dispatch:
```

---

### 2. ジョブ (Job)
**意味**: パイプライン内で実行される一連のステップ

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm test

  build:
    needs: test  # testジョブの後に実行
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm run build
```

---

### 3. ステップ (Step)
**意味**: ジョブ内の個別のタスク

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v3

  - name: Setup Node.js
    uses: actions/setup-node@v3
    with:
      node-version: '18'

  - name: Install dependencies
    run: npm ci

  - name: Run tests
    run: npm test
```

---

### 4. アーティファクト (Artifact)
**意味**: ビルドの成果物。後のステップやジョブで使用したり、ダウンロードできる

```yaml
- name: Build application
  run: npm run build

- name: Upload artifact
  uses: actions/upload-artifact@v3
  with:
    name: build-files
    path: dist/

# 別のジョブでダウンロード
- name: Download artifact
  uses: actions/download-artifact@v3
  with:
    name: build-files
```

---

### 5. 環境変数とシークレット
**意味**: 設定値や機密情報を安全に管理

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      NODE_ENV: production
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
      API_KEY: ${{ secrets.API_KEY }}
    steps:
      - name: Deploy
        run: ./deploy.sh
```

**シークレットの設定**: GitHub Settings → Secrets and variables → Actions

---

## 🚀 実践例

### フルスタックアプリケーションのCI/CDパイプライン

```yaml
name: Full CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  # テストジョブ
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Cache dependencies
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run unit tests
        run: npm test

      - name: Run integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/testdb

      - name: Generate coverage report
        run: npm run coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v3

  # ビルドジョブ
  build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist/

  # Dockerイメージのビルドとプッシュ
  docker:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            myapp/app:latest
            myapp/app:${{ github.sha }}
          cache-from: type=registry,ref=myapp/app:latest
          cache-to: type=inline

  # デプロイジョブ
  deploy:
    needs: docker
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Deploy to production
        run: |
          echo "Deploying to production server"
          # デプロイスクリプトを実行
```

---

### マトリックス戦略（複数バージョンでテスト）

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [16, 18, 20]
        exclude:
          # Windows + Node 16の組み合わせを除外
          - os: windows-latest
            node-version: 16

    steps:
      - uses: actions/checkout@v3
      - name: Use Node.js ${{ matrix.node-version }} on ${{ matrix.os }}
        uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm test
```

---

## 💡 ベストプラクティス

### 1. 高速化
```yaml
# 依存関係のキャッシュ
- uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}

# 並列実行
jobs:
  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  test-backend:
    runs-on: ubuntu-latest
    steps:
      - run: go test ./...
```

---

### 2. セキュリティ
```yaml
# シークレットは必ず暗号化
- name: Deploy
  env:
    API_KEY: ${{ secrets.API_KEY }}
  run: ./deploy.sh

# Pull requestでシークレットを使わない
if: github.event_name == 'push'
```

---

### 3. 通知
```yaml
# Slackに通知
- name: Slack Notification
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
  if: always()
```

---

### 4. ロールバック戦略
```yaml
# タグベースのデプロイでロールバックを簡単に
- name: Deploy with version tag
  run: |
    kubectl set image deployment/app app=myapp:${{ github.sha }}
    kubectl rollout status deployment/app

# 問題があればロールバック
- name: Rollback on failure
  if: failure()
  run: kubectl rollout undo deployment/app
```

---

## 🎯 デプロイ戦略

### ブルーグリーンデプロイ
**意味**: 新バージョン（グリーン）と旧バージョン（ブルー）を並行運用し、切り替える

- 即座にロールバック可能
- ダウンタイムなし

---

### カナリアデプロイ
**意味**: 新バージョンを一部のユーザーにのみ提供し、問題がなければ全体に展開

```yaml
# 10%のトラフィックを新バージョンに
- name: Canary deployment
  run: |
    kubectl set image deployment/app app=myapp:new
    kubectl scale deployment/app-canary --replicas=1
    # トラフィックの10%をカナリアに流す
```

---

### ローリングアップデート
**意味**: 段階的に新バージョンをデプロイ。一度にすべてを置き換えない

```yaml
# Kubernetesのローリングアップデート
spec:
  replicas: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2        # 同時に追加できるPod数
      maxUnavailable: 1  # 同時に停止できるPod数
```

---

## 🔍 モニタリングとロギング

```yaml
# テスト結果のレポート
- name: Publish test results
  uses: dorny/test-reporter@v1
  if: always()
  with:
    name: Test Results
    path: 'test-results/*.xml'
    reporter: jest-junit

# パフォーマンスの追跡
- name: Run performance tests
  run: npm run test:perf

- name: Compare performance
  run: |
    echo "Performance regression check"
    node scripts/compare-perf.js
```

---

## 🔗 関連用語

- [Docker](./docker.md) - コンテナ化されたアプリのデプロイ
- [GitHub](../version-control/github.md) - GitHub Actions
- [テスト](../advanced/testing.md) - CI/CDで実行するテスト

---

## 📚 参考リソース

- GitHub Actions ドキュメント: https://docs.github.com/actions
- GitLab CI/CD: https://docs.gitlab.com/ee/ci/
- CircleCI: https://circleci.com/docs/

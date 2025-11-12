# Docker

Dockerは、アプリケーションとその依存関係をコンテナとしてパッケージ化し、どの環境でも同じように動作させるためのプラットフォームです。
「私のマシンでは動くのに...」問題を解決する現代の必須ツールです。

## 📦 基本概念

### Docker
**読み**: ドッカー
**意味**: コンテナ技術を用いてアプリケーションを開発、配布、実行するためのプラットフォーム

```bash
# Dockerのバージョン確認
docker --version

# 実行中のコンテナ一覧
docker ps
```

**なぜ使う？**
- 環境の違いによるトラブルを防ぐ
- 依存関係を含めてパッケージ化
- 軽量で起動が速い

---

### コンテナ (Container)
**読み**: コンテナ
**意味**: アプリケーションとその実行に必要なすべて（ライブラリ、依存関係、設定ファイル等）を含む軽量な実行環境

```bash
# コンテナの起動
docker run -d -p 80:80 nginx

# コンテナの停止
docker stop <container_id>

# コンテナの削除
docker rm <container_id>

# すべてのコンテナを表示（停止中を含む）
docker ps -a
```

**VMとの違い**:
- 仮想マシン（VM）より軽量
- ホストOSのカーネルを共有
- 起動が数秒で完了

---

### イメージ (Image)
**読み**: イメージ
**意味**: コンテナを作成するためのテンプレート。アプリケーションのスナップショットのようなもの

```bash
# イメージの取得
docker pull ubuntu:22.04

# ローカルのイメージ一覧
docker images

# イメージからコンテナを起動
docker run -it ubuntu:22.04 bash

# イメージの削除
docker rmi <image_id>
```

**例え**: クラスとインスタンスの関係に似ています
- イメージ = クラス（設計図）
- コンテナ = インスタンス（実体）

---

### Dockerfile
**読み**: ドッカーファイル
**意味**: Dockerイメージをビルドするための設計書。テキストファイルで記述

```dockerfile
# Dockerfileの例
FROM node:18-alpine

# 作業ディレクトリを設定
WORKDIR /app

# 依存関係をコピー
COPY package*.json ./

# パッケージをインストール
RUN npm install

# アプリケーションのコードをコピー
COPY . .

# アプリケーションのポートを公開
EXPOSE 3000

# 起動コマンド
CMD ["npm", "start"]
```

```bash
# Dockerfileからイメージをビルド
docker build -t my-app:1.0 .

# ビルドしたイメージを実行
docker run -p 3000:3000 my-app:1.0
```

**主な命令**:
- `FROM`: ベースイメージを指定
- `WORKDIR`: 作業ディレクトリを設定
- `COPY` / `ADD`: ファイルをコピー
- `RUN`: ビルド時にコマンドを実行
- `CMD`: コンテナ起動時のデフォルトコマンド
- `EXPOSE`: ポートを公開

---

### Docker Compose
**読み**: ドッカー コンポーズ
**意味**: 複数のコンテナを定義・実行するためのツール。YAMLファイルで設定を記述

```yaml
# docker-compose.ymlの例
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://db:5432/myapp
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=myapp
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

```bash
# すべてのサービスを起動
docker-compose up

# バックグラウンドで起動
docker-compose up -d

# すべてのサービスを停止
docker-compose down

# ログを確認
docker-compose logs -f web
```

**使いどころ**:
- Webアプリ + データベース + Redis など複数サービス
- 開発環境の構築
- マイクロサービスのローカル実行

---

## 🔧 重要なコマンド

### レジストリとイメージの管理

```bash
# Docker Hubからイメージを取得
docker pull nginx:latest

# イメージにタグをつける
docker tag my-app:1.0 myuser/my-app:1.0

# Docker Hubにプッシュ
docker push myuser/my-app:1.0

# イメージのビルド履歴を確認
docker history my-app:1.0
```

---

### コンテナの操作

```bash
# コンテナ内でコマンドを実行
docker exec -it <container_id> bash

# コンテナのログを確認
docker logs <container_id>
docker logs -f <container_id>  # リアルタイムで表示

# コンテナのリソース使用状況
docker stats

# コンテナの詳細情報
docker inspect <container_id>
```

---

### ボリューム (Volume)
**意味**: コンテナのデータを永続化するための仕組み

```bash
# 名前付きボリュームを作成
docker volume create my-data

# ボリュームをマウントしてコンテナを起動
docker run -v my-data:/app/data my-app

# ホストのディレクトリをマウント（バインドマウント）
docker run -v /host/path:/container/path my-app

# ボリューム一覧
docker volume ls

# ボリュームの削除
docker volume rm my-data
```

**なぜ必要？**
- コンテナを削除してもデータが残る
- 複数のコンテナでデータを共有

---

### ネットワーク

```bash
# ネットワークの作成
docker network create my-network

# ネットワークに接続してコンテナを起動
docker run --network my-network --name web nginx

# 同じネットワーク上の他のコンテナと通信できる
docker run --network my-network --name app my-app
# app内から「web」という名前で nginx にアクセス可能
```

---

## 🎯 実践例

### Node.jsアプリケーションのDocker化

```dockerfile
# Dockerfile
FROM node:18-alpine

# アプリケーションディレクトリを作成
WORKDIR /usr/src/app

# package.json と package-lock.json をコピー
COPY package*.json ./

# 本番用の依存関係のみインストール
RUN npm ci --only=production

# アプリケーションのソースをコピー
COPY . .

# ポート3000を公開
EXPOSE 3000

# 非rootユーザーで実行
USER node

# アプリケーションを起動
CMD ["node", "server.js"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - PORT=3000
    restart: unless-stopped
```

---

### マルチステージビルド
**意味**: ビルドプロセスを複数のステージに分け、最終イメージを小さく保つテクニック

```dockerfile
# ビルドステージ
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# 実行ステージ
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

**メリット**:
- 最終イメージに不要なビルドツールが含まれない
- イメージサイズが小さくなる
- セキュリティが向上

---

## 🔍 よくあるトラブルと解決方法

### ポートが既に使用されている
```bash
# 問題
Error: bind: address already in use

# 解決: 別のポートにマッピング
docker run -p 8080:80 nginx
```

---

### コンテナが起動しない
```bash
# ログを確認
docker logs <container_id>

# コンテナ内でシェルを起動して調査
docker run -it <image> sh
```

---

### イメージのサイズが大きい
- alpine版のベースイメージを使う
- マルチステージビルドを使う
- `.dockerignore` でビルドコンテキストから不要なファイルを除外

```
# .dockerignore
node_modules
.git
*.log
.env
```

---

## 💡 ベストプラクティス

1. **小さなベースイメージを使う**: `alpine` 版を優先
2. **レイヤーをキャッシュする**: 変更の少ないものを先にCOPY
3. **rootユーザーで実行しない**: セキュリティのため専用ユーザーを作成
4. **環境変数で設定を外部化**: ハードコードしない
5. **ヘルスチェックを追加**: コンテナが正常に動作しているか確認

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:3000/health || exit 1
```

---

## 🔗 関連用語

- [CI/CD](./cicd.md) - Dockerを使った継続的デプロイ
- [Kubernetes](./cloud.md) - 大規模なコンテナオーケストレーション
- [マイクロサービス](../advanced/design-patterns.md) - コンテナとの相性が良い

---

## 📚 参考リソース

- Docker公式ドキュメント: https://docs.docker.com/
- Docker Hub: https://hub.docker.com/
- Dockerfile リファレンス: https://docs.docker.com/engine/reference/builder/

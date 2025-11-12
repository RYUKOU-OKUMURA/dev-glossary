# パッケージマネージャー

ライブラリ管理ツールについて学びます。

## パッケージマネージャーとは

**説明**: ライブラリやツールのインストール・管理を行うツール。

**英語**: Package Manager

**役割**:
- ライブラリのインストール
- バージョン管理
- 依存関係の解決
- アップデート管理

---

## npm (JavaScript)

**説明**: Node.jsのパッケージマネージャー。

**英語**: npm (Node Package Manager)

### インストール
```bash
# パッケージをインストール
npm install react

# 複数同時
npm install react react-dom

# 開発用依存関係
npm install --save-dev webpack

# グローバルインストール
npm install -g typescript
```

### package.json
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "dependencies": {
    "react": "^18.0.0",
    "express": "^4.18.0"
  },
  "devDependencies": {
    "webpack": "^5.0.0"
  },
  "scripts": {
    "start": "node index.js",
    "build": "webpack",
    "test": "jest"
  }
}
```

### 主なコマンド
```bash
# すべての依存関係をインストール
npm install

# パッケージを削除
npm uninstall react

# バージョン指定
npm install react@17.0.0

# 更新
npm update

# 一覧
npm list
npm list --depth=0  # トップレベルのみ

# スクリプト実行
npm run build
npm start  # npm run start の省略形
npm test   # npm run test の省略形

# パッケージ情報
npm info react

# 検索
npm search react
```

### バージョン指定
```json
{
  "dependencies": {
    "package1": "1.0.0",      // 完全一致
    "package2": "^1.0.0",     // マイナー・パッチ更新OK (1.x.x)
    "package3": "~1.0.0",     // パッチ更新のみOK (1.0.x)
    "package4": "*",          // 最新
    "package5": ">=1.0.0"     // 1.0.0以上
  }
}
```

---

## yarn (JavaScript)

**説明**: npmの代替パッケージマネージャー。高速。

**英語**: Yarn

### インストール
```bash
# Yarnをインストール
npm install -g yarn

# パッケージをインストール
yarn add react

# 開発用
yarn add --dev webpack

# グローバル
yarn global add typescript
```

### 主なコマンド
```bash
# すべての依存関係をインストール
yarn install
yarn  # 省略形

# パッケージを削除
yarn remove react

# 更新
yarn upgrade

# スクリプト実行
yarn build
yarn start
```

### npm vs yarn
```bash
# npm
npm install
npm install react
npm uninstall react
npm run build

# yarn
yarn
yarn add react
yarn remove react
yarn build
```

---

## pnpm (JavaScript)

**説明**: 高速でディスク効率的なパッケージマネージャー。

**英語**: pnpm (Performant npm)

**特徴**:
- ハードリンクでディスク節約
- 高速インストール
- 厳格な依存関係管理

**コマンド**:
```bash
pnpm install
pnpm add react
pnpm remove react
pnpm run build
```

---

## pip (Python)

**説明**: Pythonのパッケージマネージャー。

**英語**: pip (Pip Installs Packages)

### インストール
```bash
# パッケージをインストール
pip install requests

# バージョン指定
pip install requests==2.28.0

# requirements.txt から
pip install -r requirements.txt
```

### requirements.txt
```text
requests==2.28.0
flask>=2.0.0
numpy
```

### 主なコマンド
```bash
# 一覧
pip list

# 詳細情報
pip show requests

# アンインストール
pip uninstall requests

# 更新
pip install --upgrade requests

# requirements.txt を生成
pip freeze > requirements.txt

# 検索
pip search django
```

### 仮想環境 (venv)
```bash
# 仮想環境を作成
python -m venv venv

# 有効化
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# 無効化
deactivate
```

---

## cargo (Rust)

**説明**: Rustのパッケージマネージャー兼ビルドツール。

**英語**: Cargo

### プロジェクト作成
```bash
# 新規プロジェクト
cargo new my-project
cd my-project
```

### Cargo.toml
```toml
[package]
name = "my-project"
version = "0.1.0"
edition = "2021"

[dependencies]
serde = "1.0"
tokio = { version = "1.0", features = ["full"] }
```

### 主なコマンド
```bash
# ビルド
cargo build

# リリースビルド
cargo build --release

# 実行
cargo run

# テスト
cargo test

# ドキュメント生成
cargo doc --open

# 依存関係の更新
cargo update
```

---

## gem (Ruby)

**説明**: Rubyのパッケージマネージャー。

**英語**: RubyGems

**コマンド**:
```bash
# インストール
gem install rails

# 一覧
gem list

# アンインストール
gem uninstall rails

# 更新
gem update rails
```

### Gemfile (Bundler)
```ruby
source 'https://rubygems.org'

gem 'rails', '~> 7.0'
gem 'pg'
gem 'puma'
```

**Bundler**:
```bash
bundle install
bundle update
bundle exec rails server
```

---

## composer (PHP)

**説明**: PHPのパッケージマネージャー。

**英語**: Composer

**composer.json**:
```json
{
  "require": {
    "guzzlehttp/guzzle": "^7.0",
    "symfony/console": "^6.0"
  }
}
```

**コマンド**:
```bash
# インストール
composer install

# パッケージ追加
composer require guzzlehttp/guzzle

# 更新
composer update

# オートロード生成
composer dump-autoload
```

---

## Maven (Java)

**説明**: Javaのビルドツール兼パッケージマネージャー。

**英語**: Apache Maven

**pom.xml**:
```xml
<project>
  <dependencies>
    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-core</artifactId>
      <version>5.3.20</version>
    </dependency>
  </dependencies>
</project>
```

**コマンド**:
```bash
mvn install
mvn clean
mvn test
mvn package
```

---

## Gradle (Java/Kotlin)

**説明**: Mavenの代替ビルドツール。

**英語**: Gradle

**build.gradle**:
```groovy
dependencies {
    implementation 'org.springframework:spring-core:5.3.20'
    testImplementation 'junit:junit:4.13.2'
}
```

**コマンド**:
```bash
gradle build
gradle test
gradle clean
```

---

## Homebrew (macOS)

**説明**: macOS用のパッケージマネージャー。

**英語**: Homebrew

**コマンド**:
```bash
# インストール
brew install node
brew install git

# 検索
brew search python

# 一覧
brew list

# 更新
brew update
brew upgrade

# アンインストール
brew uninstall node

# 情報
brew info node
```

---

## apt (Debian/Ubuntu)

**説明**: Debian系Linuxのパッケージマネージャー。

**英語**: Advanced Package Tool

**コマンド**:
```bash
# パッケージリスト更新
sudo apt update

# インストール
sudo apt install vim

# アンインストール
sudo apt remove vim

# アップグレード
sudo apt upgrade

# 検索
apt search nginx

# 情報
apt show nginx
```

---

## yum/dnf (RedHat/CentOS)

**説明**: RedHat系Linuxのパッケージマネージャー。

**英語**: Yellowdog Updater Modified

**コマンド**:
```bash
# インストール
sudo yum install nginx
sudo dnf install nginx  # 新しいバージョン

# アンインストール
sudo yum remove nginx

# 更新
sudo yum update

# 検索
yum search nginx
```

---

## package-lock.json / yarn.lock

**説明**: 依存関係のバージョンを固定するロックファイル。

**英語**: Lock File

**目的**:
- 同じバージョンを確実にインストール
- チーム全員が同じ環境
- 再現性の確保

**package-lock.json** (npm):
```json
{
  "name": "my-app",
  "lockfileVersion": 2,
  "dependencies": {
    "react": {
      "version": "18.2.0",
      "resolved": "https://registry.npmjs.org/react/-/react-18.2.0.tgz"
    }
  }
}
```

**注意**: ロックファイルはコミットする

---

## node_modules

**説明**: インストールされたパッケージが保存されるディレクトリ。

**英語**: node_modules

**特徴**:
- 非常に大きくなる
- Gitにコミットしない（.gitignoreに追加）
- `npm install` で再生成できる

**.gitignore**:
```
node_modules/
```

---

## グローバルインストール vs ローカルインストール

### グローバル
```bash
npm install -g typescript
```
- システム全体で使える
- コマンドラインツール向け
- プロジェクトに依存しない

### ローカル
```bash
npm install typescript
```
- プロジェクト内でのみ使える
- `node_modules/` に保存
- プロジェクトごとに異なるバージョン可能

---

## スクリプト

**説明**: よく使うコマンドを package.json に定義する。

**例**:
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "build": "webpack --mode production",
    "test": "jest",
    "lint": "eslint src/",
    "format": "prettier --write src/"
  }
}
```

**実行**:
```bash
npm run dev
npm test
npm start
```

---

## npx

**説明**: パッケージをインストールせずに実行する。

**英語**: npx (Node Package Execute)

**例**:
```bash
# グローバルインストール不要
npx create-react-app my-app
npx typescript --version

# ローカルパッケージを実行
npx eslint src/
```

**メリット**:
- グローバルインストール不要
- 最新版を実行できる
- 使い捨てツールに便利

---

## セマンティックバージョニング

**説明**: バージョン番号の付け方の規則。

**英語**: Semantic Versioning (SemVer)

**形式**: `MAJOR.MINOR.PATCH`

**例**: `2.1.3`
- **MAJOR** (2): 互換性のない変更
- **MINOR** (1): 後方互換性のある機能追加
- **PATCH** (3): バグ修正

**更新ルール**:
```
1.0.0 → 1.0.1  パッチ更新（バグ修正）
1.0.0 → 1.1.0  マイナー更新（機能追加）
1.0.0 → 2.0.0  メジャー更新（破壊的変更）
```

---

## 依存関係の種類

### dependencies
```json
{
  "dependencies": {
    "react": "^18.0.0"
  }
}
```
本番環境で必要

### devDependencies
```json
{
  "devDependencies": {
    "webpack": "^5.0.0",
    "jest": "^29.0.0"
  }
}
```
開発時のみ必要

### peerDependencies
```json
{
  "peerDependencies": {
    "react": ">=16.8.0"
  }
}
```
親プロジェクトで提供されることを期待

---

## よく使うパターン

### プロジェクトのセットアップ
```bash
# 新規プロジェクト
npm init -y

# 依存関係をインストール
npm install

# 開発サーバー起動
npm start
```

### 既存プロジェクトをクローン
```bash
git clone https://github.com/user/repo.git
cd repo
npm install
npm start
```

### パッケージの更新確認
```bash
npm outdated
```

### キャッシュクリア
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

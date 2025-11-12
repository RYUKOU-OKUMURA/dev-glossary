# データベース基礎

データベースの基本概念を学びます。

## データベースとは

**説明**: データを整理して保存し、効率的に検索・更新できるようにしたシステム。

**英語**: Database (DB)

**用途**:
- ユーザー情報の管理
- 商品データの保存
- 取引履歴の記録
- コンテンツの管理

---

## DBMS

**説明**: データベースを管理するソフトウェア。

**英語**: DBMS (Database Management System)

**主なDBMS**:
- MySQL、PostgreSQL、SQLite（RDB）
- MongoDB、Redis、Cassandra（NoSQL）

---

## リレーショナルデータベース (RDB)

**説明**: データを表（テーブル）形式で管理するデータベース。

**英語**: RDB (Relational Database)

**特徴**:
- データを表形式で管理
- SQLで操作
- データの整合性が高い
- 関係性を定義できる

**例**:
```
users テーブル
+----+---------+-------------------+
| id | name    | email             |
+----+---------+-------------------+
| 1  | 太郎    | taro@example.com  |
| 2  | 花子    | hanako@ex.com     |
+----+---------+-------------------+
```

**主なRDB**:
- MySQL
- PostgreSQL
- SQLite
- Oracle Database
- Microsoft SQL Server

---

## NoSQL

**説明**: リレーショナルモデルに従わないデータベースの総称。

**英語**: NoSQL (Not Only SQL)

**特徴**:
- スキーマレス（柔軟な構造）
- 水平スケーリングが容易
- 高速（単純な操作）

**種類**:

### キーバリュー型
```javascript
// Redis
key: "user:1"
value: { name: "太郎", age: 25 }
```

### ドキュメント型
```javascript
// MongoDB
{
  "_id": "123",
  "name": "太郎",
  "email": "taro@example.com",
  "tags": ["developer", "designer"]
}
```

### カラム型
```
// Cassandra
Row key: user:1
Columns: name: "太郎", age: 25, city: "東京"
```

### グラフ型
```
// Neo4j
(太郎)-[:FRIEND]->(花子)
(太郎)-[:WORKS_AT]->(会社A)
```

---

## テーブル (Table)

**説明**: データを行と列で整理した表。

**英語**: Table

**構成**:
```
users テーブル
+----+---------+-----+
| id | name    | age |  ← ヘッダー（カラム名）
+----+---------+-----+
| 1  | 太郎    | 25  |  ← 行（レコード）
| 2  | 花子    | 30  |
+----+---------+-----+
  ↑
 カラム（列）
```

---

## カラム (Column)

**説明**: テーブルの列。データの属性を表す。

**英語**: Column / Field

**例**:
```sql
CREATE TABLE users (
  id INT,          -- カラム1
  name VARCHAR(50), -- カラム2
  age INT          -- カラム3
);
```

---

## レコード (Record)

**説明**: テーブルの行。1つのデータのまとまり。

**英語**: Record / Row

**例**:
```
1つのレコード:
id: 1, name: "太郎", age: 25
```

---

## 主キー (Primary Key)

**説明**: レコードを一意に識別するカラム。重複不可。

**英語**: Primary Key (PK)

**例**:
```sql
CREATE TABLE users (
  id INT PRIMARY KEY,  -- 主キー
  name VARCHAR(50),
  email VARCHAR(100)
);

-- idが主キーなので、重複できない
INSERT INTO users VALUES (1, '太郎', 'taro@ex.com');  -- OK
INSERT INTO users VALUES (1, '花子', 'hanako@ex.com'); -- エラー！
```

**特徴**:
- 重複不可
- NULL不可
- テーブルに1つだけ

---

## 外部キー (Foreign Key)

**説明**: 他のテーブルの主キーを参照するカラム。テーブル間の関係を定義。

**英語**: Foreign Key (FK)

**例**:
```sql
-- users テーブル
CREATE TABLE users (
  id INT PRIMARY KEY,
  name VARCHAR(50)
);

-- posts テーブル
CREATE TABLE posts (
  id INT PRIMARY KEY,
  title VARCHAR(100),
  user_id INT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- user_id は users テーブルの id を参照
```

**関係性**:
```
users          posts
+----+------+  +----+-------+---------+
| id | name |  | id | title | user_id |
+----+------+  +----+-------+---------+
| 1  | 太郎 |←-| 1  | 記事1 | 1       |
| 2  | 花子 |  | 2  | 記事2 | 1       |
+----+------+  | 3  | 記事3 | 2       |
               +----+-------+---------+
```

---

## 正規化 (Normalization)

**説明**: データの重複を減らし、整合性を保つためにテーブルを分割すること。

**英語**: Normalization

**非正規化の例**:
```
orders
+----+------+----------------+-------------+
| id | 商品 | 顧客名         | 顧客メール  |
+----+------+----------------+-------------+
| 1  | PC   | 太郎           | t@ex.com    |
| 2  | 本   | 太郎           | t@ex.com    | ← 重複
| 3  | ペン | 花子           | h@ex.com    |
+----+------+----------------+-------------+
```

**正規化後**:
```
customers                orders
+----+------+----------+  +----+-------------+-------------+
| id | 名前 | メール   |  | id | customer_id | 商品        |
+----+------+----------+  +----+-------------+-------------+
| 1  | 太郎 | t@ex.com |←-| 1  | 1           | PC          |
| 2  | 花子 | h@ex.com |  | 2  | 1           | 本          |
+----+------+----------+  | 3  | 2           | ペン        |
                          +----+-------------+-------------+
```

**メリット**:
- データの重複削減
- 更新異常の防止
- ストレージの節約

---

## インデックス (Index)

**説明**: 検索を高速化するための索引。

**英語**: Index

**例**:
```sql
-- インデックスを作成
CREATE INDEX idx_email ON users(email);

-- 検索が高速化される
SELECT * FROM users WHERE email = 'taro@example.com';
```

**仕組み**:
```
インデックスなし:
全レコードをスキャン（遅い）

インデックスあり:
索引を使って直接アクセス（速い）
```

**注意**:
- 検索は速くなる
- 挿入・更新は遅くなる
- ストレージを消費

---

## トランザクション (Transaction)

**説明**: 複数の操作をまとめて実行する単位。全て成功か全て失敗。

**英語**: Transaction

**例**:
```sql
-- トランザクション開始
BEGIN;

-- 操作1: Aさんの残高を減らす
UPDATE accounts SET balance = balance - 1000 WHERE user_id = 1;

-- 操作2: Bさんの残高を増やす
UPDATE accounts SET balance = balance + 1000 WHERE user_id = 2;

-- 両方成功したらコミット
COMMIT;

-- エラーがあればロールバック
ROLLBACK;
```

**ACID特性**:
- **Atomicity（原子性）**: 全て成功か全て失敗
- **Consistency（一貫性）**: 整合性を保つ
- **Isolation（独立性）**: 他のトランザクションに影響しない
- **Durability（永続性）**: コミット後は永続化

---

## スキーマ (Schema)

**説明**: データベースの構造定義。

**英語**: Schema

**例**:
```sql
-- スキーマ定義
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100) UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**含まれる情報**:
- テーブル構造
- カラムの型
- 制約条件
- インデックス

---

## データ型

**説明**: カラムに格納できるデータの種類。

**英語**: Data Type

**主な型**:

### 数値型
```sql
INT           -- 整数
BIGINT        -- 大きい整数
DECIMAL(10,2) -- 固定小数点（金額など）
FLOAT         -- 浮動小数点
```

### 文字列型
```sql
VARCHAR(100)  -- 可変長文字列
CHAR(10)      -- 固定長文字列
TEXT          -- 長い文字列
```

### 日時型
```sql
DATE          -- 日付（2023-10-01）
TIME          -- 時刻（14:30:00）
DATETIME      -- 日時（2023-10-01 14:30:00）
TIMESTAMP     -- タイムスタンプ
```

### 真偽値型
```sql
BOOLEAN       -- true/false
```

---

## 制約 (Constraint)

**説明**: データの整合性を保つルール。

**英語**: Constraint

**種類**:

### NOT NULL
```sql
name VARCHAR(50) NOT NULL  -- 必須
```

### UNIQUE
```sql
email VARCHAR(100) UNIQUE  -- 重複不可
```

### DEFAULT
```sql
status VARCHAR(20) DEFAULT 'active'  -- デフォルト値
```

### CHECK
```sql
age INT CHECK (age >= 0)  -- 条件
```

---

## リレーション (Relation)

**説明**: テーブル間の関係性。

**英語**: Relation / Relationship

**種類**:

### 1対1 (One-to-One)
```
users          profiles
+----+------+  +----+---------+---------+
| id | name |  | id | user_id | bio     |
+----+------+  +----+---------+---------+
| 1  | 太郎 |←-| 1  | 1       | ...     |
+----+------+  +----+---------+---------+
```

### 1対多 (One-to-Many)
```
users          posts
+----+------+  +----+---------+---------+
| id | name |  | id | user_id | title   |
+----+------+  +----+---------+---------+
| 1  | 太郎 |←-| 1  | 1       | 記事1   |
+----+------+  | 2  | 1       | 記事2   |
               | 3  | 1       | 記事3   |
               +----+---------+---------+
```

### 多対多 (Many-to-Many)
```
users          user_tags    tags
+----+------+  +---------+  +----+------+
| 1  | 太郎 |←-| 1 | 1   |→-| 1  | JS   |
| 2  | 花子 |  | 1 | 2   |  | 2  | PHP  |
+----+------+  | 2 | 1   |  +----+------+
               +---------+
               中間テーブル
```

---

## クエリ (Query)

**説明**: データベースに対する問い合わせ。

**英語**: Query

**例**:
```sql
-- データを取得するクエリ
SELECT name, age FROM users WHERE age >= 20;
```

---

## ORM

**説明**: プログラミング言語からデータベースを操作しやすくするツール。

**英語**: ORM (Object-Relational Mapping)

**例** (Prisma):
```javascript
// SQLを書かずにデータベース操作
const users = await prisma.user.findMany({
  where: {
    age: {
      gte: 20
    }
  }
});
```

**メリット**:
- SQLを直接書かなくて良い
- 型安全
- データベースの違いを吸収

**主なORM**:
- Prisma (JavaScript/TypeScript)
- Sequelize (JavaScript)
- Django ORM (Python)
- ActiveRecord (Ruby)

---

## マイグレーション (Migration)

**説明**: データベーススキーマの変更履歴を管理する仕組み。

**英語**: Migration

**例**:
```javascript
// マイグレーションファイル
// 001_create_users.js
exports.up = function(knex) {
  return knex.schema.createTable('users', function(table) {
    table.increments('id');
    table.string('name');
    table.string('email');
  });
};

exports.down = function(knex) {
  return knex.schema.dropTable('users');
};
```

**コマンド**:
```bash
# マイグレーション実行
npx prisma migrate dev

# ロールバック
npx prisma migrate reset
```

---

## バックアップ

**説明**: データベースのデータを保存すること。

**英語**: Backup

**方法**:
```bash
# MySQL
mysqldump -u user -p database_name > backup.sql

# PostgreSQL
pg_dump database_name > backup.sql

# リストア
mysql -u user -p database_name < backup.sql
psql database_name < backup.sql
```

**種類**:
- フルバックアップ: すべてのデータ
- 差分バックアップ: 変更分のみ

---

## パフォーマンス最適化

**説明**: データベースの速度を改善する方法。

**主な手法**:

### インデックスの追加
```sql
CREATE INDEX idx_name ON users(name);
```

### クエリの最適化
```sql
-- 悪い例（全件取得）
SELECT * FROM users;

-- 良い例（必要なカラムのみ）
SELECT id, name FROM users WHERE age > 20;
```

### キャッシュの利用
```javascript
// Redisでキャッシュ
const cached = await redis.get('users');
if (cached) {
  return JSON.parse(cached);
}
const users = await db.query('SELECT * FROM users');
await redis.set('users', JSON.stringify(users), 'EX', 3600);
```

### コネクションプーリング
```javascript
// 複数の接続を再利用
const pool = new Pool({
  max: 20,  // 最大接続数
  min: 5    // 最小接続数
});
```

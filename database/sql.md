# SQL

データベース操作言語SQLについて学びます。

## SQLとは

**説明**: リレーショナルデータベースを操作するための言語。

**英語**: SQL (Structured Query Language)

**発音**: エスキューエル or シークエル

**種類**:
- **DDL**: テーブル定義（CREATE, ALTER, DROP）
- **DML**: データ操作（SELECT, INSERT, UPDATE, DELETE）
- **DCL**: アクセス制御（GRANT, REVOKE）

---

## SELECT（取得）

**説明**: データを取得する。

**英語**: SELECT

**基本構文**:
```sql
SELECT カラム名 FROM テーブル名 WHERE 条件;
```

**例**:
```sql
-- すべてのカラムを取得
SELECT * FROM users;

-- 特定のカラムのみ
SELECT name, email FROM users;

-- 条件付き
SELECT * FROM users WHERE age >= 20;

-- 複数の条件
SELECT * FROM users WHERE age >= 20 AND city = '東京';

-- OR条件
SELECT * FROM users WHERE city = '東京' OR city = '大阪';
```

---

## WHERE（条件）

**説明**: データを絞り込む条件を指定する。

**英語**: WHERE

**演算子**:
```sql
-- 等しい
SELECT * FROM users WHERE age = 25;

-- 等しくない
SELECT * FROM users WHERE age != 25;
SELECT * FROM users WHERE age <> 25;

-- より大きい/小さい
SELECT * FROM users WHERE age > 20;
SELECT * FROM users WHERE age <= 30;

-- 範囲
SELECT * FROM users WHERE age BETWEEN 20 AND 30;

-- リストに含まれる
SELECT * FROM users WHERE city IN ('東京', '大阪', '名古屋');

-- パターンマッチ
SELECT * FROM users WHERE name LIKE '太%';  -- 太で始まる
SELECT * FROM users WHERE email LIKE '%@gmail.com';  -- gmail.com で終わる

-- NULL チェック
SELECT * FROM users WHERE phone IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;
```

---

## ORDER BY（並び替え）

**説明**: 結果を並び替える。

**英語**: ORDER BY

**例**:
```sql
-- 昇順（小さい順）
SELECT * FROM users ORDER BY age ASC;
SELECT * FROM users ORDER BY age;  -- ASCは省略可

-- 降順（大きい順）
SELECT * FROM users ORDER BY age DESC;

-- 複数カラムで並び替え
SELECT * FROM users ORDER BY city ASC, age DESC;
```

---

## LIMIT / OFFSET（件数制限）

**説明**: 取得する件数を制限する。

**英語**: LIMIT, OFFSET

**例**:
```sql
-- 最初の10件
SELECT * FROM users LIMIT 10;

-- 11件目から10件（ページネーション）
SELECT * FROM users LIMIT 10 OFFSET 10;

-- 別の書き方
SELECT * FROM users LIMIT 10, 10;  -- MySQL
```

---

## INSERT（挿入）

**説明**: 新しいデータを追加する。

**英語**: INSERT

**例**:
```sql
-- 1件挿入
INSERT INTO users (name, email, age)
VALUES ('太郎', 'taro@example.com', 25);

-- 複数件挿入
INSERT INTO users (name, email, age) VALUES
  ('太郎', 'taro@ex.com', 25),
  ('花子', 'hanako@ex.com', 30),
  ('次郎', 'jiro@ex.com', 22);

-- すべてのカラムに値を入れる場合（カラム名省略可）
INSERT INTO users VALUES (1, '太郎', 'taro@ex.com', 25);
```

---

## UPDATE（更新）

**説明**: 既存のデータを更新する。

**英語**: UPDATE

**例**:
```sql
-- 1件更新
UPDATE users
SET age = 26
WHERE id = 1;

-- 複数カラム更新
UPDATE users
SET name = '太郎2', age = 26
WHERE id = 1;

-- 条件に合うすべてを更新
UPDATE users
SET city = '東京'
WHERE city = '東京都';

-- すべて更新（危険！）
UPDATE users SET status = 'active';
```

**注意**: WHERE を忘れると全レコードが更新される

---

## DELETE（削除）

**説明**: データを削除する。

**英語**: DELETE

**例**:
```sql
-- 1件削除
DELETE FROM users WHERE id = 1;

-- 条件に合うすべてを削除
DELETE FROM users WHERE age < 18;

-- すべて削除（危険！）
DELETE FROM users;
```

**注意**: WHERE を忘れると全レコードが削除される

---

## CREATE TABLE（テーブル作成）

**説明**: 新しいテーブルを作成する。

**英語**: CREATE TABLE

**例**:
```sql
CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  email VARCHAR(100) UNIQUE,
  age INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**制約**:
- `PRIMARY KEY`: 主キー
- `AUTO_INCREMENT`: 自動採番
- `NOT NULL`: 必須
- `UNIQUE`: 重複不可
- `DEFAULT`: デフォルト値

---

## ALTER TABLE（テーブル変更）

**説明**: 既存のテーブル構造を変更する。

**英語**: ALTER TABLE

**例**:
```sql
-- カラム追加
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- カラム削除
ALTER TABLE users DROP COLUMN phone;

-- カラム変更
ALTER TABLE users MODIFY COLUMN age BIGINT;

-- カラム名変更
ALTER TABLE users RENAME COLUMN old_name TO new_name;
```

---

## DROP TABLE（テーブル削除）

**説明**: テーブルを削除する。

**英語**: DROP TABLE

**例**:
```sql
-- テーブル削除
DROP TABLE users;

-- 存在する場合のみ削除
DROP TABLE IF EXISTS users;
```

**注意**: データも全て削除される

---

## JOIN（結合）

**説明**: 複数のテーブルを結合してデータを取得する。

**英語**: JOIN

### INNER JOIN（内部結合）
両方のテーブルに存在するデータのみ
```sql
SELECT users.name, posts.title
FROM users
INNER JOIN posts ON users.id = posts.user_id;
```

### LEFT JOIN（左外部結合）
左側のテーブルのデータはすべて、右側は一致するもののみ
```sql
SELECT users.name, posts.title
FROM users
LEFT JOIN posts ON users.id = posts.user_id;
```

### RIGHT JOIN（右外部結合）
右側のテーブルのデータはすべて、左側は一致するもののみ
```sql
SELECT users.name, posts.title
FROM users
RIGHT JOIN posts ON users.id = posts.user_id;
```

**例**:
```sql
-- ユーザーと投稿を結合
SELECT
  users.name,
  posts.title,
  posts.created_at
FROM users
INNER JOIN posts ON users.id = posts.user_id
WHERE users.age >= 20
ORDER BY posts.created_at DESC;
```

---

## 集約関数

**説明**: 複数の行をまとめて計算する関数。

**英語**: Aggregate Function

**主な関数**:
```sql
-- 件数
SELECT COUNT(*) FROM users;
SELECT COUNT(DISTINCT city) FROM users;  -- 重複を除く

-- 合計
SELECT SUM(price) FROM orders;

-- 平均
SELECT AVG(age) FROM users;

-- 最大・最小
SELECT MAX(age) FROM users;
SELECT MIN(price) FROM products;
```

---

## GROUP BY（グループ化）

**説明**: データをグループ化して集計する。

**英語**: GROUP BY

**例**:
```sql
-- 都市ごとのユーザー数
SELECT city, COUNT(*) as user_count
FROM users
GROUP BY city;

-- 年齢ごとの平均収入
SELECT age, AVG(income) as avg_income
FROM users
GROUP BY age
ORDER BY age;

-- 複数カラムでグループ化
SELECT city, gender, COUNT(*) as count
FROM users
GROUP BY city, gender;
```

---

## HAVING（グループ化後の条件）

**説明**: GROUP BY の結果に条件を付ける。

**英語**: HAVING

**例**:
```sql
-- ユーザーが10人以上いる都市
SELECT city, COUNT(*) as user_count
FROM users
GROUP BY city
HAVING COUNT(*) >= 10;

-- WHERE と HAVING の違い
SELECT city, COUNT(*) as user_count
FROM users
WHERE age >= 20  -- グループ化前の条件
GROUP BY city
HAVING COUNT(*) >= 10;  -- グループ化後の条件
```

---

## サブクエリ

**説明**: クエリの中に別のクエリを入れ子にする。

**英語**: Subquery

**例**:
```sql
-- 平均年齢より上のユーザー
SELECT name, age
FROM users
WHERE age > (SELECT AVG(age) FROM users);

-- IN を使う
SELECT name
FROM users
WHERE id IN (SELECT user_id FROM posts WHERE views > 1000);

-- EXISTS を使う
SELECT name
FROM users u
WHERE EXISTS (
  SELECT 1 FROM posts p WHERE p.user_id = u.id
);
```

---

## CASE（条件分岐）

**説明**: SQL内で条件分岐する。

**英語**: CASE

**例**:
```sql
SELECT
  name,
  age,
  CASE
    WHEN age < 20 THEN '未成年'
    WHEN age < 60 THEN '成人'
    ELSE 'シニア'
  END as age_group
FROM users;

-- 集計と組み合わせ
SELECT
  COUNT(CASE WHEN age < 20 THEN 1 END) as under_20,
  COUNT(CASE WHEN age >= 20 THEN 1 END) as over_20
FROM users;
```

---

## トランザクション

**説明**: 複数の操作を1つの単位として実行する。

**英語**: Transaction

**例**:
```sql
-- トランザクション開始
BEGIN;
-- または
START TRANSACTION;

-- 操作
UPDATE accounts SET balance = balance - 1000 WHERE user_id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE user_id = 2;

-- コミット（確定）
COMMIT;

-- ロールバック（取り消し）
ROLLBACK;
```

---

## インデックス

**説明**: 検索を高速化する索引。

**英語**: Index

**例**:
```sql
-- インデックス作成
CREATE INDEX idx_email ON users(email);

-- 複合インデックス
CREATE INDEX idx_name_age ON users(name, age);

-- ユニークインデックス
CREATE UNIQUE INDEX idx_email ON users(email);

-- インデックス削除
DROP INDEX idx_email ON users;
```

---

## ビュー

**説明**: クエリに名前をつけて保存したもの。仮想的なテーブル。

**英語**: View

**例**:
```sql
-- ビュー作成
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE status = 'active';

-- ビューを使う（テーブルのように扱える）
SELECT * FROM active_users;

-- ビュー削除
DROP VIEW active_users;
```

---

## UNION（結合）

**説明**: 複数のSELECT結果を縦に結合する。

**英語**: UNION

**例**:
```sql
-- 重複を除いて結合
SELECT name FROM users_2023
UNION
SELECT name FROM users_2024;

-- 重複を残して結合
SELECT name FROM users_2023
UNION ALL
SELECT name FROM users_2024;
```

---

## 文字列関数

**説明**: 文字列を操作する関数。

**例**:
```sql
-- 連結
SELECT CONCAT(first_name, ' ', last_name) as full_name FROM users;

-- 長さ
SELECT name, LENGTH(name) FROM users;

-- 大文字・小文字
SELECT UPPER(name), LOWER(name) FROM users;

-- 部分文字列
SELECT SUBSTRING(email, 1, 5) FROM users;

-- 置換
SELECT REPLACE(text, '旧', '新') FROM posts;

-- トリム
SELECT TRIM(name) FROM users;
```

---

## 日付関数

**説明**: 日付を操作する関数。

**例**:
```sql
-- 現在日時
SELECT NOW();
SELECT CURRENT_TIMESTAMP;

-- 現在日付
SELECT CURDATE();
SELECT CURRENT_DATE;

-- 日付の加算・減算
SELECT DATE_ADD(NOW(), INTERVAL 7 DAY);
SELECT DATE_SUB(NOW(), INTERVAL 1 MONTH);

-- 日付の差
SELECT DATEDIFF(end_date, start_date) FROM events;

-- フォーマット
SELECT DATE_FORMAT(created_at, '%Y-%m-%d') FROM users;

-- 年月日の抽出
SELECT YEAR(created_at), MONTH(created_at), DAY(created_at) FROM users;
```

---

## DISTINCT（重複除去）

**説明**: 重複を除いてユニークな値を取得する。

**英語**: DISTINCT

**例**:
```sql
-- 重複を除く
SELECT DISTINCT city FROM users;

-- 複数カラムの組み合わせで重複除去
SELECT DISTINCT city, age FROM users;

-- 件数
SELECT COUNT(DISTINCT city) FROM users;
```

---

## NULL の扱い

**説明**: NULL値の操作。

**例**:
```sql
-- NULL チェック
SELECT * FROM users WHERE phone IS NULL;
SELECT * FROM users WHERE phone IS NOT NULL;

-- NULL を別の値に置き換え
SELECT name, COALESCE(phone, '未登録') as phone FROM users;
SELECT name, IFNULL(phone, '未登録') as phone FROM users;  -- MySQL

-- NULL を含む演算
SELECT price * quantity as total FROM orders;  -- どちらかがNULLなら結果もNULL
```

---

## エイリアス（別名）

**説明**: テーブルやカラムに別名をつける。

**英語**: Alias

**例**:
```sql
-- カラムに別名
SELECT name AS user_name, age AS user_age FROM users;
SELECT name user_name FROM users;  -- AS は省略可

-- テーブルに別名
SELECT u.name, p.title
FROM users AS u
INNER JOIN posts AS p ON u.id = p.user_id;
```

---

## EXPLAIN（実行計画）

**説明**: クエリがどのように実行されるかを確認する。

**英語**: EXPLAIN

**例**:
```sql
EXPLAIN SELECT * FROM users WHERE email = 'taro@example.com';
```

**出力**:
- どのインデックスが使われるか
- どの順序でテーブルにアクセスするか
- 何行スキャンするか

**用途**: パフォーマンスの最適化

---

## よく使うパターン

### ページネーション
```sql
-- 1ページ目（1-10件）
SELECT * FROM posts ORDER BY created_at DESC LIMIT 10 OFFSET 0;

-- 2ページ目（11-20件）
SELECT * FROM posts ORDER BY created_at DESC LIMIT 10 OFFSET 10;
```

### ランキング
```sql
SELECT
  name,
  score,
  RANK() OVER (ORDER BY score DESC) as rank
FROM users
ORDER BY score DESC
LIMIT 10;
```

### 存在チェック
```sql
SELECT EXISTS(SELECT 1 FROM users WHERE email = 'test@ex.com') as exists;
```

### 一括更新
```sql
UPDATE users
SET status = CASE
  WHEN age < 18 THEN 'minor'
  WHEN age >= 65 THEN 'senior'
  ELSE 'adult'
END;
```

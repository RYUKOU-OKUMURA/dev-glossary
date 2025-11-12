# バックエンド (Backend)

サーバー側の処理や、データベースとの連携について学びます。

## バックエンドとは

**説明**: Webアプリケーションのサーバー側の処理。データの保存、ビジネスロジック、認証などを担当。

**英語**: Backend / Server-side

---

## サーバー (Server)

**説明**: クライアント（ブラウザ）からのリクエストを受けて処理を行い、レスポンスを返すプログラム。

**英語**: Server

**例** (Node.js):
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello World!');
});

server.listen(3000, () => {
  console.log('サーバーが起動しました: http://localhost:3000');
});
```

---

## API

**説明**: アプリケーション間でデータをやり取りするための仕組み。

**英語**: API (Application Programming Interface)

**REST API の例**:
```javascript
// ユーザー一覧を取得
GET /api/users

// 特定のユーザーを取得
GET /api/users/123

// ユーザーを作成
POST /api/users
{
  "name": "太郎",
  "email": "taro@example.com"
}

// ユーザーを更新
PUT /api/users/123
{
  "name": "太郎2"
}

// ユーザーを削除
DELETE /api/users/123
```

---

## REST

**説明**: WebAPIの設計思想の1つ。HTTPメソッドとURLでリソースを操作する。

**英語**: REST (Representational State Transfer)

**RESTの原則**:
- URLでリソースを表現
- HTTPメソッドで操作を表現
- ステートレス（状態を持たない）

**例**:
```
GET    /users       # 一覧取得
GET    /users/:id   # 詳細取得
POST   /users       # 新規作成
PUT    /users/:id   # 更新
DELETE /users/:id   # 削除
```

---

## エンドポイント (Endpoint)

**説明**: APIにアクセスするためのURL。

**英語**: Endpoint

**例**:
```javascript
// エンドポイントの定義 (Express.js)
app.get('/api/users', (req, res) => {
  // ユーザー一覧を返す
  res.json(users);
});

app.post('/api/users', (req, res) => {
  // 新しいユーザーを作成
  const newUser = req.body;
  users.push(newUser);
  res.status(201).json(newUser);
});
```

---

## Express.js

**説明**: Node.jsのWebアプリケーションフレームワーク。

**英語**: Express.js

**例**:
```javascript
const express = require('express');
const app = express();

// ミドルウェア
app.use(express.json());  // JSONパース

// ルーティング
app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.get('/api/users', (req, res) => {
  res.json([
    { id: 1, name: '太郎' },
    { id: 2, name: '花子' }
  ]);
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

---

## ミドルウェア (Middleware)

**説明**: リクエストとレスポンスの間で実行される処理。

**英語**: Middleware

**例**:
```javascript
// ログを出力するミドルウェア
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();  // 次の処理へ
});

// 認証チェックのミドルウェア
function authMiddleware(req, res, next) {
  const token = req.headers.authorization;
  if (!token) {
    return res.status(401).json({ error: '認証が必要です' });
  }
  // トークンを検証
  next();
}

app.get('/api/private', authMiddleware, (req, res) => {
  res.json({ message: '認証済みユーザーのみアクセス可能' });
});
```

**用途**:
- ログ記録
- 認証・認可
- エラーハンドリング
- リクエストの加工

---

## データベース (Database)

**説明**: データを永続的に保存する仕組み。

**英語**: Database

**種類**:

### リレーショナルデータベース (RDB)
- MySQL, PostgreSQL, SQLite
- テーブル形式でデータを管理
- SQLで操作

### NoSQLデータベース
- MongoDB, Redis, DynamoDB
- 柔軟なデータ構造
- スキーマレス

---

## ORM

**説明**: データベースの操作をオブジェクト指向的に行えるようにするツール。

**英語**: ORM (Object-Relational Mapping)

**例** (Prisma):
```javascript
// モデル定義
model User {
  id    Int     @id @default(autoincrement())
  name  String
  email String  @unique
  posts Post[]
}

// データの操作
// SQLを書かずにデータベース操作ができる
const user = await prisma.user.create({
  data: {
    name: '太郎',
    email: 'taro@example.com'
  }
});

const users = await prisma.user.findMany({
  where: {
    name: {
      contains: '太郎'
    }
  }
});
```

---

## 認証 (Authentication)

**説明**: ユーザーが誰であるかを確認すること。

**英語**: Authentication

**方法**:

### セッション認証
```javascript
// ログイン
app.post('/login', (req, res) => {
  const { email, password } = req.body;

  // ユーザー確認
  const user = findUser(email);
  if (user && checkPassword(password, user.password)) {
    req.session.userId = user.id;  // セッションに保存
    res.json({ success: true });
  }
});

// 認証チェック
function requireAuth(req, res, next) {
  if (!req.session.userId) {
    return res.status(401).json({ error: '未認証' });
  }
  next();
}
```

### JWT (JSON Web Token)
```javascript
const jwt = require('jsonwebtoken');

// トークン生成
app.post('/login', (req, res) => {
  const user = findUser(req.body.email);
  if (user) {
    const token = jwt.sign(
      { userId: user.id },
      'secret-key',
      { expiresIn: '24h' }
    );
    res.json({ token });
  }
});

// トークン検証
function verifyToken(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  try {
    const decoded = jwt.verify(token, 'secret-key');
    req.userId = decoded.userId;
    next();
  } catch (error) {
    res.status(401).json({ error: '無効なトークン' });
  }
}
```

---

## 認可 (Authorization)

**説明**: 認証されたユーザーが特定の操作を行う権限があるかを確認すること。

**英語**: Authorization

**例**:
```javascript
// ロールベースの認可
function requireRole(role) {
  return (req, res, next) => {
    if (req.user.role !== role) {
      return res.status(403).json({ error: '権限がありません' });
    }
    next();
  };
}

// 管理者のみアクセス可能
app.delete('/api/users/:id', requireRole('admin'), (req, res) => {
  // ユーザー削除処理
});
```

---

## CORS

**説明**: 異なるオリジン間でのリソース共有を制御する仕組み。

**英語**: CORS (Cross-Origin Resource Sharing)

**例**:
```javascript
// Express.js での設定
const cors = require('cors');

// すべてのオリジンを許可
app.use(cors());

// 特定のオリジンのみ許可
app.use(cors({
  origin: 'https://example.com',
  credentials: true
}));

// 手動設定
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', '*');
  res.header('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.header('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  next();
});
```

**なぜ必要？**:
- セキュリティのため
- 悪意のあるサイトからのアクセスを防ぐ

---

## 環境変数 (Environment Variables)

**説明**: システムの設定情報を外部から渡す仕組み。秘密情報の管理に使う。

**英語**: Environment Variables

**例**:
```javascript
// .env ファイル
DATABASE_URL=postgres://user:pass@localhost/mydb
API_KEY=secret-key-here
PORT=3000

// コードで使用
require('dotenv').config();

const dbUrl = process.env.DATABASE_URL;
const apiKey = process.env.API_KEY;
const port = process.env.PORT || 3000;

app.listen(port, () => {
  console.log(`Server on port ${port}`);
});
```

**注意**:
- `.env` ファイルは Git に含めない
- `.gitignore` に追加する

---

## バリデーション (Validation)

**説明**: 入力データが正しい形式かチェックすること。

**英語**: Validation

**例**:
```javascript
// 手動バリデーション
app.post('/api/users', (req, res) => {
  const { name, email, age } = req.body;

  // バリデーション
  if (!name || name.length < 2) {
    return res.status(400).json({ error: '名前は2文字以上必要です' });
  }

  if (!email.includes('@')) {
    return res.status(400).json({ error: '無効なメールアドレスです' });
  }

  if (age < 0 || age > 150) {
    return res.status(400).json({ error: '無効な年齢です' });
  }

  // データ保存
});

// ライブラリを使用 (Joi)
const Joi = require('joi');

const userSchema = Joi.object({
  name: Joi.string().min(2).required(),
  email: Joi.string().email().required(),
  age: Joi.number().integer().min(0).max(150)
});

app.post('/api/users', (req, res) => {
  const { error, value } = userSchema.validate(req.body);
  if (error) {
    return res.status(400).json({ error: error.details[0].message });
  }
  // データ保存
});
```

---

## エラーハンドリング

**説明**: エラーが発生した時の処理。

**英語**: Error Handling

**例**:
```javascript
// 個別のエラー処理
app.get('/api/users/:id', async (req, res) => {
  try {
    const user = await findUser(req.params.id);
    if (!user) {
      return res.status(404).json({ error: 'ユーザーが見つかりません' });
    }
    res.json(user);
  } catch (error) {
    console.error(error);
    res.status(500).json({ error: 'サーバーエラー' });
  }
});

// グローバルエラーハンドラー
app.use((error, req, res, next) => {
  console.error(error);

  // カスタムエラー
  if (error.name === 'ValidationError') {
    return res.status(400).json({ error: error.message });
  }

  // その他のエラー
  res.status(500).json({ error: 'サーバーエラーが発生しました' });
});
```

---

## ロギング (Logging)

**説明**: アプリケーションの動作やエラーを記録すること。

**英語**: Logging

**例**:
```javascript
// シンプルなロギング
console.log('INFO: Server started');
console.error('ERROR: Database connection failed');

// ライブラリを使用 (Winston)
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});

logger.info('User logged in', { userId: 123 });
logger.error('Failed to save data', { error: err.message });
```

---

## キャッシュ (Cache)

**説明**: よく使うデータを一時的に保存して、高速にアクセスできるようにする。

**英語**: Cache

**例**:
```javascript
// メモリキャッシュ（シンプル）
const cache = {};

app.get('/api/users/:id', async (req, res) => {
  const userId = req.params.id;

  // キャッシュをチェック
  if (cache[userId]) {
    return res.json(cache[userId]);
  }

  // データベースから取得
  const user = await findUser(userId);

  // キャッシュに保存
  cache[userId] = user;

  res.json(user);
});

// Redisを使用
const redis = require('redis');
const client = redis.createClient();

app.get('/api/users/:id', async (req, res) => {
  const userId = req.params.id;

  // Redisから取得を試みる
  const cached = await client.get(`user:${userId}`);
  if (cached) {
    return res.json(JSON.parse(cached));
  }

  // データベースから取得
  const user = await findUser(userId);

  // Redisに保存（1時間）
  await client.setEx(`user:${userId}`, 3600, JSON.stringify(user));

  res.json(user);
});
```

---

## WebSocket

**説明**: サーバーとクライアント間でリアルタイム双方向通信を行う技術。

**英語**: WebSocket

**例**:
```javascript
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('クライアント接続');

  // メッセージ受信
  ws.on('message', (message) => {
    console.log('受信:', message);

    // 全クライアントに送信
    wss.clients.forEach((client) => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(message);
      }
    });
  });

  // 接続終了
  ws.on('close', () => {
    console.log('クライアント切断');
  });
});
```

**用途**:
- チャットアプリ
- リアルタイム通知
- オンラインゲーム
- 株価のリアルタイム表示

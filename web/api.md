# API設計・通信

API（Application Programming Interface）は、ソフトウェア同士が通信するための仕組みです。
適切なAPI設計は、保守性・拡張性・開発者体験に大きく影響します。

## 📦 基本概念

### API (Application Programming Interface)
**読み**: エーピーアイ
**意味**: アプリケーション間でデータをやり取りするためのインターフェース

**種類**:
- **Web API**: HTTP/HTTPS経由で通信（REST、GraphQL、gRPC）
- **ライブラリAPI**: プログラミング言語の関数・メソッド
- **OS API**: オペレーティングシステムの機能

---

## 🌐 REST API

### REST (REpresentational State Transfer)
**読み**: レスト
**意味**: リソースを中心とした設計思想のWeb API。HTTPメソッドとURLでリソースを操作

### HTTPメソッド

| メソッド | 意味 | 用途 | べき等性 |
|---------|------|------|---------|
| **GET** | 取得 | リソースの取得 | ✅ Yes |
| **POST** | 作成 | リソースの作成 | ❌ No |
| **PUT** | 更新（全体） | リソースの完全な置き換え | ✅ Yes |
| **PATCH** | 更新（一部） | リソースの部分更新 | ❌ No |
| **DELETE** | 削除 | リソースの削除 | ✅ Yes |

---

### べき等性 (Idempotence)
**読み**: べきとうせい、アイデンポテンシー
**意味**: 同じ操作を何度実行しても、結果が同じになる性質

```javascript
// ✅ べき等: GETは何度実行しても同じ結果
GET /users/1

// ✅ べき等: DELETEは何度実行しても結果は同じ（存在しなくなる）
DELETE /users/1

// ❌ べき等でない: POSTは実行するたびに新しいリソースが作成される
POST /users
```

---

### REST API の設計例

```javascript
// ユーザーリソースのCRUD

// CREATE: 新しいユーザーを作成
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com"
}

// READ: すべてのユーザーを取得
GET /api/users

// READ: 特定のユーザーを取得
GET /api/users/123

// UPDATE: ユーザー情報を完全に更新（PUT）
PUT /api/users/123
Content-Type: application/json

{
  "name": "John Smith",
  "email": "john.smith@example.com"
}

// UPDATE: ユーザー情報を部分的に更新（PATCH）
PATCH /api/users/123
Content-Type: application/json

{
  "email": "newemail@example.com"
}

// DELETE: ユーザーを削除
DELETE /api/users/123
```

---

### ネストしたリソース

```javascript
// ユーザーの投稿を取得
GET /api/users/123/posts

// ユーザーの特定の投稿を取得
GET /api/users/123/posts/456

// ユーザーの新しい投稿を作成
POST /api/users/123/posts
```

---

### クエリパラメータ

```javascript
// フィルタリング
GET /api/users?role=admin

// ソート
GET /api/users?sort=name&order=asc

// ページネーション
GET /api/users?page=2&limit=20

// 検索
GET /api/users?search=john

// 複数の条件
GET /api/users?role=admin&sort=created_at&order=desc&page=1&limit=10
```

---

### HTTPステータスコード

| コード | 意味 | 使いどころ |
|-------|------|-----------|
| **200 OK** | 成功 | GET、PUT、PATCHの成功 |
| **201 Created** | 作成成功 | POSTでリソース作成成功 |
| **204 No Content** | 成功（レスポンスなし） | DELETE成功 |
| **400 Bad Request** | 不正なリクエスト | バリデーションエラー |
| **401 Unauthorized** | 未認証 | 認証が必要 |
| **403 Forbidden** | 権限なし | 認証済みだが権限がない |
| **404 Not Found** | 見つからない | リソースが存在しない |
| **409 Conflict** | 競合 | 重複、楽観的ロック失敗 |
| **422 Unprocessable Entity** | 処理できない | バリデーションエラー |
| **500 Internal Server Error** | サーバーエラー | 予期しないエラー |
| **503 Service Unavailable** | サービス利用不可 | メンテナンス中 |

---

### REST API実装例（Express）

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// GET: すべてのユーザーを取得
app.get('/api/users', async (req, res) => {
  try {
    const { page = 1, limit = 10, sort = 'created_at' } = req.query;

    const users = await db.query(
      'SELECT * FROM users ORDER BY ? LIMIT ? OFFSET ?',
      [sort, parseInt(limit), (page - 1) * limit]
    );

    res.json({
      data: users,
      pagination: {
        page: parseInt(page),
        limit: parseInt(limit),
        total: await db.count('users')
      }
    });
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// GET: 特定のユーザーを取得
app.get('/api/users/:id', async (req, res) => {
  try {
    const user = await db.query('SELECT * FROM users WHERE id = ?', [req.params.id]);

    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }

    res.json(user);
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// POST: 新しいユーザーを作成
app.post('/api/users', async (req, res) => {
  try {
    const { name, email } = req.body;

    // バリデーション
    if (!name || !email) {
      return res.status(400).json({
        error: 'Validation error',
        details: {
          name: !name ? 'Name is required' : undefined,
          email: !email ? 'Email is required' : undefined
        }
      });
    }

    const user = await db.query(
      'INSERT INTO users (name, email) VALUES (?, ?)',
      [name, email]
    );

    res.status(201).json(user);
  } catch (error) {
    if (error.code === 'ER_DUP_ENTRY') {
      return res.status(409).json({ error: 'Email already exists' });
    }
    res.status(500).json({ error: 'Internal server error' });
  }
});

// PATCH: ユーザー情報を部分更新
app.patch('/api/users/:id', async (req, res) => {
  try {
    const updates = req.body;
    const allowedFields = ['name', 'email'];

    // 許可されたフィールドのみ更新
    const filteredUpdates = Object.keys(updates)
      .filter(key => allowedFields.includes(key))
      .reduce((obj, key) => {
        obj[key] = updates[key];
        return obj;
      }, {});

    const user = await db.query(
      'UPDATE users SET ? WHERE id = ?',
      [filteredUpdates, req.params.id]
    );

    if (!user.affectedRows) {
      return res.status(404).json({ error: 'User not found' });
    }

    res.json(user);
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});

// DELETE: ユーザーを削除
app.delete('/api/users/:id', async (req, res) => {
  try {
    const result = await db.query('DELETE FROM users WHERE id = ?', [req.params.id]);

    if (!result.affectedRows) {
      return res.status(404).json({ error: 'User not found' });
    }

    res.status(204).send();
  } catch (error) {
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

---

## 🔷 GraphQL

### GraphQL とは
**読み**: グラフキューエル
**意味**: クエリ言語とランタイムを組み合わせたAPI仕様。クライアントが必要なデータだけを指定して取得できる

**REST との違い**:
- REST: 複数のエンドポイント
- GraphQL: 単一のエンドポイント

### GraphQL の基本

```graphql
# スキーマ定義
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}

type Query {
  user(id: ID!): User
  users: [User!]!
  post(id: ID!): Post
}

type Mutation {
  createUser(name: String!, email: String!): User!
  updateUser(id: ID!, name: String, email: String): User!
  deleteUser(id: ID!): Boolean!
}
```

### クエリ例

```graphql
# ユーザー情報と投稿を一度に取得
query {
  user(id: "123") {
    name
    email
    posts {
      title
      content
    }
  }
}

# レスポンス
{
  "data": {
    "user": {
      "name": "John Doe",
      "email": "john@example.com",
      "posts": [
        {
          "title": "First Post",
          "content": "Hello World"
        }
      ]
    }
  }
}
```

### Mutation（データ変更）

```graphql
mutation {
  createUser(name: "Jane Doe", email: "jane@example.com") {
    id
    name
    email
  }
}
```

### GraphQL実装例（Apollo Server）

```javascript
const { ApolloServer, gql } = require('apollo-server');

// スキーマ定義
const typeDefs = gql`
  type User {
    id: ID!
    name: String!
    email: String!
  }

  type Query {
    users: [User!]!
    user(id: ID!): User
  }

  type Mutation {
    createUser(name: String!, email: String!): User!
  }
`;

// リゾルバー（データ取得ロジック）
const resolvers = {
  Query: {
    users: async () => {
      return await db.query('SELECT * FROM users');
    },
    user: async (_, { id }) => {
      return await db.query('SELECT * FROM users WHERE id = ?', [id]);
    }
  },
  Mutation: {
    createUser: async (_, { name, email }) => {
      const user = await db.query(
        'INSERT INTO users (name, email) VALUES (?, ?)',
        [name, email]
      );
      return user;
    }
  }
};

const server = new ApolloServer({ typeDefs, resolvers });

server.listen().then(({ url }) => {
  console.log(`Server ready at ${url}`);
});
```

**GraphQLのメリット**:
- 過不足なくデータを取得（Over-fetching / Under-fetching の解消）
- 複数リソースを1回のリクエストで取得
- 強力な型システム

**デメリット**:
- キャッシュが複雑
- N+1問題に注意が必要
- 学習コストが高い

---

## ⚡ gRPC

### gRPC とは
**読み**: ジーアールピーシー
**意味**: Googleが開発した高速なRPC（Remote Procedure Call）フレームワーク。Protocol Buffersを使用

**特徴**:
- バイナリプロトコル（高速）
- HTTP/2ベース
- ストリーミング対応
- 多言語対応

### Protocol Buffers（protobuf）

```protobuf
// user.proto
syntax = "proto3";

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
}

message GetUserRequest {
  int32 id = 1;
}

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(Empty) returns (stream User);
}
```

**gRPCの使いどころ**:
- マイクロサービス間通信
- リアルタイム通信
- 低レイテンシが重要な場合

---

## 🔌 WebSocket

### WebSocket とは
**読み**: ウェブソケット
**意味**: サーバーとクライアント間で双方向のリアルタイム通信を行うプロトコル

**HTTP との違い**:
- HTTP: リクエスト/レスポンス（一方向）
- WebSocket: 双方向・永続的な接続

### WebSocket実装例

```javascript
// サーバー側（Node.js + ws）
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('Client connected');

  // メッセージを受信
  ws.on('message', (message) => {
    console.log('Received:', message);

    // すべてのクライアントにブロードキャスト
    wss.clients.forEach((client) => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(message);
      }
    });
  });

  // 接続が切断
  ws.on('close', () => {
    console.log('Client disconnected');
  });

  // 初回メッセージを送信
  ws.send('Welcome to WebSocket server!');
});
```

```javascript
// クライアント側
const socket = new WebSocket('ws://localhost:8080');

// 接続が確立
socket.addEventListener('open', (event) => {
  console.log('Connected to server');
  socket.send('Hello Server!');
});

// メッセージを受信
socket.addEventListener('message', (event) => {
  console.log('Message from server:', event.data);
});

// エラー処理
socket.addEventListener('error', (error) => {
  console.error('WebSocket error:', error);
});

// 接続が切断
socket.addEventListener('close', (event) => {
  console.log('Disconnected from server');
});
```

**WebSocketの使いどころ**:
- チャットアプリ
- リアルタイムダッシュボード
- オンラインゲーム
- 株価のリアルタイム更新

---

## 📄 API仕様・ドキュメント

### OpenAPI / Swagger
**読み**: オープンエーピーアイ、スワッガー
**意味**: REST APIの仕様を記述するための標準フォーマット

```yaml
# openapi.yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0
  description: A simple user management API

servers:
  - url: https://api.example.com/v1

paths:
  /users:
    get:
      summary: Get all users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 10
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'

    post:
      summary: Create a new user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: User created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'

  /users/{id}:
    get:
      summary: Get a specific user
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Successful response
        '404':
          description: User not found

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        email:
          type: string
          format: email

    CreateUserRequest:
      type: object
      required:
        - name
        - email
      properties:
        name:
          type: string
        email:
          type: string
          format: email
```

---

### APIバージョニング

```javascript
// URLバージョニング（推奨）
GET /api/v1/users
GET /api/v2/users

// ヘッダーバージョニング
GET /api/users
Header: Accept: application/vnd.myapp.v1+json

// クエリパラメータバージョニング
GET /api/users?version=1
```

---

## 💡 API設計のベストプラクティス

### 1. 一貫性のある命名
```javascript
// ✅ Good
GET /api/users
GET /api/posts
GET /api/comments

// ❌ Bad
GET /api/user
GET /api/getAllPosts
GET /api/comment-list
```

### 2. エラーレスポンスの統一
```javascript
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      }
    ]
  }
}
```

### 3. レート制限
```javascript
// レスポンスヘッダー
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000
```

### 4. ページネーション
```javascript
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "totalPages": 10
  }
}
```

---

## 🔗 関連用語

- [HTTP](./http.md) - HTTPプロトコルの詳細
- [バックエンド](./backend.md) - API実装
- [非同期処理](../advanced/async.md) - API呼び出し

---

## 📚 参考リソース

- REST API Best Practices: https://restfulapi.net/
- GraphQL: https://graphql.org/
- gRPC: https://grpc.io/
- OpenAPI Specification: https://swagger.io/specification/

# HTTP

Webの通信プロトコルについて学びます。

## HTTPとは

**説明**: WebブラウザとWebサーバーがデータをやり取りするための通信規約。

**英語**: HTTP (HyperText Transfer Protocol)

**通信の流れ**:
```
1. クライアント → サーバー: HTTPリクエスト
2. サーバー → クライアント: HTTPレスポンス
```

---

## リクエスト (Request)

**説明**: クライアントがサーバーに送る要求。

**英語**: HTTP Request

**構成**:
```
GET /api/users HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json

[リクエストボディ]
```

**要素**:
- **メソッド**: 何をしたいか（GET, POST, etc.）
- **パス**: どのリソースか（/api/users）
- **ヘッダー**: 追加情報
- **ボディ**: 送信するデータ（POSTなど）

---

## レスポンス (Response)

**説明**: サーバーがクライアントに返す応答。

**英語**: HTTP Response

**構成**:
```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 123

{
  "id": 1,
  "name": "太郎"
}
```

**要素**:
- **ステータスコード**: 結果（200, 404, etc.）
- **ヘッダー**: 追加情報
- **ボディ**: 返すデータ

---

## HTTPメソッド

**説明**: リクエストの種類を表す。何をしたいかを示す。

**英語**: HTTP Method / HTTP Verb

### GET
**説明**: データを取得する

**例**:
```javascript
// ユーザー一覧を取得
GET /api/users

// 特定のユーザーを取得
GET /api/users/123
```

**特徴**:
- データを変更しない
- URLにパラメータを含められる
- ブックマーク可能

---

### POST
**説明**: データを新規作成する

**例**:
```javascript
POST /api/users
Content-Type: application/json

{
  "name": "太郎",
  "email": "taro@example.com"
}
```

**特徴**:
- データを作成
- リクエストボディにデータを含む
- 同じリクエストを複数回送ると複数作成される

---

### PUT
**説明**: データを更新する（全体を置き換え）

**例**:
```javascript
PUT /api/users/123
Content-Type: application/json

{
  "name": "太郎",
  "email": "taro@example.com",
  "age": 25
}
```

**特徴**:
- リソース全体を更新
- 指定したフィールド以外は削除/初期化される可能性

---

### PATCH
**説明**: データを部分的に更新する

**例**:
```javascript
PATCH /api/users/123
Content-Type: application/json

{
  "name": "太郎2"  // nameだけ更新
}
```

**特徴**:
- 指定したフィールドだけ更新
- 他のフィールドはそのまま

---

### DELETE
**説明**: データを削除する

**例**:
```javascript
DELETE /api/users/123
```

**特徴**:
- リソースを削除
- ボディは通常空

---

### HEAD
**説明**: GETと同じだが、ヘッダーのみ取得（ボディなし）

**用途**: リソースの存在確認、サイズ確認

---

### OPTIONS
**説明**: サーバーがサポートしているメソッドを確認

**用途**: CORS のプリフライトリクエスト

---

## ステータスコード (Status Code)

**説明**: レスポンスの結果を表す3桁の数字。

**英語**: HTTP Status Code

### 1xx: 情報
- **100 Continue**: 処理継続中

### 2xx: 成功
- **200 OK**: 成功
- **201 Created**: 作成成功（POST）
- **204 No Content**: 成功（返すデータなし）

### 3xx: リダイレクト
- **301 Moved Permanently**: 恒久的な移転
- **302 Found**: 一時的な移転
- **304 Not Modified**: 変更なし（キャッシュ利用可）

### 4xx: クライアントエラー
- **400 Bad Request**: リクエストが不正
- **401 Unauthorized**: 認証が必要
- **403 Forbidden**: アクセス権限なし
- **404 Not Found**: リソースが見つからない
- **405 Method Not Allowed**: メソッドが許可されていない
- **422 Unprocessable Entity**: バリデーションエラー
- **429 Too Many Requests**: リクエスト過多

### 5xx: サーバーエラー
- **500 Internal Server Error**: サーバー内部エラー
- **502 Bad Gateway**: ゲートウェイエラー
- **503 Service Unavailable**: サービス利用不可
- **504 Gateway Timeout**: ゲートウェイタイムアウト

**例**:
```javascript
// Express.js でステータスコードを返す
app.post('/api/users', (req, res) => {
  const user = createUser(req.body);
  res.status(201).json(user);  // 201 Created
});

app.get('/api/users/:id', (req, res) => {
  const user = findUser(req.params.id);
  if (!user) {
    return res.status(404).json({ error: 'Not Found' });  // 404
  }
  res.status(200).json(user);  // 200 OK
});
```

---

## ヘッダー (Header)

**説明**: リクエストやレスポンスに付加する情報。

**英語**: HTTP Header

### リクエストヘッダー
```
GET /api/users HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer token123
Content-Type: application/json
```

**主要なヘッダー**:
- **Host**: アクセス先のホスト名
- **User-Agent**: クライアントの情報
- **Accept**: 受け入れ可能な形式
- **Authorization**: 認証情報
- **Content-Type**: ボディのデータ形式
- **Cookie**: クッキー

### レスポンスヘッダー
```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 123
Set-Cookie: sessionId=abc123
Cache-Control: max-age=3600
```

**主要なヘッダー**:
- **Content-Type**: レスポンスの形式
- **Content-Length**: データのサイズ
- **Set-Cookie**: クッキーの設定
- **Cache-Control**: キャッシュの制御
- **Access-Control-Allow-Origin**: CORS設定

---

## Content-Type

**説明**: データの形式を指定するヘッダー。

**英語**: Content-Type / MIME Type

**主な形式**:
```
application/json        # JSON
application/xml         # XML
text/html              # HTML
text/plain             # プレーンテキスト
application/x-www-form-urlencoded  # フォームデータ
multipart/form-data    # ファイルアップロード
image/jpeg             # JPEG画像
image/png              # PNG画像
```

**例**:
```javascript
// JSONを送信
fetch('/api/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ name: '太郎' })
});

// フォームデータを送信
const formData = new FormData();
formData.append('file', file);

fetch('/api/upload', {
  method: 'POST',
  headers: {
    'Content-Type': 'multipart/form-data'
  },
  body: formData
});
```

---

## クエリパラメータ (Query Parameters)

**説明**: URLに付加するパラメータ。データの絞り込みなどに使う。

**英語**: Query Parameters / Query String

**形式**: `?key1=value1&key2=value2`

**例**:
```
# ページネーション
GET /api/users?page=2&limit=10

# 検索
GET /api/users?search=太郎

# フィルター
GET /api/products?category=electronics&minPrice=1000

# 複数の値
GET /api/users?status=active&status=pending
```

**JavaScriptでの扱い**:
```javascript
// クライアント側
const params = new URLSearchParams({
  page: 2,
  limit: 10,
  search: '太郎'
});
fetch(`/api/users?${params}`);

// サーバー側 (Express.js)
app.get('/api/users', (req, res) => {
  const { page, limit, search } = req.query;
  console.log(page);   // "2"
  console.log(limit);  // "10"
  console.log(search); // "太郎"
});
```

---

## パスパラメータ (Path Parameters)

**説明**: URLのパスの一部として渡すパラメータ。リソースの識別に使う。

**英語**: Path Parameters / Route Parameters

**例**:
```
GET /api/users/123        # ユーザーID: 123
GET /api/posts/456/comments/789  # 投稿ID: 456, コメントID: 789
```

**定義** (Express.js):
```javascript
app.get('/api/users/:id', (req, res) => {
  const userId = req.params.id;  // "123"
  const user = findUser(userId);
  res.json(user);
});

app.get('/api/posts/:postId/comments/:commentId', (req, res) => {
  const { postId, commentId } = req.params;
  // 処理
});
```

---

## Cookie

**説明**: サーバーがクライアントに保存させる小さなデータ。

**英語**: Cookie

**用途**:
- セッション管理
- ユーザー設定の保存
- トラッキング

**例**:
```javascript
// サーバー側（設定）
res.setHeader('Set-Cookie', 'sessionId=abc123; HttpOnly; Secure');

// または
res.cookie('sessionId', 'abc123', {
  httpOnly: true,  // JavaScriptからアクセス不可
  secure: true,    // HTTPS のみ
  maxAge: 86400000 // 有効期限（ミリ秒）
});

// サーバー側（読み取り）
app.get('/api/profile', (req, res) => {
  const sessionId = req.cookies.sessionId;
  // セッションからユーザー情報を取得
});

// クライアント側（JavaScript）
document.cookie = "username=太郎; max-age=86400";
const cookies = document.cookie;  // "username=太郎; sessionId=abc123"
```

---

## セッション (Session)

**説明**: サーバー側でユーザーの状態を保持する仕組み。

**英語**: Session

**仕組み**:
```
1. ユーザーログイン
2. サーバーがセッションIDを生成
3. セッションIDをCookieでクライアントに送る
4. クライアントは以降のリクエストでセッションIDを送信
5. サーバーはセッションIDでユーザーを識別
```

**例**:
```javascript
const session = require('express-session');

app.use(session({
  secret: 'your-secret-key',
  resave: false,
  saveUninitialized: true,
  cookie: { maxAge: 86400000 }
}));

// ログイン
app.post('/login', (req, res) => {
  const user = authenticateUser(req.body);
  if (user) {
    req.session.userId = user.id;  // セッションに保存
    res.json({ success: true });
  }
});

// 認証が必要なエンドポイント
app.get('/api/profile', (req, res) => {
  if (!req.session.userId) {
    return res.status(401).json({ error: '未認証' });
  }
  const user = findUser(req.session.userId);
  res.json(user);
});

// ログアウト
app.post('/logout', (req, res) => {
  req.session.destroy();
  res.json({ success: true });
});
```

---

## HTTPS

**説明**: 暗号化されたHTTP。通信内容が保護される。

**英語**: HTTPS (HTTP Secure)

**HTTPとの違い**:
- 通信が暗号化される
- データの改ざん防止
- サーバーの正当性確認

**URL**:
- HTTP: `http://example.com`
- HTTPS: `https://example.com`

**証明書**:
- SSL/TLS証明書が必要
- Let's Encrypt で無料取得可能

---

## キャッシュ (Cache)

**説明**: レスポンスを保存して再利用することで、通信を減らす。

**英語**: HTTP Cache

**ヘッダー**:
```
# 1時間キャッシュ
Cache-Control: max-age=3600

# キャッシュしない
Cache-Control: no-cache

# 条件付きリクエスト
ETag: "abc123"
Last-Modified: Wed, 21 Oct 2023 07:28:00 GMT
```

**例**:
```javascript
// サーバー側
app.get('/api/data', (req, res) => {
  res.set('Cache-Control', 'max-age=3600');  // 1時間キャッシュ
  res.json(data);
});

// 変更確認
app.get('/api/data', (req, res) => {
  const ifNoneMatch = req.headers['if-none-match'];

  const etag = generateETag(data);

  if (ifNoneMatch === etag) {
    return res.status(304).end();  // 304 Not Modified
  }

  res.set('ETag', etag);
  res.json(data);
});
```

---

## リダイレクト (Redirect)

**説明**: クライアントを別のURLに誘導すること。

**英語**: HTTP Redirect

**例**:
```javascript
// 301: 恒久的な移転
app.get('/old-page', (req, res) => {
  res.redirect(301, '/new-page');
});

// 302: 一時的な移転
app.get('/temp', (req, res) => {
  res.redirect('/other-page');
});

// ログイン後のリダイレクト
app.post('/login', (req, res) => {
  if (authenticate(req.body)) {
    res.redirect('/dashboard');
  } else {
    res.redirect('/login?error=1');
  }
});
```

---

## REST APIの例

**説明**: RESTful APIの実装例。

**例**:
```javascript
const express = require('express');
const app = express();
app.use(express.json());

// ユーザー一覧取得
app.get('/api/users', (req, res) => {
  const { page = 1, limit = 10 } = req.query;
  const users = getUsers(page, limit);
  res.json(users);
});

// ユーザー詳細取得
app.get('/api/users/:id', (req, res) => {
  const user = getUser(req.params.id);
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(user);
});

// ユーザー作成
app.post('/api/users', (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({ error: 'Name and email required' });
  }

  const newUser = createUser({ name, email });
  res.status(201).json(newUser);
});

// ユーザー更新
app.put('/api/users/:id', (req, res) => {
  const user = updateUser(req.params.id, req.body);
  if (!user) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.json(user);
});

// ユーザー削除
app.delete('/api/users/:id', (req, res) => {
  const success = deleteUser(req.params.id);
  if (!success) {
    return res.status(404).json({ error: 'User not found' });
  }
  res.status(204).end();
});

app.listen(3000);
```

# 認証・認可

認証と認可はセキュリティの基本であり、ユーザーの身元確認とアクセス制御を行います。
この違いを理解し、安全な実装方法を学びます。

## 📦 基本概念

### 認証 (Authentication)
**読み**: にんしょう、オーセンティケーション
**意味**: 「あなたは誰ですか？」を確認すること。ユーザーの身元を確認するプロセス

**例**:
- ユーザー名とパスワードでログイン
- 指紋認証
- 顔認証
- 二段階認証

---

### 認可 (Authorization)
**読み**: にんか、オーソライゼーション
**意味**: 「あなたは何ができますか？」を確認すること。認証済みユーザーが特定のリソースにアクセスできるかを判断

**例**:
- 管理者のみが設定ページにアクセス可能
- 作成者のみが記事を編集可能
- プレミアムユーザーのみが特定機能を利用可能

---

### 認証 vs 認可

```
認証 (Authentication): "あなたは誰？"
  ↓
ログイン成功
  ↓
認可 (Authorization): "あなたは何ができる？"
  ↓
リソースへのアクセス許可/拒否
```

---

## 🔐 認証方式

### 1. パスワード認証

#### パスワードのハッシュ化
**絶対にやってはいけない**: パスワードの平文保存

```javascript
// ❌ 絶対にダメ
const password = req.body.password;
await db.query('INSERT INTO users (email, password) VALUES (?, ?)',
  [email, password]);
```

#### ✅ 正しい方法: bcrypt でハッシュ化

```javascript
const bcrypt = require('bcrypt');
const saltRounds = 12;  // コストファクター（高いほど安全だが遅い）

// ユーザー登録時
async function registerUser(email, password) {
  // パスワードをハッシュ化
  const hashedPassword = await bcrypt.hash(password, saltRounds);

  await db.query(
    'INSERT INTO users (email, password_hash) VALUES (?, ?)',
    [email, hashedPassword]
  );
}

// ログイン時
async function loginUser(email, password) {
  const user = await db.query(
    'SELECT * FROM users WHERE email = ?',
    [email]
  );

  if (!user) {
    return null;  // ユーザーが存在しない
  }

  // パスワードを検証
  const isValid = await bcrypt.compare(password, user.password_hash);

  if (isValid) {
    return user;
  } else {
    return null;
  }
}
```

**重要な用語**:

#### ハッシュ化 (Hashing)
**意味**: 元に戻せない一方向の暗号化

```javascript
// "password123" → "$2b$12$KIXxKj..."
// 同じパスワードでも毎回違うハッシュ値（ソルト付きの場合）
```

#### ソルト (Salt)
**意味**: ハッシュ化の前にパスワードに追加するランダムな文字列。レインボーテーブル攻撃を防ぐ

```javascript
// ソルトなし: "password123" → 常に同じハッシュ
// ソルト付き: "password123" + "ランダム文字列" → 毎回違うハッシュ

// bcryptは自動的にソルトを生成・保存
```

---

### 2. セッション認証

#### セッションの仕組み
1. ユーザーがログイン
2. サーバーがセッションIDを生成
3. セッションIDをCookieでブラウザに送信
4. 以降のリクエストでセッションIDを送信

```javascript
const express = require('express');
const session = require('express-session');

const app = express();

app.use(session({
  secret: process.env.SESSION_SECRET,  // 必ず環境変数から
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: true,      // HTTPSのみ
    httpOnly: true,    // JavaScriptからアクセス不可
    maxAge: 24 * 60 * 60 * 1000,  // 24時間
    sameSite: 'strict'  // CSRF対策
  }
}));

// ログイン
app.post('/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await loginUser(email, password);

  if (user) {
    // セッションIDを再生成（セッション固定攻撃を防ぐ）
    req.session.regenerate((err) => {
      if (err) return res.status(500).send('Error');

      // セッションにユーザー情報を保存
      req.session.userId = user.id;
      req.session.email = user.email;

      res.json({ message: 'Logged in successfully' });
    });
  } else {
    res.status(401).send('Invalid credentials');
  }
});

// 認証が必要なエンドポイント
app.get('/profile', (req, res) => {
  if (!req.session.userId) {
    return res.status(401).send('Not authenticated');
  }

  res.json({
    userId: req.session.userId,
    email: req.session.email
  });
});

// ログアウト
app.post('/logout', (req, res) => {
  req.session.destroy((err) => {
    if (err) return res.status(500).send('Error');
    res.clearCookie('connect.sid');
    res.send('Logged out');
  });
});
```

---

### 3. JWT (JSON Web Token)

#### JWT とは
**読み**: ジェイダブリューティー、ジョット
**意味**: JSON形式の情報を安全に送信するためのトークン規格。サーバーレス認証に適している

**構造**: `ヘッダー.ペイロード.署名`

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOjEyMywiaWF0IjoxNjcwMDAwMDAwfQ.abc123...
```

```json
// デコードすると...
// ヘッダー
{
  "alg": "HS256",
  "typ": "JWT"
}

// ペイロード
{
  "userId": 123,
  "email": "user@example.com",
  "iat": 1670000000,  // 発行時刻
  "exp": 1670086400   // 有効期限
}

// 署名: サーバーの秘密鍵で署名されている
```

#### JWT の実装

```javascript
const jwt = require('jsonwebtoken');

const SECRET_KEY = process.env.JWT_SECRET;  // 必ず環境変数から

// JWTを生成（ログイン時）
app.post('/login', async (req, res) => {
  const { email, password } = req.body;
  const user = await loginUser(email, password);

  if (user) {
    // JWTを生成
    const token = jwt.sign(
      {
        userId: user.id,
        email: user.email
      },
      SECRET_KEY,
      {
        expiresIn: '24h'  // 24時間有効
      }
    );

    res.json({ token });
  } else {
    res.status(401).send('Invalid credentials');
  }
});

// JWTを検証するミドルウェア
function authenticateToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];  // "Bearer TOKEN"

  if (!token) {
    return res.status(401).send('Token required');
  }

  jwt.verify(token, SECRET_KEY, (err, user) => {
    if (err) {
      return res.status(403).send('Invalid token');
    }

    req.user = user;
    next();
  });
}

// 保護されたエンドポイント
app.get('/profile', authenticateToken, (req, res) => {
  res.json({
    userId: req.user.userId,
    email: req.user.email
  });
});
```

**クライアント側**:

```javascript
// ログイン
const response = await fetch('/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ email, password })
});

const { token } = await response.json();

// ローカルストレージに保存
localStorage.setItem('token', token);

// 認証が必要なリクエスト
const profileResponse = await fetch('/profile', {
  headers: {
    'Authorization': `Bearer ${localStorage.getItem('token')}`
  }
});
```

---

### セッション vs JWT

| 特徴 | セッション | JWT |
|-----|----------|-----|
| **保存場所** | サーバー側 | クライアント側 |
| **ステートレス** | ❌ ステートフル | ✅ ステートレス |
| **スケーラビリティ** | 低（セッションストアが必要） | 高（サーバーに状態を持たない） |
| **無効化** | 簡単（サーバーで削除） | 難しい（有効期限まで有効） |
| **サイズ** | 小（セッションID） | 大（ユーザー情報を含む） |
| **使いどころ** | 従来のWebアプリ | SPA、モバイルアプリ、マイクロサービス |

---

### 4. OAuth 2.0

#### OAuth とは
**読み**: オーオース
**意味**: 第三者アプリケーションに対して、ユーザーの代わりにリソースへの限定的なアクセスを許可するための認可フレームワーク

**使用例**: 「Googleでログイン」「GitHubでログイン」

```javascript
// Passport.js を使ったGoogle OAuth
const passport = require('passport');
const GoogleStrategy = require('passport-google-oauth20').Strategy;

passport.use(new GoogleStrategy({
    clientID: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    callbackURL: "http://localhost:3000/auth/google/callback"
  },
  function(accessToken, refreshToken, profile, cb) {
    // ユーザー情報を取得
    // データベースに保存または取得
    return cb(null, profile);
  }
));

app.get('/auth/google',
  passport.authenticate('google', { scope: ['profile', 'email'] }));

app.get('/auth/google/callback',
  passport.authenticate('google', { failureRedirect: '/login' }),
  function(req, res) {
    // 成功時
    res.redirect('/');
  });
```

---

## 🛡️ セキュリティヘッダー

### HTTPSを強制

```javascript
// HSTSヘッダー（HTTP Strict Transport Security）
app.use((req, res, next) => {
  res.setHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  next();
});
```

### helmetを使う

```javascript
const helmet = require('helmet');

app.use(helmet());  // 複数のセキュリティヘッダーを一括設定

// 手動で設定する場合
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'unsafe-inline'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https:"],
    },
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
}));
```

---

### CORS (Cross-Origin Resource Sharing)
**読み**: コース
**意味**: 異なるオリジンからのリソースアクセスを制御する仕組み

```javascript
const cors = require('cors');

// すべてのオリジンを許可（開発時のみ）
app.use(cors());

// 特定のオリジンのみ許可（本番環境）
app.use(cors({
  origin: 'https://example.com',
  credentials: true,  // Cookieを含める
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

---

### CSP (Content Security Policy)
**読み**: シーエスピー
**意味**: XSS攻撃を防ぐためのセキュリティポリシー。リソースの読み込み元を制限

```javascript
app.use((req, res, next) => {
  res.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; " +
    "script-src 'self' 'unsafe-inline' https://cdn.example.com; " +
    "style-src 'self' 'unsafe-inline'; " +
    "img-src 'self' data: https:; " +
    "font-src 'self' data:; " +
    "connect-src 'self' https://api.example.com;"
  );
  next();
});
```

---

## 🔐 多要素認証 (MFA / 2FA)

### 二段階認証 (2FA)
**読み**: にだんかいにんしょう、ツーエフエー
**意味**: パスワード + もう1つの認証要素（SMS、アプリ、ハードウェアキー）

```javascript
const speakeasy = require('speakeasy');
const QRCode = require('qrcode');

// 秘密鍵を生成
app.post('/setup-2fa', (req, res) => {
  const secret = speakeasy.generateSecret({
    name: 'MyApp (user@example.com)'
  });

  // QRコードを生成
  QRCode.toDataURL(secret.otpauth_url, (err, dataUrl) => {
    // secretをユーザーのDBに保存
    res.json({
      secret: secret.base32,
      qrCode: dataUrl
    });
  });
});

// ワンタイムパスワードを検証
app.post('/verify-2fa', (req, res) => {
  const { token, secret } = req.body;

  const verified = speakeasy.totp.verify({
    secret: secret,
    encoding: 'base32',
    token: token,
    window: 2  // 前後2つまで許容
  });

  if (verified) {
    res.json({ success: true });
  } else {
    res.status(401).json({ success: false });
  }
});
```

---

## 💡 ベストプラクティス

### 1. パスワードポリシー
- 最低12文字以上
- 大文字・小文字・数字・記号を含む
- よくあるパスワードを禁止（"password123"など）

```javascript
const passwordValidator = require('password-validator');

const schema = new passwordValidator();
schema
  .is().min(12)
  .is().max(128)
  .has().uppercase()
  .has().lowercase()
  .has().digits()
  .has().symbols()
  .has().not().spaces()
  .is().not().oneOf(['Password123', 'Passw0rd!']);

const isValid = schema.validate('MyP@ssw0rd123');
```

---

### 2. レート制限
ブルートフォース攻撃を防ぐ

```javascript
const rateLimit = require('express-rate-limit');

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15分
  max: 5,  // 5回まで
  message: 'Too many login attempts, please try again later.'
});

app.post('/login', loginLimiter, async (req, res) => {
  // ログイン処理
});
```

---

### 3. アカウントロックアウト
連続失敗でアカウントをロック

```javascript
async function loginUser(email, password) {
  const user = await db.query('SELECT * FROM users WHERE email = ?', [email]);

  if (!user) {
    return null;
  }

  // ロック確認
  if (user.locked_until && new Date() < user.locked_until) {
    throw new Error('Account is locked. Try again later.');
  }

  const isValid = await bcrypt.compare(password, user.password_hash);

  if (isValid) {
    // ログイン成功 - 失敗カウントをリセット
    await db.query('UPDATE users SET failed_attempts = 0 WHERE id = ?', [user.id]);
    return user;
  } else {
    // ログイン失敗 - 失敗カウントを増やす
    const failedAttempts = user.failed_attempts + 1;

    if (failedAttempts >= 5) {
      // 5回失敗でアカウントをロック（30分間）
      const lockedUntil = new Date(Date.now() + 30 * 60 * 1000);
      await db.query(
        'UPDATE users SET failed_attempts = ?, locked_until = ? WHERE id = ?',
        [failedAttempts, lockedUntil, user.id]
      );
    } else {
      await db.query(
        'UPDATE users SET failed_attempts = ? WHERE id = ?',
        [failedAttempts, user.id]
      );
    }

    return null;
  }
}
```

---

### 4. セキュアなCookie設定

```javascript
app.use(session({
  secret: process.env.SESSION_SECRET,
  cookie: {
    secure: true,       // HTTPSのみ（本番環境では必須）
    httpOnly: true,     // JavaScriptからアクセス不可（XSS対策）
    sameSite: 'strict', // CSRF対策
    maxAge: 24 * 60 * 60 * 1000  // 有効期限
  }
}));
```

---

## 🔗 関連用語

- [脆弱性](./vulnerabilities.md) - CSRF、XSS などの攻撃手法
- [HTTPS](../web/http.md) - 安全な通信
- [CI/CD](../infrastructure/cicd.md) - シークレット管理

---

## 📚 参考リソース

- JWT.io: https://jwt.io/
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OAuth 2.0: https://oauth.net/2/

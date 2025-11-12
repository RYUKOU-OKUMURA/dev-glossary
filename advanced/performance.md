# パフォーマンス最適化

アプリケーションの速度と効率を向上させるための技術とベストプラクティスを学びます。
フロントエンド、バックエンド、ネットワーク、それぞれの観点から最適化を行います。

## 📦 基本概念

### パフォーマンスとは
**意味**: アプリケーションの応答速度、処理速度、リソース効率の良さ

**重要な指標**:
- **読み込み時間**: ページが表示されるまで
- **応答時間**: ユーザー操作への反応速度
- **スループット**: 単位時間あたりの処理量
- **リソース使用量**: CPU、メモリ、ネットワーク帯域

---

## 🎨 フロントエンドのパフォーマンス最適化

### Core Web Vitals

**説明**: Googleが定義した重要なパフォーマンス指標

#### LCP (Largest Contentful Paint)
**意味**: 最大コンテンツの描画時間。ページの主要コンテンツが表示されるまでの時間

**目標**: 2.5秒以内

**改善方法**:
- 画像の最適化
- サーバーレスポンス時間の短縮
- 重要なリソースの優先読み込み

---

#### FID (First Input Delay)
**意味**: 初回入力遅延。ユーザーが最初に操作してから反応するまでの時間

**目標**: 100ms以内

**改善方法**:
- JavaScriptの実行時間を短縮
- コード分割
- 長いタスクを分割

---

#### CLS (Cumulative Layout Shift)
**意味**: 累積レイアウトシフト。ページの視覚的な安定性

**目標**: 0.1以下

**改善方法**:
- 画像・動画にサイズを指定
- フォントの読み込み最適化
- 動的コンテンツの挿入位置に注意

---

### レンダリング最適化（React）

#### 1. React.memo
**説明**: コンポーネントのメモ化。propsが変わらなければ再レンダリングをスキップ

```jsx
// ❌ 親が再レンダリングされるたびに子も再レンダリング
function Child({ name }) {
  console.log('Child rendered');
  return <div>{name}</div>;
}

// ✅ propsが変わらなければ再レンダリングしない
const Child = React.memo(function Child({ name }) {
  console.log('Child rendered');
  return <div>{name}</div>;
});

// カスタム比較関数
const Child = React.memo(function Child({ user }) {
  return <div>{user.name}</div>;
}, (prevProps, nextProps) => {
  // trueを返すと再レンダリングしない
  return prevProps.user.id === nextProps.user.id;
});
```

---

#### 2. useMemo
**説明**: 値のメモ化。計算コストの高い処理結果をキャッシュ

```jsx
function ExpensiveComponent({ items, filter }) {
  // ❌ 毎回フィルタリングが実行される
  const filteredItems = items.filter(item => item.type === filter);

  // ✅ itemsかfilterが変わったときだけ再計算
  const filteredItems = React.useMemo(() => {
    console.log('Filtering items...');
    return items.filter(item => item.type === filter);
  }, [items, filter]);

  return (
    <ul>
      {filteredItems.map(item => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

---

#### 3. useCallback
**説明**: 関数のメモ化。関数の再生成を防ぐ

```jsx
function Parent() {
  const [count, setCount] = React.useState(0);

  // ❌ 毎回新しい関数が生成される
  const handleClick = () => {
    console.log('Clicked');
  };

  // ✅ 関数をメモ化
  const handleClick = React.useCallback(() => {
    console.log('Clicked');
  }, []);  // 依存配列が空なので、関数は一度だけ生成

  // 依存配列がある場合
  const handleIncrement = React.useCallback(() => {
    setCount(count + 1);
  }, [count]);  // countが変わったときだけ関数を再生成

  return <Child onClick={handleClick} />;
}

const Child = React.memo(function Child({ onClick }) {
  console.log('Child rendered');
  return <button onClick={onClick}>Click</button>;
});
```

---

#### 4. 仮想化（Virtualization）
**説明**: 表示されている部分だけレンダリングして、大量のリストを高速化

```jsx
import { FixedSizeList } from 'react-window';

function VirtualizedList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );

  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}

// 10,000件のリストでもスムーズに動作
```

---

### 遅延読み込み（Lazy Loading）

#### 1. コード分割
```jsx
// ❌ すべてのコンポーネントを最初に読み込む
import Dashboard from './Dashboard';
import Settings from './Settings';

// ✅ 必要になったときに読み込む
const Dashboard = React.lazy(() => import('./Dashboard'));
const Settings = React.lazy(() => import('./Settings'));

function App() {
  return (
    <React.Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </React.Suspense>
  );
}
```

---

#### 2. 画像の遅延読み込み
```jsx
// ブラウザネイティブのloading属性
<img
  src="large-image.jpg"
  loading="lazy"
  alt="Description"
/>

// Intersection Observerを使ったカスタム実装
function LazyImage({ src, alt }) {
  const [imageSrc, setImageSrc] = React.useState('placeholder.jpg');
  const imgRef = React.useRef();

  React.useEffect(() => {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          setImageSrc(src);
          observer.unobserve(entry.target);
        }
      });
    });

    if (imgRef.current) {
      observer.observe(imgRef.current);
    }

    return () => observer.disconnect();
  }, [src]);

  return <img ref={imgRef} src={imageSrc} alt={alt} />;
}
```

---

### 画像最適化

```html
<!-- レスポンシブ画像 -->
<img
  src="image-800.jpg"
  srcset="
    image-400.jpg 400w,
    image-800.jpg 800w,
    image-1200.jpg 1200w
  "
  sizes="(max-width: 600px) 400px, (max-width: 900px) 800px, 1200px"
  alt="Responsive image"
/>

<!-- 次世代フォーマット -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Image">
</picture>
```

**画像最適化のポイント**:
- 適切なサイズにリサイズ
- WebP/AVIFなどの次世代フォーマットを使用
- 圧縮ツールで最適化（ImageOptim、TinyPNGなど）
- SVGをインライン化（小さいアイコンの場合）

---

## ⚙️ バックエンドのパフォーマンス最適化

### データベースクエリ最適化

#### 1. N+1問題
**説明**: ループ内でクエリを実行し、大量のクエリが発行される問題

```javascript
// ❌ N+1問題: ユーザーごとにクエリを実行
async function getUsers() {
  const users = await db.query('SELECT * FROM users');

  for (const user of users) {
    // 各ユーザーの投稿を取得（N回のクエリ）
    user.posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [user.id]);
  }

  return users;
}

// ✅ JOINで一度に取得
async function getUsers() {
  const result = await db.query(`
    SELECT
      users.*,
      posts.id as post_id,
      posts.title as post_title
    FROM users
    LEFT JOIN posts ON users.id = posts.user_id
  `);

  // 結果を整形
  const usersMap = new Map();
  for (const row of result) {
    if (!usersMap.has(row.id)) {
      usersMap.set(row.id, {
        id: row.id,
        name: row.name,
        posts: []
      });
    }
    if (row.post_id) {
      usersMap.get(row.id).posts.push({
        id: row.post_id,
        title: row.post_title
      });
    }
  }

  return Array.from(usersMap.values());
}

// ✅ ORMの場合（Prisma）
const users = await prisma.user.findMany({
  include: {
    posts: true
  }
});
```

---

#### 2. インデックスの活用
```sql
-- インデックスがない場合、全件スキャン
SELECT * FROM users WHERE email = 'user@example.com';

-- インデックスを追加
CREATE INDEX idx_users_email ON users(email);

-- 複合インデックス
CREATE INDEX idx_posts_user_created ON posts(user_id, created_at);
```

---

#### 3. ページネーション
```javascript
// ❌ すべてのデータを取得
async function getPosts() {
  return await db.query('SELECT * FROM posts');  // 10万件
}

// ✅ ページネーション
async function getPosts(page = 1, limit = 20) {
  const offset = (page - 1) * limit;

  const posts = await db.query(
    'SELECT * FROM posts ORDER BY created_at DESC LIMIT ? OFFSET ?',
    [limit, offset]
  );

  const total = await db.query('SELECT COUNT(*) as count FROM posts');

  return {
    data: posts,
    pagination: {
      page,
      limit,
      total: total[0].count,
      totalPages: Math.ceil(total[0].count / limit)
    }
  };
}
```

---

### キャッシング

#### 1. メモリキャッシュ（Redis）
```javascript
const redis = require('redis');
const client = redis.createClient();

async function getUser(id) {
  // キャッシュをチェック
  const cached = await client.get(`user:${id}`);
  if (cached) {
    console.log('Cache hit');
    return JSON.parse(cached);
  }

  // キャッシュにない場合、DBから取得
  console.log('Cache miss');
  const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);

  // キャッシュに保存（1時間）
  await client.setEx(`user:${id}`, 3600, JSON.stringify(user));

  return user;
}

// キャッシュの無効化
async function updateUser(id, data) {
  await db.query('UPDATE users SET ? WHERE id = ?', [data, id]);

  // キャッシュを削除
  await client.del(`user:${id}`);
}
```

---

#### 2. HTTPキャッシュ
```javascript
// Cache-Controlヘッダー
app.get('/api/static-data', (req, res) => {
  res.set('Cache-Control', 'public, max-age=3600');  // 1時間キャッシュ
  res.json(data);
});

// ETagを使ったキャッシュ
const crypto = require('crypto');

app.get('/api/users', async (req, res) => {
  const users = await getUsers();
  const etag = crypto.createHash('md5').update(JSON.stringify(users)).digest('hex');

  if (req.headers['if-none-match'] === etag) {
    // クライアントのキャッシュが最新
    return res.status(304).send();
  }

  res.set('ETag', etag);
  res.json(users);
});
```

---

### 非同期処理とキュー

```javascript
const Queue = require('bull');
const emailQueue = new Queue('email');

// ❌ 同期的に処理（遅い）
app.post('/api/register', async (req, res) => {
  const user = await createUser(req.body);

  // メール送信に5秒かかる
  await sendWelcomeEmail(user.email);

  res.json({ message: 'User created' });  // 5秒後にレスポンス
});

// ✅ バックグラウンドで処理（速い）
app.post('/api/register', async (req, res) => {
  const user = await createUser(req.body);

  // キューに追加（即座に完了）
  await emailQueue.add({ email: user.email });

  res.json({ message: 'User created' });  // すぐにレスポンス
});

// ワーカーがバックグラウンドで処理
emailQueue.process(async (job) => {
  await sendWelcomeEmail(job.data.email);
});
```

---

## 🌐 ネットワークの最適化

### CDN (Content Delivery Network)
**説明**: 世界中のサーバーにコンテンツをキャッシュし、ユーザーに近いサーバーから配信

```html
<!-- CDNから静的ファイルを配信 -->
<script src="https://cdn.example.com/app.js"></script>
<link rel="stylesheet" href="https://cdn.example.com/styles.css">
```

**メリット**:
- 読み込み速度の向上
- サーバー負荷の軽減
- グローバルなアクセス最適化

---

### HTTP/2
**説明**: HTTP/1.1の改良版。複数のリクエストを並列処理

**メリット**:
- 多重化（Multiplexing）
- サーバープッシュ
- ヘッダー圧縮

---

### 圧縮
```javascript
const compression = require('compression');
const app = express();

// Gzip圧縮を有効化
app.use(compression());

// レスポンスが自動的に圧縮される
app.get('/api/large-data', (req, res) => {
  res.json(largeObject);  // 圧縮されて送信
});
```

---

### リソースヒント
```html
<!-- DNS Prefetch: DNSを事前に解決 -->
<link rel="dns-prefetch" href="https://api.example.com">

<!-- Preconnect: 接続を事前に確立 -->
<link rel="preconnect" href="https://fonts.googleapis.com">

<!-- Prefetch: 将来使うリソースを事前に取得 -->
<link rel="prefetch" href="/next-page.js">

<!-- Preload: 優先度の高いリソースを事前に取得 -->
<link rel="preload" href="critical.css" as="style">
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
```

---

## 📊 パフォーマンス測定

### ブラウザツール

```javascript
// Performance API
const start = performance.now();
// 処理
const end = performance.now();
console.log(`処理時間: ${end - start}ms`);

// Performance Observer
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});

observer.observe({ entryTypes: ['measure', 'navigation'] });

// カスタム測定
performance.mark('task-start');
// 処理
performance.mark('task-end');
performance.measure('task-duration', 'task-start', 'task-end');
```

---

### ツール

- **Lighthouse**: Chromeの監査ツール
- **WebPageTest**: 詳細なパフォーマンステスト
- **Chrome DevTools**: Network、Performance パネル
- **React DevTools Profiler**: Reactの再レンダリングを分析

---

## 💡 ベストプラクティス

### 1. Critical Rendering Path の最適化
```html
<!-- CSSは<head>内で読み込む -->
<link rel="stylesheet" href="critical.css">

<!-- JavaScriptはdeferまたはasyncで読み込む -->
<script src="app.js" defer></script>
<script src="analytics.js" async></script>
```

### 2. バンドルサイズの削減
```bash
# Tree Shakingを有効化（未使用コードを削除）
# Webpack/Viteは自動で対応

# 依存関係のサイズを確認
npx webpack-bundle-analyzer

# 小さな代替ライブラリを使う
# moment.js → day.js
# lodash → lodash-es（必要な関数のみimport）
```

### 3. デバウンスとスロットル
```javascript
// デバウンス: 入力が終わってから実行
const debouncedSearch = debounce((query) => {
  fetch(`/api/search?q=${query}`);
}, 300);

input.addEventListener('input', (e) => {
  debouncedSearch(e.target.value);
});

// スロットル: 一定間隔で実行
const throttledScroll = throttle(() => {
  updateScrollPosition();
}, 100);

window.addEventListener('scroll', throttledScroll);
```

---

## 🔗 関連用語

- [非同期処理](./async.md) - 非同期処理の最適化
- [フロントエンド](../web/frontend.md) - フロントエンドの最適化
- [バックエンド](../web/backend.md) - バックエンドの最適化

---

## 📚 参考リソース

- Web.dev - Performance: https://web.dev/learn-web-vitals/
- MDN - Performance: https://developer.mozilla.org/en-US/docs/Web/Performance
- React - Optimizing Performance: https://react.dev/learn/render-and-commit

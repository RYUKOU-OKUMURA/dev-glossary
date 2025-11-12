# フロントエンド (Frontend)

ユーザーが直接見て操作する部分の開発について学びます。

## フロントエンドとは

**説明**: Webアプリケーションのユーザーインターフェース部分。ブラウザで動作します。

**英語**: Frontend / Client-side

---

## HTML

**説明**: Webページの構造を定義するマークアップ言語。

**英語**: HTML (HyperText Markup Language)

**例**:
```html
<!DOCTYPE html>
<html>
<head>
  <title>ページタイトル</title>
</head>
<body>
  <h1>見出し</h1>
  <p>段落のテキスト</p>
  <a href="https://example.com">リンク</a>
  <img src="image.jpg" alt="画像の説明">
</body>
</html>
```

**主要なタグ**:
- `<div>`: 汎用的なコンテナ
- `<span>`: インライン要素
- `<ul>`, `<ol>`, `<li>`: リスト
- `<form>`, `<input>`, `<button>`: フォーム
- `<header>`, `<nav>`, `<main>`, `<footer>`: セマンティックHTML

---

## CSS

**説明**: HTMLで作った構造に見た目（色、レイアウトなど）を設定する言語。

**英語**: CSS (Cascading Style Sheets)

**例**:
```css
/* 要素を選択してスタイルを適用 */
h1 {
  color: blue;
  font-size: 24px;
}

.button {
  background-color: #007bff;
  padding: 10px 20px;
  border-radius: 5px;
}

#header {
  width: 100%;
  height: 60px;
}
```

**主要な概念**:
- **セレクタ**: どの要素にスタイルを適用するか
- **プロパティ**: 何を変更するか（color, font-size, etc.）
- **値**: どう変更するか

**レイアウト手法**:
```css
/* Flexbox */
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}

/* Grid */
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 20px;
}
```

---

## JavaScript (ブラウザ)

**説明**: Webページに動的な動作を追加するプログラミング言語。

**英語**: JavaScript

**例**:
```javascript
// ボタンクリックで動作
document.getElementById('myButton').addEventListener('click', function() {
  alert('クリックされました！');
});

// 要素の内容を変更
document.querySelector('.message').textContent = '新しいメッセージ';

// 要素のスタイルを変更
document.getElementById('box').style.backgroundColor = 'red';
```

---

## DOM

**説明**: HTMLドキュメントをJavaScriptで操作できるようにしたもの。

**英語**: DOM (Document Object Model)

**例**:
```javascript
// 要素の取得
let element = document.getElementById('myId');        // IDで取得
let elements = document.getElementsByClassName('className');  // クラスで取得
let element = document.querySelector('.my-class');    // CSSセレクタで取得
let elements = document.querySelectorAll('p');        // 全て取得

// 要素の作成と追加
let newDiv = document.createElement('div');
newDiv.textContent = 'Hello';
document.body.appendChild(newDiv);

// 要素の削除
element.remove();

// 属性の操作
element.getAttribute('src');
element.setAttribute('data-id', '123');
element.classList.add('active');
element.classList.remove('inactive');
element.classList.toggle('visible');
```

---

## イベント (Event)

**説明**: ユーザーの操作やブラウザの動作に反応して処理を実行する仕組み。

**英語**: Event

**例**:
```javascript
// クリックイベント
button.addEventListener('click', function(event) {
  console.log('ボタンがクリックされました');
});

// 入力イベント
input.addEventListener('input', function(event) {
  console.log('入力値: ' + event.target.value);
});

// フォーム送信
form.addEventListener('submit', function(event) {
  event.preventDefault();  // デフォルトの送信を防ぐ
  // カスタム処理
});

// キーボードイベント
document.addEventListener('keydown', function(event) {
  if (event.key === 'Enter') {
    console.log('Enterキーが押されました');
  }
});
```

**主要なイベント**:
- `click`: クリック
- `input`: 入力
- `change`: 値の変更
- `submit`: フォーム送信
- `keydown/keyup`: キーボード
- `mouseover/mouseout`: マウス移動
- `load`: ページ読み込み完了

---

## SPA

**説明**: ページ全体を再読み込みせず、必要な部分だけを更新するWebアプリケーション。

**英語**: SPA (Single Page Application)

**特徴**:
- 高速で滑らかなユーザー体験
- ページ遷移がない
- JavaScriptでルーティングを管理

**例**:
```javascript
// URLが変わってもページは再読み込みされない
// 必要なデータだけをAPIから取得して画面を更新
fetch('/api/users')
  .then(response => response.json())
  .then(data => {
    updateView(data);  // 画面の一部だけ更新
  });
```

---

## React

**説明**: UIを構築するためのJavaScriptライブラリ。コンポーネント指向。

**英語**: React

**例**:
```jsx
// コンポーネントの定義
function Greeting({ name }) {
  return <h1>こんにちは、{name}さん！</h1>;
}

// 状態管理
function Counter() {
  const [count, setCount] = React.useState(0);

  return (
    <div>
      <p>カウント: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        増やす
      </button>
    </div>
  );
}
```

**特徴**:
- コンポーネント単位で開発
- 仮想DOMで高速な更新
- 宣言的なUI記述

---

## Vue.js

**説明**: プログレッシブなJavaScriptフレームワーク。学習しやすい。

**英語**: Vue.js

**例**:
```vue
<template>
  <div>
    <p>カウント: {{ count }}</p>
    <button @click="increment">増やす</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++;
    }
  }
}
</script>
```

---

## コンポーネント (Component)

**説明**: UIの部品。再利用可能な独立したパーツ。

**英語**: Component

**例**:
```jsx
// Buttonコンポーネント
function Button({ text, onClick }) {
  return (
    <button className="btn" onClick={onClick}>
      {text}
    </button>
  );
}

// 使用
<Button text="送信" onClick={handleSubmit} />
<Button text="キャンセル" onClick={handleCancel} />
```

**メリット**:
- コードの再利用
- メンテナンスしやすい
- テストしやすい

---

## レスポンシブデザイン

**説明**: 画面サイズに応じてレイアウトが変わるデザイン。

**英語**: Responsive Design

**例**:
```css
/* モバイルファースト */
.container {
  width: 100%;
  padding: 10px;
}

/* タブレット以上 */
@media (min-width: 768px) {
  .container {
    width: 750px;
    margin: 0 auto;
  }
}

/* デスクトップ */
@media (min-width: 1024px) {
  .container {
    width: 960px;
  }
}
```

**ブレークポイント**:
- モバイル: 〜767px
- タブレット: 768px〜1023px
- デスクトップ: 1024px〜

---

## CSS Flexbox

**説明**: 柔軟なレイアウトを作るCSS機能。

**英語**: Flexbox

**例**:
```css
.container {
  display: flex;
  justify-content: space-between;  /* 横方向の配置 */
  align-items: center;             /* 縦方向の配置 */
  gap: 10px;                       /* 要素間の間隔 */
}

.item {
  flex: 1;  /* 均等に配置 */
}
```

---

## CSS Grid

**説明**: 2次元のグリッドレイアウトを作るCSS機能。

**英語**: CSS Grid

**例**:
```css
.grid {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;  /* 3列 */
  grid-template-rows: auto;
  gap: 20px;
}

.item {
  grid-column: span 2;  /* 2列分の幅 */
}
```

---

## ビルドツール

**説明**: ソースコードを本番環境用に変換・最適化するツール。

**英語**: Build Tool

**例**:
- **Webpack**: モジュールバンドラー
- **Vite**: 高速な開発サーバーとビルドツール
- **Rollup**: ライブラリ向けバンドラー

**役割**:
- JavaScriptのバンドル
- CSSの最小化
- 画像の最適化
- トランスパイル（新しい構文を古いブラウザでも動くように変換）

---

## npm / yarn

**説明**: JavaScriptのパッケージマネージャー。ライブラリの管理ツール。

**英語**: npm (Node Package Manager), yarn

**例**:
```bash
# パッケージのインストール
npm install react
yarn add react

# 開発用パッケージ
npm install --save-dev webpack
yarn add -D webpack

# すべての依存関係をインストール
npm install
yarn install

# スクリプトの実行
npm run build
yarn build
```

**package.json**:
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "dependencies": {
    "react": "^18.0.0"
  },
  "devDependencies": {
    "webpack": "^5.0.0"
  },
  "scripts": {
    "start": "webpack serve",
    "build": "webpack --mode production"
  }
}
```

---

## Fetch API / Ajax

**説明**: JavaScriptでサーバーと非同期通信する仕組み。

**英語**: Fetch API, Ajax (Asynchronous JavaScript and XML)

**例**:
```javascript
// Fetch API
fetch('https://api.example.com/users')
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error('エラー:', error);
  });

// async/await
async function getUsers() {
  try {
    const response = await fetch('https://api.example.com/users');
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('エラー:', error);
  }
}

// POSTリクエスト
fetch('https://api.example.com/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    name: '太郎',
    email: 'taro@example.com'
  })
});
```

---

## ローカルストレージ

**説明**: ブラウザにデータを保存する仕組み。

**英語**: Local Storage

**例**:
```javascript
// データの保存
localStorage.setItem('username', '太郎');

// データの取得
let username = localStorage.getItem('username');  // '太郎'

// データの削除
localStorage.removeItem('username');

// すべて削除
localStorage.clear();

// オブジェクトを保存（JSON化が必要）
let user = { name: '太郎', age: 25 };
localStorage.setItem('user', JSON.stringify(user));

// 取得
let savedUser = JSON.parse(localStorage.getItem('user'));
```

**種類**:
- **localStorage**: 永続的に保存
- **sessionStorage**: タブを閉じたら消える
- **Cookie**: サーバーにも送信される

---

## デベロッパーツール

**説明**: ブラウザに内蔵された開発者向けツール。

**英語**: Developer Tools / DevTools

**主要機能**:
- **Elements**: HTML/CSSの確認・編集
- **Console**: JavaScriptの実行・ログ確認
- **Network**: 通信の監視
- **Sources**: JavaScriptのデバッグ
- **Application**: ストレージの確認

**使い方**:
```javascript
// コンソールでデバッグ
console.log('値:', value);
console.error('エラー:', error);
console.table(data);  // テーブル表示

// ブレークポイント
debugger;  // ここで一時停止
```

**開き方**: `F12` or `Ctrl+Shift+I` (Mac: `Cmd+Option+I`)

---

## TypeScript

**説明**: JavaScriptに型システムを追加した言語。型安全性と開発者体験を向上。

**英語**: TypeScript

**なぜTypeScript？**
- コンパイル時にエラーを検出
- IDEの補完が強力
- リファクタリングが安全
- ドキュメントとしても機能

**例**:
```typescript
// 型の定義
interface User {
  id: number;
  name: string;
  email: string;
  age?: number;  // オプショナル
}

// 関数の型定義
function getUser(id: number): Promise<User> {
  return fetch(`/api/users/${id}`)
    .then(res => res.json());
}

// 型推論
const user = { id: 1, name: 'John' };  // User型と推論される

// ジェネリクス
function identity<T>(value: T): T {
  return value;
}

const num = identity<number>(42);
const str = identity<string>("hello");

// ユニオン型
type Status = 'pending' | 'success' | 'error';

function handleStatus(status: Status) {
  switch (status) {
    case 'pending':
      return 'Loading...';
    case 'success':
      return 'Done!';
    case 'error':
      return 'Error occurred';
  }
}

// 型ガード
function isUser(obj: any): obj is User {
  return obj && typeof obj.id === 'number' && typeof obj.name === 'string';
}

// インターセクション型
type Admin = User & {
  permissions: string[];
};

// Utility Types
type PartialUser = Partial<User>;       // すべてのプロパティがオプショナル
type ReadonlyUser = Readonly<User>;     // すべてのプロパティが読み取り専用
type UserName = Pick<User, 'name'>;     // 特定のプロパティのみ
type UserWithoutId = Omit<User, 'id'>;  // 特定のプロパティを除外
```

**tsconfig.json**:
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020", "DOM"],
    "jsx": "react-jsx",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true
  },
  "include": ["src"],
  "exclude": ["node_modules"]
}
```

**Reactとの組み合わせ**:
```typescript
// Propsの型定義
interface ButtonProps {
  text: string;
  onClick: () => void;
  disabled?: boolean;
  variant?: 'primary' | 'secondary';
}

function Button({ text, onClick, disabled = false, variant = 'primary' }: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant}`}
      onClick={onClick}
      disabled={disabled}
    >
      {text}
    </button>
  );
}

// Stateの型定義
function UserList() {
  const [users, setUsers] = React.useState<User[]>([]);
  const [loading, setLoading] = React.useState<boolean>(false);
  const [error, setError] = React.useState<Error | null>(null);

  // ...
}

// イベントハンドラの型
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  console.log(e.target.value);
};

const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
  e.preventDefault();
  // ...
};
```

---

## 状態管理 (State Management)

**説明**: アプリケーション全体で使うデータ（状態）を管理する仕組み。

**英語**: State Management

### ローカル状態 vs グローバル状態

```typescript
// ローカル状態: コンポーネント内のみで使う
function Counter() {
  const [count, setCount] = React.useState(0);
  return <div>{count}</div>;
}

// グローバル状態: アプリ全体で共有
// - ユーザー情報
// - 認証状態
// - テーマ設定（ダークモード等）
// - ショッピングカート
```

---

### Context API

**説明**: Reactの組み込み機能。コンポーネントツリー全体でデータを共有

**例**:
```typescript
import React, { createContext, useContext, useState } from 'react';

// Contextの作成
interface ThemeContextType {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

// Providerコンポーネント
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  const toggleTheme = () => {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// カスタムフック
export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}

// 使用例
function App() {
  return (
    <ThemeProvider>
      <Header />
      <Content />
    </ThemeProvider>
  );
}

function Header() {
  const { theme, toggleTheme } = useTheme();

  return (
    <header className={theme}>
      <button onClick={toggleTheme}>
        Switch to {theme === 'light' ? 'dark' : 'light'} mode
      </button>
    </header>
  );
}
```

---

### Redux

**説明**: 最も人気のある状態管理ライブラリ。予測可能な状態管理を提供

**英語**: Redux

**主な概念**:
- **Store**: アプリ全体の状態を保存
- **Action**: 状態を変更するイベント
- **Reducer**: Actionを受けて新しい状態を返す純粋関数
- **Dispatch**: Actionを発行する

**例**:
```typescript
// Redux Toolkit を使った例
import { createSlice, configureStore, PayloadAction } from '@reduxjs/toolkit';

// スライスの定義
interface User {
  id: number;
  name: string;
}

interface UserState {
  users: User[];
  loading: boolean;
}

const initialState: UserState = {
  users: [],
  loading: false
};

const userSlice = createSlice({
  name: 'users',
  initialState,
  reducers: {
    setUsers(state, action: PayloadAction<User[]>) {
      state.users = action.payload;
    },
    addUser(state, action: PayloadAction<User>) {
      state.users.push(action.payload);
    },
    removeUser(state, action: PayloadAction<number>) {
      state.users = state.users.filter(user => user.id !== action.payload);
    },
    setLoading(state, action: PayloadAction<boolean>) {
      state.loading = action.payload;
    }
  }
});

export const { setUsers, addUser, removeUser, setLoading } = userSlice.actions;

// ストアの作成
const store = configureStore({
  reducer: {
    users: userSlice.reducer
  }
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

// カスタムフック
import { useDispatch, useSelector, TypedUseSelectorHook } from 'react-redux';

export const useAppDispatch = () => useDispatch<AppDispatch>();
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;

// コンポーネントで使用
function UserList() {
  const dispatch = useAppDispatch();
  const users = useAppSelector(state => state.users.users);
  const loading = useAppSelector(state => state.users.loading);

  React.useEffect(() => {
    dispatch(setLoading(true));
    fetch('/api/users')
      .then(res => res.json())
      .then(data => {
        dispatch(setUsers(data));
        dispatch(setLoading(false));
      });
  }, [dispatch]);

  if (loading) return <div>Loading...</div>;

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name}
          <button onClick={() => dispatch(removeUser(user.id))}>
            削除
          </button>
        </li>
      ))}
    </ul>
  );
}
```

---

### Zustand

**説明**: 軽量でシンプルな状態管理ライブラリ。Reduxより簡単

**英語**: Zustand

**例**:
```typescript
import create from 'zustand';

interface BearStore {
  bears: number;
  increase: () => void;
  decrease: () => void;
  reset: () => void;
}

const useBearStore = create<BearStore>((set) => ({
  bears: 0,
  increase: () => set((state) => ({ bears: state.bears + 1 })),
  decrease: () => set((state) => ({ bears: state.bears - 1 })),
  reset: () => set({ bears: 0 })
}));

// 使用例
function BearCounter() {
  const bears = useBearStore(state => state.bears);
  const increase = useBearStore(state => state.increase);

  return (
    <div>
      <p>Bears: {bears}</p>
      <button onClick={increase}>Add Bear</button>
    </div>
  );
}
```

---

### Recoil

**説明**: Facebookが開発した状態管理ライブラリ。Reactに特化

**英語**: Recoil

**例**:
```typescript
import { atom, selector, useRecoilState, useRecoilValue } from 'recoil';

// Atomの定義（状態）
const textState = atom<string>({
  key: 'textState',
  default: ''
});

// Selectorの定義（派生状態）
const charCountState = selector({
  key: 'charCountState',
  get: ({ get }) => {
    const text = get(textState);
    return text.length;
  }
});

// 使用例
function TextInput() {
  const [text, setText] = useRecoilState(textState);

  return (
    <input
      type="text"
      value={text}
      onChange={(e) => setText(e.target.value)}
    />
  );
}

function CharCount() {
  const count = useRecoilValue(charCountState);
  return <div>Character Count: {count}</div>;
}
```

---

### 状態管理ライブラリの選び方

| ライブラリ | 学習コスト | ボイラープレート | 使いどころ |
|-----------|----------|--------------|----------|
| **Context API** | 低 | 少 | 小〜中規模、シンプルな状態 |
| **Redux** | 高 | 多 | 大規模、複雑な状態 |
| **Zustand** | 低 | 少 | 中規模、シンプルに使いたい |
| **Recoil** | 中 | 中 | 細かい状態管理、派生状態が多い |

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

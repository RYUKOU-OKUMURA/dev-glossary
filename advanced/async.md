# 非同期処理 (Asynchronous Programming)

非同期処理は、時間のかかる処理を待たずに次の処理を実行する仕組みです。
特にJavaScriptでは必須の概念で、API呼び出し、ファイル読み込み、タイマーなどで使用します。

## 📦 基本概念

### 同期 vs 非同期

#### 同期処理 (Synchronous)
**意味**: 処理が順番に実行される。1つの処理が終わるまで次に進まない

```javascript
console.log('1');
console.log('2');
console.log('3');
// 出力: 1, 2, 3（順番通り）
```

#### 非同期処理 (Asynchronous)
**意味**: 時間のかかる処理を待たずに次に進む。処理が完了したら後で結果を受け取る

```javascript
console.log('1');

setTimeout(() => {
  console.log('2');
}, 1000);

console.log('3');
// 出力: 1, 3, 2（2は1秒後）
```

**なぜ非同期が必要？**
- UIをブロックしない（フリーズしない）
- ネットワーク通信やファイルI/Oは時間がかかる
- 並行処理で効率化

---

## 🔄 コールバック (Callback)

### コールバックとは
**意味**: 関数を引数として渡し、処理完了後に呼び出される関数

```javascript
// ファイル読み込みの例（Node.js）
const fs = require('fs');

fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error:', err);
    return;
  }
  console.log('File content:', data);
});

console.log('Reading file...');
// 出力: Reading file... → File content: ...
```

### コールバック地獄 (Callback Hell)
**意味**: コールバックがネストして読みにくいコード

```javascript
// ❌ コールバック地獄
fs.readFile('file1.txt', (err, data1) => {
  if (err) return console.error(err);

  fs.readFile('file2.txt', (err, data2) => {
    if (err) return console.error(err);

    fs.readFile('file3.txt', (err, data3) => {
      if (err) return console.error(err);

      console.log(data1, data2, data3);
    });
  });
});
```

---

## 🎯 Promise (プロミス)

### Promise とは
**読み**: プロミス
**意味**: 非同期処理の結果を表すオブジェクト。成功（resolve）か失敗（reject）のどちらか

**3つの状態**:
- **Pending**: 処理中
- **Fulfilled**: 成功（resolved）
- **Rejected**: 失敗

```javascript
// Promiseの基本
const promise = new Promise((resolve, reject) => {
  // 非同期処理
  setTimeout(() => {
    const success = true;

    if (success) {
      resolve('Success!');  // 成功
    } else {
      reject('Error!');     // 失敗
    }
  }, 1000);
});

// Promiseを使う
promise
  .then(result => {
    console.log(result);  // 成功時: "Success!"
  })
  .catch(error => {
    console.error(error);  // 失敗時: "Error!"
  })
  .finally(() => {
    console.log('Done');  // 成功・失敗どちらでも実行
  });
```

### Promise チェーン

```javascript
// コールバック地獄を Promise で解決
fetch('https://api.example.com/user/1')
  .then(response => response.json())
  .then(user => {
    console.log('User:', user);
    return fetch(`https://api.example.com/posts?userId=${user.id}`);
  })
  .then(response => response.json())
  .then(posts => {
    console.log('Posts:', posts);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### Promise の作成

```javascript
// タイムアウト関数
function delay(ms) {
  return new Promise(resolve => {
    setTimeout(resolve, ms);
  });
}

delay(1000).then(() => {
  console.log('1秒経過');
});
```

```javascript
// API呼び出し
function fetchUser(id) {
  return new Promise((resolve, reject) => {
    fetch(`https://api.example.com/users/${id}`)
      .then(response => {
        if (!response.ok) {
          reject(new Error('User not found'));
        }
        return response.json();
      })
      .then(data => resolve(data))
      .catch(err => reject(err));
  });
}

fetchUser(1)
  .then(user => console.log(user))
  .catch(err => console.error(err));
```

---

## ⚡ async / await

### async/await とは
**意味**: Promiseをより読みやすく書くための構文糖衣。同期処理のように書ける

```javascript
// Promiseの場合
function getUser() {
  return fetch('https://api.example.com/user/1')
    .then(response => response.json())
    .then(user => {
      console.log(user);
      return user;
    })
    .catch(error => {
      console.error(error);
    });
}

// async/awaitの場合
async function getUser() {
  try {
    const response = await fetch('https://api.example.com/user/1');
    const user = await response.json();
    console.log(user);
    return user;
  } catch (error) {
    console.error(error);
  }
}
```

### async 関数の基本

```javascript
// async をつけると自動的に Promise を返す
async function hello() {
  return 'Hello';
}

hello().then(result => {
  console.log(result);  // "Hello"
});

// これと同じ
function hello() {
  return Promise.resolve('Hello');
}
```

### await の使い方

```javascript
async function fetchUserAndPosts(userId) {
  try {
    // ユーザー情報を取得（待機）
    const userResponse = await fetch(`https://api.example.com/users/${userId}`);
    const user = await userResponse.json();

    // ユーザーの投稿を取得（待機）
    const postsResponse = await fetch(`https://api.example.com/posts?userId=${userId}`);
    const posts = await postsResponse.json();

    return { user, posts };
  } catch (error) {
    console.error('Error:', error);
    throw error;
  }
}

// 使用例
fetchUserAndPosts(1).then(data => {
  console.log(data.user);
  console.log(data.posts);
});
```

### エラーハンドリング

```javascript
async function fetchData() {
  try {
    const response = await fetch('https://api.example.com/data');

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Failed to fetch data:', error);
    // エラーを再スロー or デフォルト値を返す
    return null;
  } finally {
    console.log('Fetch attempt completed');
  }
}
```

---

## 🔀 並行処理

### Promise.all
**意味**: 複数のPromiseを並行実行し、すべて完了を待つ。1つでも失敗すると全体が失敗

```javascript
async function fetchMultipleUsers() {
  try {
    const [user1, user2, user3] = await Promise.all([
      fetch('https://api.example.com/users/1').then(r => r.json()),
      fetch('https://api.example.com/users/2').then(r => r.json()),
      fetch('https://api.example.com/users/3').then(r => r.json())
    ]);

    console.log(user1, user2, user3);
  } catch (error) {
    console.error('One of the requests failed:', error);
  }
}

// 逐次実行（遅い）vs 並行実行（速い）
async function sequential() {
  const start = Date.now();

  const user1 = await fetchUser(1);  // 1秒待つ
  const user2 = await fetchUser(2);  // 1秒待つ
  const user3 = await fetchUser(3);  // 1秒待つ

  console.log(`Sequential: ${Date.now() - start}ms`);  // 約3000ms
}

async function parallel() {
  const start = Date.now();

  const [user1, user2, user3] = await Promise.all([
    fetchUser(1),
    fetchUser(2),
    fetchUser(3)
  ]);

  console.log(`Parallel: ${Date.now() - start}ms`);  // 約1000ms
}
```

---

### Promise.allSettled
**意味**: すべてのPromiseの結果を待つ。失敗しても続行

```javascript
async function fetchAllUsers() {
  const results = await Promise.allSettled([
    fetch('https://api.example.com/users/1').then(r => r.json()),
    fetch('https://api.example.com/users/999').then(r => r.json()),  // 存在しない
    fetch('https://api.example.com/users/3').then(r => r.json())
  ]);

  results.forEach((result, index) => {
    if (result.status === 'fulfilled') {
      console.log(`User ${index + 1}:`, result.value);
    } else {
      console.error(`User ${index + 1} failed:`, result.reason);
    }
  });
}
```

---

### Promise.race
**意味**: 最初に完了したPromiseの結果を返す

```javascript
async function fetchWithTimeout(url, timeout = 5000) {
  const fetchPromise = fetch(url);
  const timeoutPromise = new Promise((_, reject) => {
    setTimeout(() => reject(new Error('Timeout')), timeout);
  });

  try {
    const response = await Promise.race([fetchPromise, timeoutPromise]);
    return await response.json();
  } catch (error) {
    console.error('Request failed or timed out:', error);
  }
}
```

---

### Promise.any
**意味**: 最初に成功したPromiseの結果を返す。すべて失敗すると失敗

```javascript
async function fetchFromMultipleSources() {
  try {
    const data = await Promise.any([
      fetch('https://api1.example.com/data').then(r => r.json()),
      fetch('https://api2.example.com/data').then(r => r.json()),
      fetch('https://api3.example.com/data').then(r => r.json())
    ]);

    console.log('Got data from one of the sources:', data);
  } catch (error) {
    console.error('All sources failed:', error);
  }
}
```

---

## 🔄 イベントループ (Event Loop)

### イベントループとは
**意味**: JavaScriptのランタイムが非同期処理を管理する仕組み

```javascript
console.log('1');

setTimeout(() => {
  console.log('2');
}, 0);

Promise.resolve().then(() => {
  console.log('3');
});

console.log('4');

// 出力: 1, 4, 3, 2
```

**実行順序**:
1. **同期コード**: console.log('1'), console.log('4')
2. **マイクロタスク**: Promise.then() → console.log('3')
3. **マクロタスク**: setTimeout() → console.log('2')

**タスクキューの優先順位**:
- マイクロタスク（高優先度）: Promise, queueMicrotask
- マクロタスク（低優先度）: setTimeout, setInterval, setImmediate

---

## 🧵 並行 vs 並列

### 並行 (Concurrency)
**意味**: 複数のタスクを切り替えながら実行。シングルスレッド

```javascript
// JavaScriptは並行処理（1つのスレッドで複数タスクを管理）
async function concurrency() {
  await Promise.all([
    task1(),  // タスクを開始
    task2(),  // タスクを開始
    task3()   // タスクを開始
  ]);
  // 1つのスレッドで3つのタスクを管理
}
```

---

### 並列 (Parallelism)
**意味**: 複数のタスクを同時に実行。マルチスレッド/マルチコア

```javascript
// Web Worker を使った並列処理（別スレッド）
const worker = new Worker('worker.js');

worker.postMessage({ data: largeArray });

worker.onmessage = (event) => {
  console.log('Result from worker:', event.data);
};
```

---

## 💡 実践的なパターン

### リトライ処理

```javascript
async function fetchWithRetry(url, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error('HTTP error');
      return await response.json();
    } catch (error) {
      console.log(`Attempt ${i + 1} failed`);

      if (i === maxRetries - 1) {
        throw error;  // 最後の試行で失敗したら例外をスロー
      }

      // 指数バックオフ: 2秒、4秒、8秒...
      await delay(Math.pow(2, i) * 1000);
    }
  }
}
```

---

### キャンセル可能な Promise

```javascript
class CancellablePromise {
  constructor(executor) {
    this.cancelled = false;

    this.promise = new Promise((resolve, reject) => {
      executor(
        (value) => {
          if (!this.cancelled) resolve(value);
        },
        (error) => {
          if (!this.cancelled) reject(error);
        }
      );
    });
  }

  cancel() {
    this.cancelled = true;
  }

  then(onFulfilled, onRejected) {
    return this.promise.then(onFulfilled, onRejected);
  }

  catch(onRejected) {
    return this.promise.catch(onRejected);
  }
}

// 使用例
const request = new CancellablePromise((resolve) => {
  setTimeout(() => resolve('Data'), 5000);
});

request.then(data => console.log(data));

// 3秒後にキャンセル
setTimeout(() => request.cancel(), 3000);
```

---

### デバウンス（Debounce）

```javascript
function debounce(func, delay) {
  let timeoutId;

  return function(...args) {
    clearTimeout(timeoutId);

    timeoutId = setTimeout(() => {
      func.apply(this, args);
    }, delay);
  };
}

// 検索ボックスの例
const searchInput = document.querySelector('#search');

const handleSearch = debounce(async (query) => {
  if (!query) return;

  const results = await fetch(`/api/search?q=${query}`);
  // 結果を表示
}, 300);  // 300ms待ってから実行

searchInput.addEventListener('input', (e) => {
  handleSearch(e.target.value);
});
```

---

### スロットル（Throttle）

```javascript
function throttle(func, limit) {
  let inThrottle;

  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;

      setTimeout(() => {
        inThrottle = false;
      }, limit);
    }
  };
}

// スクロールイベントの例
window.addEventListener('scroll', throttle(() => {
  console.log('Scrolled');
}, 1000));  // 1秒に1回だけ実行
```

---

## 🔗 関連用語

- [フロントエンド](../web/frontend.md) - ブラウザでの非同期処理
- [バックエンド](../web/backend.md) - サーバーサイドの非同期処理
- [テスト](./testing.md) - 非同期処理のテスト

---

## 📚 参考リソース

- MDN - Promises: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
- MDN - async/await: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await
- JavaScript Event Loop: https://www.youtube.com/watch?v=8aGhZQkoFbQ

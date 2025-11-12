# アルゴリズム

効率的な問題解決の手法について学びます。

## アルゴリズムとは

**説明**: 問題を解くための手順。効率的にデータを処理する方法。

**英語**: Algorithm

---

## 計算量 (Time Complexity)

**説明**: アルゴリズムの実行時間を表す指標。

**英語**: Time Complexity

**表記**: Big O記法

### 主な計算量

**O(1) - 定数時間**:
```javascript
// 配列の要素へのアクセス
arr[0];  // どんなに配列が大きくても同じ速さ
```

**O(log n) - 対数時間**:
```javascript
// 二分探索
// データが2倍になっても処理時間は少ししか増えない
```

**O(n) - 線形時間**:
```javascript
// 配列の走査
for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);
}
```

**O(n log n)**:
```javascript
// 効率的なソート（マージソート、クイックソート）
arr.sort();
```

**O(n²) - 二乗時間**:
```javascript
// ネストしたループ
for (let i = 0; i < n; i++) {
  for (let j = 0; j < n; j++) {
    // 処理
  }
}
```

**O(2ⁿ) - 指数時間**:
```javascript
// フィボナッチ数列（ナイーブな実装）
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}
```

**速さの比較**:
```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ)
速い ←──────────────────────────────────→ 遅い
```

---

## 空間計算量 (Space Complexity)

**説明**: アルゴリズムが使用するメモリ量。

**英語**: Space Complexity

**例**:
```javascript
// O(1) - 定数空間
function sum(arr) {
  let total = 0;  // 固定のメモリ
  for (let num of arr) {
    total += num;
  }
  return total;
}

// O(n) - 線形空間
function double(arr) {
  let result = [];  // 入力と同じサイズ
  for (let num of arr) {
    result.push(num * 2);
  }
  return result;
}
```

---

## ソートアルゴリズム

### バブルソート
**計算量**: O(n²)

```javascript
function bubbleSort(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        // 交換
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}
```

### クイックソート
**計算量**: 平均 O(n log n), 最悪 O(n²)

```javascript
function quickSort(arr) {
  if (arr.length <= 1) return arr;

  const pivot = arr[0];
  const left = arr.slice(1).filter(x => x < pivot);
  const right = arr.slice(1).filter(x => x >= pivot);

  return [...quickSort(left), pivot, ...quickSort(right)];
}
```

### マージソート
**計算量**: O(n log n)

```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;

  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));

  return merge(left, right);
}

function merge(left, right) {
  let result = [];
  let i = 0, j = 0;

  while (i < left.length && j < right.length) {
    if (left[i] < right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }

  return result.concat(left.slice(i)).concat(right.slice(j));
}
```

---

## 探索アルゴリズム

### 線形探索
**計算量**: O(n)

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) {
      return i;
    }
  }
  return -1;
}
```

### 二分探索
**計算量**: O(log n)
**条件**: ソート済み配列

```javascript
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);

    if (arr[mid] === target) {
      return mid;
    } else if (arr[mid] < target) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }

  return -1;
}
```

---

## データ構造

### 配列 (Array)
```javascript
let arr = [1, 2, 3, 4, 5];

// アクセス: O(1)
arr[0];

// 追加: O(1) (末尾), O(n) (先頭)
arr.push(6);
arr.unshift(0);

// 削除: O(1) (末尾), O(n) (先頭)
arr.pop();
arr.shift();
```

### 連結リスト (Linked List)
```javascript
class Node {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}

class LinkedList {
  constructor() {
    this.head = null;
  }

  // 先頭に追加: O(1)
  prepend(value) {
    const node = new Node(value);
    node.next = this.head;
    this.head = node;
  }

  // 検索: O(n)
  find(value) {
    let current = this.head;
    while (current) {
      if (current.value === value) return current;
      current = current.next;
    }
    return null;
  }
}
```

### スタック (Stack)
**LIFO** (Last In, First Out)

```javascript
class Stack {
  constructor() {
    this.items = [];
  }

  push(item) {
    this.items.push(item);
  }

  pop() {
    return this.items.pop();
  }

  peek() {
    return this.items[this.items.length - 1];
  }

  isEmpty() {
    return this.items.length === 0;
  }
}
```

### キュー (Queue)
**FIFO** (First In, First Out)

```javascript
class Queue {
  constructor() {
    this.items = [];
  }

  enqueue(item) {
    this.items.push(item);
  }

  dequeue() {
    return this.items.shift();
  }

  isEmpty() {
    return this.items.length === 0;
  }
}
```

### ハッシュテーブル (Hash Table)
**計算量**: 平均 O(1)

```javascript
// JavaScriptのオブジェクトやMapがハッシュテーブル
let map = new Map();

map.set('key', 'value');  // O(1)
map.get('key');           // O(1)
map.delete('key');        // O(1)
```

### 木 (Tree)

**二分木**:
```javascript
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

// 二分探索木 (BST)
class BinarySearchTree {
  constructor() {
    this.root = null;
  }

  insert(value) {
    const node = new TreeNode(value);
    if (!this.root) {
      this.root = node;
      return;
    }

    let current = this.root;
    while (true) {
      if (value < current.value) {
        if (!current.left) {
          current.left = node;
          return;
        }
        current = current.left;
      } else {
        if (!current.right) {
          current.right = node;
          return;
        }
        current = current.right;
      }
    }
  }

  search(value) {
    let current = this.root;
    while (current) {
      if (value === current.value) return true;
      if (value < current.value) {
        current = current.left;
      } else {
        current = current.right;
      }
    }
    return false;
  }
}
```

### グラフ (Graph)
```javascript
class Graph {
  constructor() {
    this.adjacencyList = {};
  }

  addVertex(vertex) {
    if (!this.adjacencyList[vertex]) {
      this.adjacencyList[vertex] = [];
    }
  }

  addEdge(v1, v2) {
    this.adjacencyList[v1].push(v2);
    this.adjacencyList[v2].push(v1);  // 無向グラフ
  }

  // 深さ優先探索 (DFS)
  dfs(start) {
    const result = [];
    const visited = {};

    const traverse = (vertex) => {
      visited[vertex] = true;
      result.push(vertex);

      for (let neighbor of this.adjacencyList[vertex]) {
        if (!visited[neighbor]) {
          traverse(neighbor);
        }
      }
    };

    traverse(start);
    return result;
  }

  // 幅優先探索 (BFS)
  bfs(start) {
    const queue = [start];
    const result = [];
    const visited = { [start]: true };

    while (queue.length) {
      const vertex = queue.shift();
      result.push(vertex);

      for (let neighbor of this.adjacencyList[vertex]) {
        if (!visited[neighbor]) {
          visited[neighbor] = true;
          queue.push(neighbor);
        }
      }
    }

    return result;
  }
}
```

---

## 動的計画法 (Dynamic Programming)

**説明**: 大きな問題を小さな部分問題に分割して解く手法。

**英語**: Dynamic Programming (DP)

**例**: フィボナッチ数列
```javascript
// ナイーブな実装: O(2ⁿ)
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

// メモ化: O(n)
function fibMemo(n, memo = {}) {
  if (n in memo) return memo[n];
  if (n <= 1) return n;

  memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
  return memo[n];
}

// ボトムアップ: O(n)
function fibDP(n) {
  if (n <= 1) return n;

  let dp = [0, 1];
  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }
  return dp[n];
}
```

---

## 再帰 (Recursion)

**説明**: 関数が自分自身を呼び出すこと。

**英語**: Recursion

**構成要素**:
- **ベースケース**: 終了条件
- **再帰ケース**: 自分自身を呼び出す

**例**:
```javascript
// 階乗
function factorial(n) {
  if (n <= 1) return 1;  // ベースケース
  return n * factorial(n - 1);  // 再帰ケース
}

// 配列の合計
function sum(arr) {
  if (arr.length === 0) return 0;
  return arr[0] + sum(arr.slice(1));
}
```

---

## 貪欲法 (Greedy Algorithm)

**説明**: 各ステップで最良の選択をする手法。

**英語**: Greedy Algorithm

**例**: コイン問題
```javascript
function minCoins(amount, coins) {
  coins.sort((a, b) => b - a);  // 大きい順
  let count = 0;

  for (let coin of coins) {
    while (amount >= coin) {
      amount -= coin;
      count++;
    }
  }

  return amount === 0 ? count : -1;
}

minCoins(47, [25, 10, 5, 1]);  // 6枚
```

---

## 分割統治法 (Divide and Conquer)

**説明**: 問題を小さな部分に分割して解く。

**英語**: Divide and Conquer

**手順**:
1. **分割**: 問題を小さな部分に分割
2. **統治**: 部分問題を解く
3. **結合**: 解を組み合わせる

**例**: マージソート（前述）

---

## 二分探索木 (BST)

**説明**: 各ノードが最大2つの子を持ち、左<親<右の関係を満たす木。

**英語**: Binary Search Tree

**操作の計算量**: 平均 O(log n), 最悪 O(n)

---

## ヒープ (Heap)

**説明**: 親が常に子より大きい（または小さい）完全二分木。

**英語**: Heap

**種類**:
- **最大ヒープ**: 親 ≥ 子
- **最小ヒープ**: 親 ≤ 子

**用途**: 優先度付きキュー

---

## よく使うアルゴリズムのパターン

### 2つのポインタ
```javascript
// 配列の両端から探索
function twoSum(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left < right) {
    const sum = arr[left] + arr[right];
    if (sum === target) {
      return [left, right];
    } else if (sum < target) {
      left++;
    } else {
      right--;
    }
  }
  return null;
}
```

### スライディングウィンドウ
```javascript
// 固定サイズのウィンドウを移動
function maxSum(arr, k) {
  let maxSum = 0;
  let windowSum = 0;

  // 最初のウィンドウ
  for (let i = 0; i < k; i++) {
    windowSum += arr[i];
  }
  maxSum = windowSum;

  // ウィンドウをスライド
  for (let i = k; i < arr.length; i++) {
    windowSum = windowSum - arr[i - k] + arr[i];
    maxSum = Math.max(maxSum, windowSum);
  }

  return maxSum;
}
```

### 頻度カウント
```javascript
// 文字の出現回数をカウント
function charFrequency(str) {
  const freq = {};
  for (let char of str) {
    freq[char] = (freq[char] || 0) + 1;
  }
  return freq;
}
```

---

## パフォーマンス最適化のヒント

1. **適切なデータ構造を選ぶ**
   - 検索が多い → ハッシュテーブル
   - 順序が重要 → 配列、連結リスト

2. **不要なループを避ける**
   - O(n²) → O(n) に改善できないか

3. **早期リターン**
   - 条件を満たしたらすぐ返す

4. **メモ化**
   - 計算結果をキャッシュ

5. **組み込みメソッドを活用**
   - `Array.prototype.sort()` など

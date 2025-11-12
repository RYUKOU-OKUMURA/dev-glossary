# プログラミング基礎

プログラミングの基本となる概念を学びます。

## 変数 (Variable)

**説明**: データを入れておく箱のようなもの。値を保存して、後で使うことができます。

**英語**: Variable

**例**:
```javascript
// 数値を保存
let age = 25;

// 文字列を保存
let name = "太郎";

// 変数を使って計算
let nextAge = age + 1;  // 26
```

**ポイント**:
- `let`, `const`, `var` などで宣言します（言語によって異なる）
- 変数名は意味のある名前をつけると良い
- `const` は再代入できない変数（定数）

---

## 関数 (Function)

**説明**: 一連の処理をまとめたもの。同じ処理を何度も書かずに、繰り返し使えるようにします。

**英語**: Function

**例**:
```javascript
// 関数を定義
function greet(name) {
  return "こんにちは、" + name + "さん！";
}

// 関数を呼び出す
let message = greet("太郎");  // "こんにちは、太郎さん！"
```

**ポイント**:
- `function` キーワードで定義（言語によって異なる）
- 引数 (Parameter) でデータを受け取る
- `return` で結果を返す
- 関数を使うことを「関数を呼び出す (Call)」と言う

---

## 引数 (Parameter / Argument)

**説明**: 関数に渡す値のこと。

**英語**: Parameter (定義時), Argument (呼び出し時)

**例**:
```javascript
// name は引数（パラメータ）
function add(a, b) {
  return a + b;
}

// 3 と 5 は引数（アーギュメント）
let result = add(3, 5);  // 8
```

**ポイント**:
- Parameter: 関数定義時の変数名
- Argument: 関数呼び出し時の実際の値

---

## 返り値 (Return Value)

**説明**: 関数が処理した結果として返す値。

**英語**: Return Value

**例**:
```javascript
function multiply(a, b) {
  return a * b;  // この結果が返り値
}

let result = multiply(4, 5);  // result に 20 が入る
```

---

## ループ (Loop)

**説明**: 同じ処理を繰り返し実行すること。

**英語**: Loop / Iteration

**例**:
```javascript
// for ループ
for (let i = 0; i < 5; i++) {
  console.log(i);  // 0, 1, 2, 3, 4 と出力される
}

// while ループ
let count = 0;
while (count < 3) {
  console.log(count);
  count++;
}
```

**ポイント**:
- `for`: 回数が決まっている時に使う
- `while`: 条件が満たされる間繰り返す
- `break`: ループを途中で抜ける
- `continue`: 次のループへスキップ

---

## スコープ (Scope)

**説明**: 変数が使える範囲のこと。

**英語**: Scope

**例**:
```javascript
let globalVar = "グローバル";  // どこからでも使える

function myFunc() {
  let localVar = "ローカル";  // この関数内でのみ使える
  console.log(globalVar);     // OK
  console.log(localVar);      // OK
}

console.log(globalVar);  // OK
console.log(localVar);   // エラー！関数の外からは見えない
```

**種類**:
- **グローバルスコープ**: プログラム全体で使える
- **ローカルスコープ**: 関数やブロック内でのみ使える

---

## 代入 (Assignment)

**説明**: 変数に値を入れること。

**英語**: Assignment

**例**:
```javascript
let x = 10;      // 10 を x に代入
x = x + 5;       // x の値を 15 に更新
x += 5;          // 上と同じ意味（複合代入演算子）
```

---

## 演算子 (Operator)

**説明**: 計算や比較などの操作を行う記号。

**英語**: Operator

**種類**:

### 算術演算子
```javascript
let a = 10;
let b = 3;

a + b;  // 13 (足し算)
a - b;  // 7  (引き算)
a * b;  // 30 (掛け算)
a / b;  // 3.333... (割り算)
a % b;  // 1  (余り)
a ** b; // 1000 (べき乗: 10の3乗)
```

### 比較演算子
```javascript
10 == "10";   // true  (値が等しい)
10 === "10";  // false (値と型が等しい)
10 != 5;      // true  (等しくない)
10 > 5;       // true  (より大きい)
10 < 5;       // false (より小さい)
10 >= 10;     // true  (以上)
```

### 論理演算子
```javascript
true && false;  // false (AND: 両方true)
true || false;  // true  (OR: どちらかtrue)
!true;          // false (NOT: 反転)
```

---

## コメント (Comment)

**説明**: プログラムの説明を書くための文。実行されません。

**英語**: Comment

**例**:
```javascript
// これは1行コメント

/*
  これは
  複数行
  コメント
*/

let x = 10;  // コードの横にも書ける
```

**ポイント**:
- コードの説明を書く
- 一時的にコードを無効化する（コメントアウト）
- 他の人（未来の自分含む）が読みやすくなる

---

## 式 (Expression)

**説明**: 値を生成するコードの断片。

**英語**: Expression

**例**:
```javascript
5 + 3           // 式（値: 8）
"Hello"         // 式（値: "Hello"）
x > 10          // 式（値: true or false）
myFunc()        // 式（関数の返り値）
```

---

## 文 (Statement)

**説明**: プログラムの1つの命令。

**英語**: Statement

**例**:
```javascript
let x = 5;              // 変数宣言文
if (x > 0) { }          // if文
for (let i = 0; i < 5; i++) { }  // for文
return x;               // return文
```

**違い**:
- **式**: 値になる
- **文**: 処理を実行する

---

## インデント (Indentation)

**説明**: コードの階層構造を見やすくするための字下げ。

**英語**: Indentation

**例**:
```javascript
// 良い例（インデントあり）
function calculate() {
  if (true) {
    let x = 10;
    return x;
  }
}

// 悪い例（インデントなし）
function calculate() {
if (true) {
let x = 10;
return x;
}
}
```

**ポイント**:
- スペース2個 or 4個 or タブ1個が一般的
- コードの可読性が大幅に向上
- 多くのエディタは自動でインデントしてくれる

---

## 定数 (Constant)

**説明**: 一度設定したら変更できない値。

**英語**: Constant

**例**:
```javascript
const PI = 3.14159;
const MAX_SIZE = 100;

PI = 3.14;  // エラー！定数は再代入できない
```

**ポイント**:
- 変更されてはいけない値に使う
- 慣習として大文字+アンダースコアで書くことが多い
- プログラムの安全性を高める

---

## キーワード (Keyword)

**説明**: プログラミング言語で特別な意味を持つ予約語。

**英語**: Keyword / Reserved Word

**例**:
```javascript
// これらは全てキーワード
let, const, var
if, else, switch
for, while, do
function, return
class, extends
true, false, null
```

**ポイント**:
- キーワードは変数名として使えない
- 言語によってキーワードは異なる

# データ型 (Data Types)

プログラミングで扱うデータの種類について学びます。

## データ型とは

**説明**: データの種類を表すもの。データ型によって、できる操作が変わります。

**英語**: Data Type

---

## プリミティブ型 (Primitive Types)

**説明**: 基本的なデータ型。これ以上分解できない単純な値。

**英語**: Primitive Type

---

## 数値型 (Number)

**説明**: 数値を表すデータ型。

**英語**: Number / Integer / Float

**例**:
```javascript
let integer = 42;           // 整数
let float = 3.14;           // 浮動小数点数
let negative = -10;         // 負の数
let billion = 1_000_000;    // 読みやすく区切れる（言語による）
```

**種類**:
- **整数 (Integer)**: 1, 2, 100, -5 など
- **浮動小数点数 (Float/Double)**: 3.14, -0.5, 2.0 など

**演算**:
```javascript
10 + 5   // 15
10 - 5   // 5
10 * 5   // 50
10 / 5   // 2
10 % 3   // 1 (余り)
```

---

## 文字列型 (String)

**説明**: テキストを表すデータ型。文字の並び。

**英語**: String

**例**:
```javascript
let greeting = "こんにちは";
let name = '太郎';
let message = `Hello, ${name}!`;  // テンプレートリテラル

// 文字列の連結
let fullName = "山田" + " " + "太郎";  // "山田 太郎"

// 文字列の長さ
let length = greeting.length;  // 5
```

**操作**:
```javascript
let text = "Hello World";

text.toUpperCase();      // "HELLO WORLD"
text.toLowerCase();      // "hello world"
text.includes("World");  // true
text.split(" ");         // ["Hello", "World"]
text.substring(0, 5);    // "Hello"
```

**エスケープシーケンス**:
```javascript
"改行\n文字";        // 改行
"タブ\t文字";        // タブ
"引用符 \" の使用";  // "を文字として使う
'シングル \' クォート';
```

---

## 真偽値型 (Boolean)

**説明**: true (真) または false (偽) の2つの値だけを持つ型。

**英語**: Boolean

**例**:
```javascript
let isActive = true;
let isCompleted = false;

// 比較の結果は真偽値
let isAdult = age >= 18;     // true or false
let isEqual = (10 === 10);   // true
```

**使用例**:
```javascript
if (isActive) {
  console.log("アクティブです");
}

let canVote = age >= 18 && isCitizen;  // 両方trueならtrue
```

---

## null

**説明**: 「値が存在しない」ことを明示的に示す特別な値。

**英語**: null

**例**:
```javascript
let user = null;  // ユーザーは存在しない

if (user === null) {
  console.log("ユーザーが見つかりません");
}
```

---

## undefined

**説明**: 「値が定義されていない」ことを示す値。

**英語**: undefined

**例**:
```javascript
let x;               // 宣言したが代入していない → undefined
console.log(x);      // undefined

function test() {}   // returnがない関数
let result = test(); // undefined
```

**nullとの違い**:
- `null`: 意図的に「空」を設定
- `undefined`: 値がまだ設定されていない

---

## 配列 (Array)

**説明**: 複数の値を順序付きで格納できるデータ構造。

**英語**: Array / List

**例**:
```javascript
// 配列の作成
let fruits = ["りんご", "バナナ", "オレンジ"];
let numbers = [1, 2, 3, 4, 5];
let mixed = [1, "text", true, null];  // 異なる型も入れられる

// アクセス（インデックスは0から始まる）
fruits[0];  // "りんご"
fruits[1];  // "バナナ"

// 要素の追加
fruits.push("ぶどう");      // 末尾に追加
fruits.unshift("いちご");   // 先頭に追加

// 要素の削除
fruits.pop();      // 末尾を削除
fruits.shift();    // 先頭を削除

// 配列の長さ
fruits.length;  // 3
```

**便利なメソッド**:
```javascript
let numbers = [1, 2, 3, 4, 5];

// map: 各要素を変換
let doubled = numbers.map(n => n * 2);  // [2, 4, 6, 8, 10]

// filter: 条件に合う要素だけ
let evens = numbers.filter(n => n % 2 === 0);  // [2, 4]

// find: 最初に見つかった要素
let found = numbers.find(n => n > 3);  // 4

// includes: 要素が含まれるか
numbers.includes(3);  // true

// join: 文字列に変換
numbers.join("-");  // "1-2-3-4-5"
```

---

## オブジェクト (Object)

**説明**: キーと値のペアの集まり。データをまとめて管理できる。

**英語**: Object

**例**:
```javascript
// オブジェクトの作成
let person = {
  name: "太郎",
  age: 25,
  city: "東京",
  isStudent: false
};

// プロパティへのアクセス
person.name;        // "太郎"
person["age"];      // 25

// プロパティの追加・変更
person.email = "taro@example.com";  // 追加
person.age = 26;                     // 変更

// プロパティの削除
delete person.city;

// メソッド（オブジェクト内の関数）
let user = {
  name: "太郎",
  greet: function() {
    return "こんにちは、" + this.name + "です";
  }
};

user.greet();  // "こんにちは、太郎です"
```

**オブジェクトの操作**:
```javascript
let car = {
  brand: "Toyota",
  model: "Camry",
  year: 2020
};

// キーの一覧
Object.keys(car);    // ["brand", "model", "year"]

// 値の一覧
Object.values(car);  // ["Toyota", "Camry", 2020]

// キーと値のペア
Object.entries(car); // [["brand", "Toyota"], ["model", "Camry"], ...]
```

---

## 型変換 (Type Conversion)

**説明**: あるデータ型を別のデータ型に変換すること。

**英語**: Type Conversion / Type Casting

**例**:
```javascript
// 文字列 → 数値
let str = "123";
let num = Number(str);     // 123
let parsed = parseInt(str); // 123

// 数値 → 文字列
let n = 123;
let s = String(n);         // "123"
let s2 = n.toString();     // "123"

// 真偽値への変換
Boolean(1);        // true
Boolean(0);        // false
Boolean("text");   // true
Boolean("");       // false
Boolean(null);     // false
```

**暗黙的な型変換**:
```javascript
"5" + 3;      // "53" (数値が文字列に変換される)
"5" - 3;      // 2 (文字列が数値に変換される)
1 + true;     // 2 (trueが1に変換される)
```

---

## 型チェック (Type Checking)

**説明**: データの型を確認すること。

**英語**: Type Checking

**例**:
```javascript
typeof 42;              // "number"
typeof "hello";         // "string"
typeof true;            // "boolean"
typeof undefined;       // "undefined"
typeof null;            // "object" (歴史的な理由でバグ)
typeof [];              // "object"
typeof {};              // "object"
typeof function() {};   // "function"

// 配列かどうかのチェック
Array.isArray([]);      // true
Array.isArray({});      // false
```

---

## JSON

**説明**: データを文字列形式で表現する方法。データの保存や送受信に使われる。

**英語**: JSON (JavaScript Object Notation)

**例**:
```javascript
// JavaScriptのオブジェクト
let user = {
  name: "太郎",
  age: 25,
  skills: ["JavaScript", "Python"]
};

// オブジェクト → JSON文字列
let jsonString = JSON.stringify(user);
// '{"name":"太郎","age":25,"skills":["JavaScript","Python"]}'

// JSON文字列 → オブジェクト
let parsed = JSON.parse(jsonString);
```

**用途**:
- APIでのデータ送受信
- ファイルへのデータ保存
- 設定ファイル（package.json など）

---

## 参照型と値型

**説明**: データの扱われ方の違い。

**英語**: Reference Type vs Value Type

**値型（プリミティブ型）**:
```javascript
let a = 10;
let b = a;  // 値がコピーされる
b = 20;

console.log(a);  // 10 (変わらない)
console.log(b);  // 20
```

**参照型（オブジェクト・配列）**:
```javascript
let arr1 = [1, 2, 3];
let arr2 = arr1;  // 参照がコピーされる
arr2.push(4);

console.log(arr1);  // [1, 2, 3, 4] (変わってしまう！)
console.log(arr2);  // [1, 2, 3, 4]

// コピーを作る方法
let arr3 = [...arr1];  // スプレッド構文
let arr4 = arr1.slice();  // slice メソッド
```

**ポイント**:
- プリミティブ型は値がコピーされる
- オブジェクトや配列は参照がコピーされる
- 意図しない変更を防ぐために注意が必要

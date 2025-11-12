# 制御構造 (Control Structures)

プログラムの流れを制御する構文について学びます。

## 制御構造とは

**説明**: プログラムの実行順序を制御する仕組み。条件によって処理を分けたり、繰り返したりできます。

**英語**: Control Structure / Control Flow

---

## 条件分岐 (Conditional)

**説明**: 条件によって実行する処理を変えること。

**英語**: Conditional Statement

---

## if 文

**説明**: 条件がtrueの時だけ処理を実行します。

**英語**: if statement

**基本形**:
```javascript
let age = 18;

if (age >= 18) {
  console.log("成人です");
}
```

**if-else**:
```javascript
if (age >= 18) {
  console.log("成人です");
} else {
  console.log("未成年です");
}
```

**if-else if-else**:
```javascript
let score = 85;

if (score >= 90) {
  console.log("優秀");
} else if (score >= 70) {
  console.log("良好");
} else if (score >= 60) {
  console.log("合格");
} else {
  console.log("不合格");
}
```

**ネストした if**:
```javascript
if (isLoggedIn) {
  if (isAdmin) {
    console.log("管理者ページへようこそ");
  } else {
    console.log("ユーザーページへようこそ");
  }
}
```

---

## 三項演算子 (Ternary Operator)

**説明**: if-elseを1行で書ける短縮形。

**英語**: Ternary Operator / Conditional Operator

**構文**: `条件 ? 真の時の値 : 偽の時の値`

**例**:
```javascript
let age = 20;
let status = age >= 18 ? "成人" : "未成年";  // "成人"

// if-elseで書いた場合
let status;
if (age >= 18) {
  status = "成人";
} else {
  status = "未成年";
}

// 複雑な例
let price = isMember ? (isVIP ? 100 : 200) : 300;
```

---

## switch 文

**説明**: 1つの値に対して複数の分岐を書く時に便利。

**英語**: switch statement

**例**:
```javascript
let day = "月曜日";

switch (day) {
  case "月曜日":
    console.log("週の始まりです");
    break;
  case "金曜日":
    console.log("週末が近いです");
    break;
  case "土曜日":
  case "日曜日":  // 複数のcaseをまとめられる
    console.log("週末です");
    break;
  default:  // どれにも当てはまらない時
    console.log("平日です");
}
```

**ポイント**:
- `break`を忘れると次のcaseも実行される（fall-through）
- `default`は省略可能だが、あると安全

---

## for ループ

**説明**: 決まった回数だけ処理を繰り返す。

**英語**: for loop

**基本形**:
```javascript
// 0から4まで繰り返す
for (let i = 0; i < 5; i++) {
  console.log(i);  // 0, 1, 2, 3, 4
}
```

**構文**: `for (初期化; 条件; 更新) { 処理 }`

**配列の走査**:
```javascript
let fruits = ["りんご", "バナナ", "オレンジ"];

// インデックスを使う
for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}

// for...of（要素を直接取得）
for (let fruit of fruits) {
  console.log(fruit);
}

// forEach メソッド
fruits.forEach(function(fruit, index) {
  console.log(index + ": " + fruit);
});
```

**オブジェクトの走査**:
```javascript
let person = {
  name: "太郎",
  age: 25,
  city: "東京"
};

// for...in（キーを取得）
for (let key in person) {
  console.log(key + ": " + person[key]);
}

// Object.entries を使う方法
for (let [key, value] of Object.entries(person)) {
  console.log(key + ": " + value);
}
```

---

## while ループ

**説明**: 条件がtrueの間、処理を繰り返す。

**英語**: while loop

**例**:
```javascript
let count = 0;

while (count < 5) {
  console.log(count);
  count++;
}

// 無限ループに注意！
while (true) {
  // 終了条件がないとずっと実行される
  break;  // breakで抜ける
}
```

**使い分け**:
- `for`: 回数が決まっている時
- `while`: 条件が満たされるまで続ける時

---

## do-while ループ

**説明**: 最低1回は実行され、その後条件をチェックするループ。

**英語**: do-while loop

**例**:
```javascript
let i = 0;

do {
  console.log(i);
  i++;
} while (i < 5);

// whileとの違い
let x = 10;

// do-while: 1回は実行される
do {
  console.log("実行されます");  // これは実行される
} while (x < 5);

// while: 条件が最初からfalseなら実行されない
while (x < 5) {
  console.log("実行されません");  // これは実行されない
}
```

---

## break

**説明**: ループや switch を途中で抜ける。

**英語**: break statement

**例**:
```javascript
// ループを途中で抜ける
for (let i = 0; i < 10; i++) {
  if (i === 5) {
    break;  // i が 5 になったらループを抜ける
  }
  console.log(i);  // 0, 1, 2, 3, 4
}

// 条件を満たす要素を見つけたら終了
let numbers = [1, 3, 5, 7, 8, 9];
for (let num of numbers) {
  if (num % 2 === 0) {
    console.log("最初の偶数: " + num);
    break;
  }
}
```

---

## continue

**説明**: ループの現在の反復をスキップして次へ進む。

**英語**: continue statement

**例**:
```javascript
// 奇数だけ表示
for (let i = 0; i < 10; i++) {
  if (i % 2 === 0) {
    continue;  // 偶数の時はスキップ
  }
  console.log(i);  // 1, 3, 5, 7, 9
}

// 特定の要素を除外
let items = ["りんご", null, "バナナ", undefined, "オレンジ"];
for (let item of items) {
  if (!item) {
    continue;  // null や undefined をスキップ
  }
  console.log(item);
}
```

**break と continue の違い**:
- `break`: ループ全体を抜ける
- `continue`: 今回の反復だけスキップ

---

## try-catch (エラー処理)

**説明**: エラーが発生する可能性のある処理を安全に実行する。

**英語**: try-catch statement / Error Handling

**基本形**:
```javascript
try {
  // エラーが発生する可能性のあるコード
  let result = riskyOperation();
} catch (error) {
  // エラーが発生した時の処理
  console.log("エラーが発生しました: " + error.message);
}
```

**finally ブロック**:
```javascript
try {
  // 処理
  openFile();
  processFile();
} catch (error) {
  // エラー処理
  console.log("エラー: " + error);
} finally {
  // エラーの有無に関わらず必ず実行される
  closeFile();
}
```

**エラーを投げる**:
```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("0で割ることはできません");
  }
  return a / b;
}

try {
  let result = divide(10, 0);
} catch (error) {
  console.log(error.message);  // "0で割ることはできません"
}
```

**カスタムエラー**:
```javascript
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

function validateAge(age) {
  if (age < 0) {
    throw new ValidationError("年齢は0以上である必要があります");
  }
}

try {
  validateAge(-5);
} catch (error) {
  if (error instanceof ValidationError) {
    console.log("検証エラー: " + error.message);
  } else {
    console.log("その他のエラー: " + error);
  }
}
```

---

## ガード節 (Guard Clause)

**説明**: 条件を満たさない場合に早期に処理を終了させる書き方。

**英語**: Guard Clause / Early Return

**悪い例（ネストが深い）**:
```javascript
function processUser(user) {
  if (user) {
    if (user.isActive) {
      if (user.hasPermission) {
        // 実際の処理
        return "処理成功";
      } else {
        return "権限がありません";
      }
    } else {
      return "ユーザーが非アクティブです";
    }
  } else {
    return "ユーザーが見つかりません";
  }
}
```

**良い例（ガード節を使用）**:
```javascript
function processUser(user) {
  // 異常系を先にチェックして早期リターン
  if (!user) {
    return "ユーザーが見つかりません";
  }

  if (!user.isActive) {
    return "ユーザーが非アクティブです";
  }

  if (!user.hasPermission) {
    return "権限がありません";
  }

  // 正常系の処理
  return "処理成功";
}
```

**メリット**:
- ネストが浅くなり読みやすい
- 異常系が先に書かれていて理解しやすい
- 変更に強い

---

## 短絡評価 (Short-circuit Evaluation)

**説明**: 論理演算子の特性を利用した省略記法。

**英語**: Short-circuit Evaluation

**AND (&&)**:
```javascript
// 左がfalseなら右は評価されない
let user = null;
let name = user && user.name;  // null（エラーにならない）

// 左がtrueなら右を返す
let isLoggedIn = true;
isLoggedIn && console.log("ログイン中");  // "ログイン中" が出力される
```

**OR (||)**:
```javascript
// 左がtrueなら右は評価されない
let username = input || "ゲスト";  // inputが空なら "ゲスト"

// デフォルト値の設定に便利
function greet(name) {
  name = name || "名無し";
  return "こんにちは、" + name;
}
```

**Nullish Coalescing (??)**:
```javascript
// null または undefined の時だけ右を返す
let count = 0;
let result1 = count || 10;   // 10 (0はfalsyなので)
let result2 = count ?? 10;   // 0 (0はnullでもundefinedでもないので)

let value = null ?? "デフォルト";  // "デフォルト"
```

---

## 再帰 (Recursion)

**説明**: 関数が自分自身を呼び出すこと。

**英語**: Recursion

**例**:
```javascript
// 階乗を計算
function factorial(n) {
  // ベースケース（再帰の終了条件）
  if (n <= 1) {
    return 1;
  }
  // 再帰呼び出し
  return n * factorial(n - 1);
}

factorial(5);  // 5 * 4 * 3 * 2 * 1 = 120

// フィボナッチ数列
function fibonacci(n) {
  if (n <= 1) {
    return n;
  }
  return fibonacci(n - 1) + fibonacci(n - 2);
}

// 配列の合計（再帰版）
function sum(arr) {
  if (arr.length === 0) {
    return 0;
  }
  return arr[0] + sum(arr.slice(1));
}
```

**注意点**:
- 必ず終了条件（ベースケース）が必要
- 深すぎる再帰はスタックオーバーフローの原因に
- シンプルなループで書ける場合はループの方が効率的なことが多い

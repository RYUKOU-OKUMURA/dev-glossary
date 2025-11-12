# 設計原則・ベストプラクティス

良いコードを書くための原則やベストプラクティスを学びます。

## DRY原則

**説明**: 同じコードを繰り返し書かないこと。

**英語**: DRY (Don't Repeat Yourself)

**悪い例**:
```javascript
// ❌ 重複したコード
function calculateTaxForProduct(price) {
  return price * 0.1;
}

function calculateTaxForService(price) {
  return price * 0.1;
}
```

**良い例**:
```javascript
// ✅ 共通化
function calculateTax(price) {
  return price * 0.1;
}
```

**メリット**:
- コードの重複が減る
- 修正が一箇所で済む
- バグが減る

---

## KISS原則

**説明**: シンプルに保つこと。複雑にしない。

**英語**: KISS (Keep It Simple, Stupid)

**悪い例**:
```python
# ❌ 過度に複雑
def is_even(n):
    return True if n % 2 == 0 else False if n % 2 != 0 else None
```

**良い例**:
```python
# ✅ シンプル
def is_even(n):
    return n % 2 == 0
```

**ポイント**:
- 必要最小限の実装
- わかりやすさを優先
- 賢すぎるコードは避ける

---

## YAGNI原則

**説明**: 今必要でない機能は実装しない。

**英語**: YAGNI (You Aren't Gonna Need It)

**悪い例**:
```python
# ❌ 将来使うかもしれない機能を実装
class User:
    def __init__(self, name):
        self.name = name
        self.premium = False        # まだ使わない
        self.points = 0             # まだ使わない
        self.badges = []            # まだ使わない
        self.friends = []           # まだ使わない
        self.notifications = []     # まだ使わない
```

**良い例**:
```python
# ✅ 今必要な機能だけ
class User:
    def __init__(self, name):
        self.name = name
```

**理由**:
- 将来の予測は難しい
- 不要なコードは保守コスト
- 必要になってから追加すればいい

---

## 関心の分離

**説明**: 異なる責任は異なる場所に分ける。

**英語**: Separation of Concerns

**悪い例**:
```javascript
// ❌ UIロジックとビジネスロジックが混在
function handleLogin() {
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  // バリデーション
  if (email.length === 0) {
    alert('メールアドレスを入力してください');
    return;
  }

  // API呼び出し
  fetch('/api/login', {
    method: 'POST',
    body: JSON.stringify({ email, password })
  });

  // UI更新
  document.getElementById('status').textContent = 'ログイン中...';
}
```

**良い例**:
```javascript
// ✅ 関心ごとに分離
// バリデーション
function validateEmail(email) {
  return email.length > 0;
}

// API
async function login(email, password) {
  return fetch('/api/login', {
    method: 'POST',
    body: JSON.stringify({ email, password })
  });
}

// UI制御
function handleLogin() {
  const email = getEmailInput();
  const password = getPasswordInput();

  if (!validateEmail(email)) {
    showError('メールアドレスを入力してください');
    return;
  }

  showLoading();
  login(email, password);
}
```

---

## 単一責任原則

**説明**: 1つのクラスや関数は1つの責任だけを持つ。

**英語**: SRP (Single Responsibility Principle)

**悪い例**:
```python
# ❌ 複数の責任
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email

    def save_to_database(self):
        # データベース保存
        pass

    def send_welcome_email(self):
        # メール送信
        pass

    def generate_report(self):
        # レポート生成
        pass
```

**良い例**:
```python
# ✅ 責任を分離
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email

class UserRepository:
    def save(self, user):
        # データベース保存
        pass

class EmailService:
    def send_welcome_email(self, user):
        # メール送信
        pass

class ReportGenerator:
    def generate_user_report(self, user):
        # レポート生成
        pass
```

---

## SOLID原則

**説明**: オブジェクト指向設計の5つの原則。

**英語**: SOLID

### S - Single Responsibility Principle (単一責任原則)
前述

### O - Open/Closed Principle (開放/閉鎖原則)

**説明**: 拡張に対して開いていて、修正に対して閉じている。

**例**:
```python
# ❌ 新しい形状を追加するたびに修正が必要
def calculate_area(shape):
    if shape.type == 'circle':
        return 3.14 * shape.radius ** 2
    elif shape.type == 'rectangle':
        return shape.width * shape.height
    # 新しい形状を追加するたびにここを修正...

# ✅ 新しい形状を追加しても既存コードは変更不要
class Shape:
    def area(self):
        raise NotImplementedError

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius ** 2

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

def calculate_area(shape):
    return shape.area()  # 変更不要
```

### L - Liskov Substitution Principle (リスコフの置換原則)

**説明**: 派生クラスは基底クラスと置き換え可能であるべき。

### I - Interface Segregation Principle (インターフェース分離原則)

**説明**: クライアントは使わないインターフェースに依存すべきでない。

### D - Dependency Inversion Principle (依存性逆転原則)

**説明**: 具象ではなく抽象に依存すべき。

---

## デメテルの法則

**説明**: オブジェクトは直接知っている相手とだけやり取りする。

**英語**: Law of Demeter

**悪い例**:
```javascript
// ❌ 「友達の友達」を知っている
user.getAddress().getCity().getName();
```

**良い例**:
```javascript
// ✅ 必要な情報を直接取得
user.getCityName();
```

---

## コンポジションオーバー継承

**説明**: 継承よりコンポジション（組み合わせ）を使う。

**英語**: Composition over Inheritance

**継承の例（避けるべきケース）**:
```python
# ❌ 継承の濫用
class Animal:
    def eat(self): pass

class FlyingAnimal(Animal):
    def fly(self): pass

class SwimmingAnimal(Animal):
    def swim(self): pass

# アヒルは飛んで泳ぐ... どう継承する？
class Duck(FlyingAnimal, SwimmingAnimal):  # 多重継承は複雑
    pass
```

**コンポジションの例**:
```python
# ✅ コンポジション
class FlyBehavior:
    def fly(self): pass

class SwimBehavior:
    def swim(self): pass

class Duck:
    def __init__(self):
        self.fly_behavior = FlyBehavior()
        self.swim_behavior = SwimBehavior()

    def fly(self):
        self.fly_behavior.fly()

    def swim(self):
        self.swim_behavior.swim()
```

---

## 早期リターン

**説明**: 条件に合わない場合は早めに return する。

**英語**: Early Return / Guard Clause

**悪い例**:
```javascript
// ❌ 深いネスト
function processUser(user) {
  if (user) {
    if (user.isActive) {
      if (user.email) {
        // 実際の処理
        sendEmail(user.email);
      }
    }
  }
}
```

**良い例**:
```javascript
// ✅ 早期リターンでフラットに
function processUser(user) {
  if (!user) return;
  if (!user.isActive) return;
  if (!user.email) return;

  // 実際の処理
  sendEmail(user.email);
}
```

---

## マジックナンバーの排除

**説明**: 意味不明な数値を定数化する。

**英語**: No Magic Numbers

**悪い例**:
```python
# ❌ マジックナンバー
if user.age >= 20:
    allow_alcohol()

if items.length > 100:
    show_pagination()
```

**良い例**:
```python
# ✅ 定数化
LEGAL_DRINKING_AGE = 20
MAX_ITEMS_PER_PAGE = 100

if user.age >= LEGAL_DRINKING_AGE:
    allow_alcohol()

if items.length > MAX_ITEMS_PER_PAGE:
    show_pagination()
```

---

## 命名規則

**説明**: わかりやすい名前をつける。

**英語**: Naming Conventions

**悪い例**:
```javascript
// ❌ 意味不明
const d = new Date();
const x = users.filter(u => u.a > 18);
function calc(n) { return n * 1.1; }
```

**良い例**:
```javascript
// ✅ わかりやすい
const currentDate = new Date();
const adultUsers = users.filter(user => user.age > 18);
function calculateWithTax(price) {
  return price * 1.1;
}
```

**ルール**:
- **変数**: 名詞（`userName`, `totalPrice`）
- **関数**: 動詞（`getUser`, `calculateTotal`）
- **Boolean**: is/has で始める（`isActive`, `hasPermission`）
- **定数**: 大文字（`MAX_SIZE`, `API_KEY`）

---

## コメントのベストプラクティス

**説明**: 「何を」ではなく「なぜ」を書く。

**悪い例**:
```javascript
// ❌ コードを読めばわかる
// カウンターを1増やす
counter++;
```

**良い例**:
```javascript
// ✅ 意図や理由を説明
// APIの制限により、リトライは3回まで
const MAX_RETRIES = 3;

// HACK: APIのバグ回避。null の代わりに空配列を返す
if (response.data === null) {
  response.data = [];
}
```

**原則**:
- コードで説明できることはコメント不要
- なぜその実装にしたのかを書く
- ハック、回避策、制約を書く

---

## 小さい関数

**説明**: 関数は短く、1つのことだけをする。

**英語**: Small Functions

**悪い例**:
```python
# ❌ 長すぎる関数（100行以上）
def process_order(order):
    # バリデーション（20行）
    # 在庫確認（30行）
    # 決済処理（30行）
    # メール送信（20行）
    pass
```

**良い例**:
```python
# ✅ 小さい関数に分割
def process_order(order):
    validate_order(order)
    check_inventory(order)
    process_payment(order)
    send_confirmation_email(order)

def validate_order(order):
    # 5〜10行
    pass

def check_inventory(order):
    # 5〜10行
    pass
```

**目安**:
- 1関数あたり10〜20行以内
- 1画面に収まる程度

---

## テスタブルなコード

**説明**: テストしやすいコードを書く。

**英語**: Testable Code

**悪い例**:
```javascript
// ❌ テストしにくい
function sendWelcomeEmail() {
  const user = getUserFromDatabase();  // 外部依存
  const template = readTemplateFromFile();  // 外部依存
  sendEmail(user.email, template);  // 外部依存
}
```

**良い例**:
```javascript
// ✅ 依存を注入してテスト可能に
function sendWelcomeEmail(user, template, emailService) {
  emailService.send(user.email, template);
}

// テスト
test('sendWelcomeEmail', () => {
  const mockUser = { email: 'test@example.com' };
  const mockTemplate = 'Welcome!';
  const mockEmailService = { send: jest.fn() };

  sendWelcomeEmail(mockUser, mockTemplate, mockEmailService);

  expect(mockEmailService.send).toHaveBeenCalledWith(
    'test@example.com',
    'Welcome!'
  );
});
```

---

## ボーイスカウトルール

**説明**: コードを触ったら、元よりも少しきれいにして帰る。

**英語**: Boy Scout Rule

**例**:
```javascript
// バグ修正の際に、ついでにリファクタリング

// Before
function calc(x,y){return x*y*1.1}

// After（バグ修正 + 整形）
function calculatePriceWithTax(price, quantity) {
  const TAX_RATE = 1.1;
  return price * quantity * TAX_RATE;
}
```

---

## フェイル・ファスト

**説明**: 問題があったらすぐにエラーを出す。

**英語**: Fail Fast

**悪い例**:
```python
# ❌ エラーを隠蔽
def divide(a, b):
    if b == 0:
        return 0  # エラーを隠している
    return a / b
```

**良い例**:
```python
# ✅ エラーをすぐに通知
def divide(a, b):
    if b == 0:
        raise ValueError("ゼロで割ることはできません")
    return a / b
```

---

## 防御的プログラミング

**説明**: 想定外の入力に備える。

**英語**: Defensive Programming

**例**:
```javascript
function getUser(id) {
  // 入力チェック
  if (typeof id !== 'number') {
    throw new TypeError('id must be a number');
  }

  if (id < 0) {
    throw new RangeError('id must be positive');
  }

  const user = database.findById(id);

  // 結果チェック
  if (!user) {
    throw new Error(`User ${id} not found`);
  }

  return user;
}
```

---

## イミュータビリティ

**説明**: データを変更しない。新しいデータを作る。

**英語**: Immutability

**悪い例**:
```javascript
// ❌ 元の配列を変更
const numbers = [1, 2, 3];
numbers.push(4);  // 破壊的
```

**良い例**:
```javascript
// ✅ 新しい配列を作成
const numbers = [1, 2, 3];
const newNumbers = [...numbers, 4];  // 非破壊的
```

**メリット**:
- バグが減る
- 予測しやすい
- 並行処理に強い

---

## 依存性の注入

**説明**: 依存するオブジェクトを外から渡す。

**英語**: Dependency Injection (DI)

**悪い例**:
```python
# ❌ クラス内で依存を作成
class UserService:
    def __init__(self):
        self.db = Database()  # 固定の依存
```

**良い例**:
```python
# ✅ 外から注入
class UserService:
    def __init__(self, database):
        self.db = database  # 注入された依存

# 使用
db = Database()
service = UserService(db)

# テスト時はモックを注入できる
mock_db = MockDatabase()
service = UserService(mock_db)
```

---

## 型の活用

**説明**: 型を使って間違いを防ぐ。

**英語**: Type Safety

**TypeScript の例**:
```typescript
// ❌ 型なし
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}

// ✅ 型あり
interface Item {
  name: string;
  price: number;
}

function calculateTotal(items: Item[]): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}
```

---

## まとめ

これらの原則を守ることで：
- **保守しやすい**: 変更が容易
- **読みやすい**: 理解しやすい
- **バグが少ない**: エラーが減る
- **テストしやすい**: 品質が上がる
- **チーム開発**: 協力しやすい

ただし、原則を盲信せず、状況に応じて柔軟に適用することが大切です。

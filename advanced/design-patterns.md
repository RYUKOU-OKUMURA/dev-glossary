# デザインパターン

よくある問題の設計パターンについて学びます。

## デザインパターンとは

**説明**: ソフトウェア設計でよく出てくる問題に対する再利用可能な解決策。

**英語**: Design Pattern

**メリット**:
- コードの再利用性
- 保守性の向上
- チーム内での共通言語

---

## アーキテクチャパターン

### MVC

**説明**: Model-View-Controllerの略。アプリケーションを3つの役割に分割。

**英語**: MVC (Model-View-Controller)

**構成**:
- **Model**: データとビジネスロジック
- **View**: 表示（UI）
- **Controller**: ユーザー入力の処理、ModelとViewの仲介

**例**:
```javascript
// Model
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  save() {
    // データベースに保存
  }
}

// View
class UserView {
  render(user) {
    return `<div>${user.name} (${user.email})</div>`;
  }
}

// Controller
class UserController {
  constructor(model, view) {
    this.model = model;
    this.view = view;
  }

  updateUser(name, email) {
    this.model.name = name;
    this.model.email = email;
    this.model.save();
    return this.view.render(this.model);
  }
}
```

---

### MVVM

**説明**: Model-View-ViewModelの略。ViewとModelを完全に分離。

**英語**: MVVM (Model-View-ViewModel)

**構成**:
- **Model**: データ
- **View**: 表示
- **ViewModel**: ViewとModelの橋渡し、データバインディング

**使用例**: React、Vue.js、Angular

---

### MVP

**説明**: Model-View-Presenterの略。MVCの変種。

**英語**: MVP (Model-View-Presenter)

**構成**:
- **Model**: データ
- **View**: 表示（受動的）
- **Presenter**: ビジネスロジック、Viewの制御

---

## 生成パターン (Creational Patterns)

### Singleton

**説明**: クラスのインスタンスを1つだけに制限する。

**英語**: Singleton Pattern

**例**:
```javascript
class Database {
  constructor() {
    if (Database.instance) {
      return Database.instance;
    }
    this.connection = this.connect();
    Database.instance = this;
  }

  connect() {
    console.log('データベース接続');
    return {};
  }

  static getInstance() {
    if (!Database.instance) {
      Database.instance = new Database();
    }
    return Database.instance;
  }
}

// 使用
const db1 = Database.getInstance();
const db2 = Database.getInstance();
console.log(db1 === db2);  // true
```

**用途**:
- データベース接続
- 設定管理
- ログ

---

### Factory

**説明**: オブジェクトの生成をカプセル化する。

**英語**: Factory Pattern

**例**:
```javascript
class Car {
  constructor(type) {
    this.type = type;
  }
}

class CarFactory {
  createCar(type) {
    switch (type) {
      case 'sedan':
        return new Car('セダン');
      case 'suv':
        return new Car('SUV');
      case 'truck':
        return new Car('トラック');
      default:
        throw new Error('不明な車種');
    }
  }
}

// 使用
const factory = new CarFactory();
const car1 = factory.createCar('sedan');
const car2 = factory.createCar('suv');
```

---

### Builder

**説明**: 複雑なオブジェクトを段階的に構築する。

**英語**: Builder Pattern

**例**:
```javascript
class QueryBuilder {
  constructor() {
    this.query = '';
  }

  select(fields) {
    this.query += `SELECT ${fields} `;
    return this;
  }

  from(table) {
    this.query += `FROM ${table} `;
    return this;
  }

  where(condition) {
    this.query += `WHERE ${condition} `;
    return this;
  }

  build() {
    return this.query;
  }
}

// 使用
const query = new QueryBuilder()
  .select('*')
  .from('users')
  .where('age > 20')
  .build();
```

---

## 構造パターン (Structural Patterns)

### Adapter

**説明**: 互換性のないインターフェースを変換する。

**英語**: Adapter Pattern

**例**:
```javascript
// 既存のクラス
class OldAPI {
  getData() {
    return { data: 'old format' };
  }
}

// アダプター
class APIAdapter {
  constructor(oldAPI) {
    this.oldAPI = oldAPI;
  }

  fetchData() {
    const oldData = this.oldAPI.getData();
    return {
      result: oldData.data,  // 新しい形式に変換
      status: 'success'
    };
  }
}

// 使用
const oldAPI = new OldAPI();
const adapter = new APIAdapter(oldAPI);
const data = adapter.fetchData();
```

---

### Decorator

**説明**: 既存のオブジェクトに動的に機能を追加する。

**英語**: Decorator Pattern

**例**:
```javascript
class Coffee {
  cost() {
    return 100;
  }
}

class MilkDecorator {
  constructor(coffee) {
    this.coffee = coffee;
  }

  cost() {
    return this.coffee.cost() + 50;
  }
}

class SugarDecorator {
  constructor(coffee) {
    this.coffee = coffee;
  }

  cost() {
    return this.coffee.cost() + 20;
  }
}

// 使用
let coffee = new Coffee();
coffee = new MilkDecorator(coffee);
coffee = new SugarDecorator(coffee);
console.log(coffee.cost());  // 170
```

---

### Proxy

**説明**: 別のオブジェクトへのアクセスを制御する。

**英語**: Proxy Pattern

**例**:
```javascript
class RealImage {
  constructor(filename) {
    this.filename = filename;
    this.loadFromDisk();
  }

  loadFromDisk() {
    console.log(`Loading ${this.filename}`);
  }

  display() {
    console.log(`Displaying ${this.filename}`);
  }
}

class ImageProxy {
  constructor(filename) {
    this.filename = filename;
    this.realImage = null;
  }

  display() {
    if (!this.realImage) {
      this.realImage = new RealImage(this.filename);
    }
    this.realImage.display();
  }
}

// 使用（遅延読み込み）
const image = new ImageProxy('photo.jpg');
// まだ読み込まれていない
image.display();  // ここで初めて読み込まれる
```

---

## 振る舞いパターン (Behavioral Patterns)

### Observer

**説明**: オブジェクトの状態変化を他のオブジェクトに通知する。

**英語**: Observer Pattern

**例**:
```javascript
class Subject {
  constructor() {
    this.observers = [];
  }

  subscribe(observer) {
    this.observers.push(observer);
  }

  unsubscribe(observer) {
    this.observers = this.observers.filter(obs => obs !== observer);
  }

  notify(data) {
    this.observers.forEach(observer => observer.update(data));
  }
}

class Observer {
  constructor(name) {
    this.name = name;
  }

  update(data) {
    console.log(`${this.name} received: ${data}`);
  }
}

// 使用
const subject = new Subject();
const obs1 = new Observer('Observer 1');
const obs2 = new Observer('Observer 2');

subject.subscribe(obs1);
subject.subscribe(obs2);
subject.notify('Hello!');  // 両方に通知
```

**用途**: イベントシステム、リアクティブプログラミング

---

### Strategy

**説明**: アルゴリズムを動的に切り替える。

**英語**: Strategy Pattern

**例**:
```javascript
// 戦略
class CreditCardPayment {
  pay(amount) {
    console.log(`クレジットカードで${amount}円支払い`);
  }
}

class PayPalPayment {
  pay(amount) {
    console.log(`PayPalで${amount}円支払い`);
  }
}

class CashPayment {
  pay(amount) {
    console.log(`現金で${amount}円支払い`);
  }
}

// コンテキスト
class ShoppingCart {
  constructor(paymentStrategy) {
    this.paymentStrategy = paymentStrategy;
  }

  setPaymentStrategy(strategy) {
    this.paymentStrategy = strategy;
  }

  checkout(amount) {
    this.paymentStrategy.pay(amount);
  }
}

// 使用
const cart = new ShoppingCart(new CreditCardPayment());
cart.checkout(1000);

cart.setPaymentStrategy(new PayPalPayment());
cart.checkout(2000);
```

---

### Command

**説明**: 操作をオブジェクトとしてカプセル化する。

**英語**: Command Pattern

**例**:
```javascript
// コマンド
class Light {
  on() {
    console.log('ライトをオン');
  }

  off() {
    console.log('ライトをオフ');
  }
}

class LightOnCommand {
  constructor(light) {
    this.light = light;
  }

  execute() {
    this.light.on();
  }

  undo() {
    this.light.off();
  }
}

class LightOffCommand {
  constructor(light) {
    this.light = light;
  }

  execute() {
    this.light.off();
  }

  undo() {
    this.light.on();
  }
}

// リモコン
class RemoteControl {
  constructor() {
    this.history = [];
  }

  execute(command) {
    command.execute();
    this.history.push(command);
  }

  undo() {
    const command = this.history.pop();
    if (command) {
      command.undo();
    }
  }
}

// 使用
const light = new Light();
const remote = new RemoteControl();

remote.execute(new LightOnCommand(light));
remote.execute(new LightOffCommand(light));
remote.undo();  // ライトをオン（undo）
```

---

### Template Method

**説明**: アルゴリズムの骨組みを定義し、一部を子クラスで実装させる。

**英語**: Template Method Pattern

**例**:
```javascript
class DataProcessor {
  process() {
    this.readData();
    this.processData();
    this.saveData();
  }

  readData() {
    throw new Error('readData must be implemented');
  }

  processData() {
    throw new Error('processData must be implemented');
  }

  saveData() {
    console.log('データを保存');
  }
}

class CSVProcessor extends DataProcessor {
  readData() {
    console.log('CSVファイルを読み込み');
  }

  processData() {
    console.log('CSVデータを処理');
  }
}

class JSONProcessor extends DataProcessor {
  readData() {
    console.log('JSONファイルを読み込み');
  }

  processData() {
    console.log('JSONデータを処理');
  }
}

// 使用
const csvProcessor = new CSVProcessor();
csvProcessor.process();
```

---

## SOLID原則

**説明**: オブジェクト指向設計の5つの原則。

**英語**: SOLID Principles

### S - 単一責任の原則 (SRP)
**Single Responsibility Principle**

クラスは1つの責任のみを持つべき

```javascript
// 悪い例
class User {
  save() { /* データベースに保存 */ }
  sendEmail() { /* メール送信 */ }
}

// 良い例
class User {
  save() { /* データベースに保存 */ }
}

class EmailService {
  send(user) { /* メール送信 */ }
}
```

### O - 開放閉鎖の原則 (OCP)
**Open/Closed Principle**

拡張に対して開いていて、修正に対して閉じている

```javascript
// Strategy パターンで実現
class PaymentProcessor {
  process(strategy, amount) {
    strategy.pay(amount);
  }
}

// 新しい支払い方法を追加しても既存コードを変更しない
```

### L - リスコフの置換原則 (LSP)
**Liskov Substitution Principle**

子クラスは親クラスと置き換え可能であるべき

### I - インターフェース分離の原則 (ISP)
**Interface Segregation Principle**

不要なインターフェースを実装させない

### D - 依存性逆転の原則 (DIP)
**Dependency Inversion Principle**

具象ではなく抽象に依存する

```javascript
// 悪い例
class Database {
  connect() { /* MySQL接続 */ }
}

class UserService {
  constructor() {
    this.db = new Database();  // 具象に依存
  }
}

// 良い例
class UserService {
  constructor(database) {
    this.db = database;  // 抽象（インターフェース）に依存
  }
}
```

---

## DRY原則

**説明**: Don't Repeat Yourself。コードの重複を避ける。

**英語**: DRY (Don't Repeat Yourself)

**例**:
```javascript
// 悪い例
function calculateAreaRect(width, height) {
  return width * height;
}

function calculateAreaSquare(side) {
  return side * side;
}

// 良い例
function calculateArea(width, height = width) {
  return width * height;
}
```

---

## KISS原則

**説明**: Keep It Simple, Stupid。シンプルに保つ。

**英語**: KISS

---

## YAGNI原則

**説明**: You Aren't Gonna Need It。必要になるまで実装しない。

**英語**: YAGNI

---

## 関心の分離 (SoC)

**説明**: 異なる関心事を異なるモジュールに分離する。

**英語**: Separation of Concerns

**例**:
- データアクセス層
- ビジネスロジック層
- プレゼンテーション層

---

## 依存性注入 (DI)

**説明**: 依存関係を外部から注入する。

**英語**: Dependency Injection

**例**:
```javascript
// DI なし
class UserService {
  constructor() {
    this.db = new Database();  // 密結合
  }
}

// DI あり
class UserService {
  constructor(database) {
    this.db = database;  // 疎結合
  }
}

// 使用
const db = new Database();
const service = new UserService(db);
```

**メリット**:
- テストしやすい
- 柔軟性が高い
- 疎結合

---

## パターンの選び方

**オブジェクト生成**:
- 1つだけ必要 → Singleton
- 複雑な生成 → Builder
- 種類で分岐 → Factory

**構造の改善**:
- インターフェース変換 → Adapter
- 機能追加 → Decorator
- アクセス制御 → Proxy

**振る舞いの設計**:
- 通知が必要 → Observer
- アルゴリズム切り替え → Strategy
- 操作の履歴 → Command

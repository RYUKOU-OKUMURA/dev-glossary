# テスト (Testing)

コードの品質を保証する方法について学びます。

## テストとは

**説明**: コードが正しく動作するか確認すること。

**英語**: Testing

**目的**:
- バグの早期発見
- リファクタリングの安全性
- ドキュメント代わり
- コードの品質向上

---

## テストの種類

### ユニットテスト
**説明**: 最小単位（関数、メソッド）をテストする。

**英語**: Unit Test

**例**:
```javascript
// テスト対象
function add(a, b) {
  return a + b;
}

// テスト（Jest）
test('add function adds two numbers', () => {
  expect(add(2, 3)).toBe(5);
  expect(add(-1, 1)).toBe(0);
  expect(add(0, 0)).toBe(0);
});
```

### 統合テスト
**説明**: 複数のモジュールが連携して動作するかテストする。

**英語**: Integration Test

**例**:
```javascript
test('user can create and fetch a post', async () => {
  const user = await createUser({ name: 'Test' });
  const post = await createPost({ userId: user.id, title: 'Hello' });
  const fetched = await getPost(post.id);

  expect(fetched.title).toBe('Hello');
});
```

### E2Eテスト
**説明**: ユーザーの視点で全体の流れをテストする。

**英語**: End-to-End Test

**例** (Cypress):
```javascript
describe('Login flow', () => {
  it('allows user to login', () => {
    cy.visit('/login');
    cy.get('#email').type('user@example.com');
    cy.get('#password').type('password123');
    cy.get('#submit').click();
    cy.url().should('include', '/dashboard');
  });
});
```

---

## テストフレームワーク

### Jest (JavaScript)

**説明**: Meta製のテストフレームワーク。

**例**:
```javascript
// sum.js
function sum(a, b) {
  return a + b;
}
module.exports = sum;

// sum.test.js
const sum = require('./sum');

describe('sum function', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(sum(1, 2)).toBe(3);
  });

  test('adds negative numbers', () => {
    expect(sum(-1, -2)).toBe(-3);
  });
});
```

**実行**:
```bash
npm test
```

---

### Mocha (JavaScript)

**説明**: 柔軟なテストフレームワーク。

**例**:
```javascript
const assert = require('assert');
const sum = require('./sum');

describe('sum function', function() {
  it('should add two numbers', function() {
    assert.equal(sum(1, 2), 3);
  });
});
```

---

### pytest (Python)

**説明**: Pythonのテストフレームワーク。

**例**:
```python
# sum.py
def sum(a, b):
    return a + b

# test_sum.py
def test_sum():
    assert sum(1, 2) == 3
    assert sum(-1, 1) == 0
```

**実行**:
```bash
pytest
```

---

## アサーション (Assertion)

**説明**: 期待値と実際の値を比較する。

**英語**: Assertion

**主なアサーション** (Jest):
```javascript
// 等価性
expect(value).toBe(3);              // ===
expect(value).toEqual({ a: 1 });    // 深い比較

// 真偽値
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();

// 数値
expect(value).toBeGreaterThan(3);
expect(value).toBeLessThan(5);
expect(value).toBeCloseTo(0.3);    // 浮動小数点

// 文字列
expect(str).toMatch(/pattern/);
expect(str).toContain('substring');

// 配列
expect(arr).toContain(item);
expect(arr).toHaveLength(3);

// 例外
expect(() => {
  throw new Error('error');
}).toThrow('error');
```

---

## モック (Mock)

**説明**: テスト対象の依存関係を偽物に置き換える。

**英語**: Mock

**例**:
```javascript
// モジュールをモック
jest.mock('./api');
const api = require('./api');

test('fetches user data', async () => {
  // モックの動作を定義
  api.fetchUser.mockResolvedValue({
    id: 1,
    name: 'Test User'
  });

  const user = await api.fetchUser(1);

  expect(user.name).toBe('Test User');
  expect(api.fetchUser).toHaveBeenCalledWith(1);
});

// 関数をモック
const mockFn = jest.fn();
mockFn.mockReturnValue(42);

expect(mockFn()).toBe(42);
expect(mockFn).toHaveBeenCalled();
```

---

## スパイ (Spy)

**説明**: 関数の呼び出しを記録する。

**英語**: Spy

**例**:
```javascript
const obj = {
  method: (x) => x * 2
};

const spy = jest.spyOn(obj, 'method');

obj.method(5);

expect(spy).toHaveBeenCalledWith(5);
expect(spy).toHaveBeenCalledTimes(1);

spy.mockRestore();  // 元に戻す
```

---

## スタブ (Stub)

**説明**: 特定の値を返すダミーの実装。

**英語**: Stub

**例**:
```javascript
const getUserName = jest.fn().mockReturnValue('John');

expect(getUserName()).toBe('John');
```

---

## テストカバレッジ

**説明**: テストがコードのどれだけをカバーしているか。

**英語**: Test Coverage

**種類**:
- **行カバレッジ**: 実行された行の割合
- **関数カバレッジ**: 実行された関数の割合
- **分岐カバレッジ**: 条件分岐のカバー率

**測定** (Jest):
```bash
npm test -- --coverage
```

**出力例**:
```
File      | % Stmts | % Branch | % Funcs | % Lines |
----------|---------|----------|---------|---------|
sum.js    |     100 |      100 |     100 |     100 |
```

---

## TDD (テスト駆動開発)

**説明**: テストを先に書いてからコードを実装する開発手法。

**英語**: TDD (Test-Driven Development)

**手順**:
1. **Red**: 失敗するテストを書く
2. **Green**: テストが通る最小限のコードを書く
3. **Refactor**: コードをリファクタリング

**例**:
```javascript
// 1. Red: テストを書く（まだ実装なし）
test('adds two numbers', () => {
  expect(add(2, 3)).toBe(5);
});

// 2. Green: 実装
function add(a, b) {
  return a + b;
}

// 3. Refactor: リファクタリング
function add(a, b) {
  // より良い実装に改善
  return Number(a) + Number(b);
}
```

---

## BDD (振る舞い駆動開発)

**説明**: ユーザーの振る舞いに焦点を当てた開発手法。

**英語**: BDD (Behavior-Driven Development)

**例**:
```javascript
describe('User authentication', () => {
  describe('when user provides valid credentials', () => {
    it('should log in successfully', () => {
      // テスト
    });
  });

  describe('when user provides invalid credentials', () => {
    it('should show error message', () => {
      // テスト
    });
  });
});
```

---

## テストダブル

**説明**: テスト用の代替オブジェクトの総称。

**英語**: Test Double

**種類**:
- **Dummy**: 渡すだけで使わない
- **Stub**: 決まった値を返す
- **Spy**: 呼び出しを記録
- **Mock**: 期待を検証
- **Fake**: 簡易実装

---

## AAA パターン

**説明**: テストの構造化パターン。

**英語**: AAA (Arrange, Act, Assert)

**例**:
```javascript
test('user can update their name', () => {
  // Arrange: 準備
  const user = new User('John');

  // Act: 実行
  user.setName('Jane');

  // Assert: 検証
  expect(user.name).toBe('Jane');
});
```

---

## セットアップとティアダウン

**説明**: テストの前後処理。

**英語**: Setup and Teardown

**例** (Jest):
```javascript
describe('Database tests', () => {
  let db;

  // 各テストの前に実行
  beforeEach(() => {
    db = new Database();
    db.connect();
  });

  // 各テストの後に実行
  afterEach(() => {
    db.disconnect();
  });

  // 最初に1回だけ実行
  beforeAll(() => {
    console.log('Starting tests');
  });

  // 最後に1回だけ実行
  afterAll(() => {
    console.log('Tests completed');
  });

  test('can insert data', () => {
    db.insert({ name: 'Test' });
    expect(db.count()).toBe(1);
  });
});
```

---

## スナップショットテスト

**説明**: 出力を保存して、変更を検出する。

**英語**: Snapshot Testing

**例** (Jest):
```javascript
test('renders component correctly', () => {
  const component = render(<Button>Click me</Button>);
  expect(component).toMatchSnapshot();
});
```

**初回実行**: スナップショットを保存
**以降**: スナップショットと比較

---

## 非同期テスト

**説明**: 非同期コードをテストする。

**例** (Jest):
```javascript
// Promiseを返す
test('fetches data', () => {
  return fetchData().then(data => {
    expect(data).toBe('result');
  });
});

// async/await
test('fetches data', async () => {
  const data = await fetchData();
  expect(data).toBe('result');
});

// コールバック
test('callback test', (done) => {
  fetchData((data) => {
    expect(data).toBe('result');
    done();
  });
});
```

---

## パラメータ化テスト

**説明**: 複数のテストケースを効率的に実行する。

**英語**: Parameterized Test

**例** (Jest):
```javascript
test.each([
  [1, 1, 2],
  [2, 3, 5],
  [10, -5, 5],
])('adds %i + %i to equal %i', (a, b, expected) => {
  expect(add(a, b)).toBe(expected);
});
```

---

## テストピラミッド

**説明**: 各種テストの理想的なバランス。

**英語**: Test Pyramid

```
     /\
    /E2E\     少ない（遅い、脆い）
   /______\
  /統合テスト\   中程度
 /__________\
/ユニットテスト\  多い（速い、安定）
/____________\
```

**推奨比率**: ユニット:統合:E2E = 70:20:10

---

## CI/CD でのテスト

**説明**: 自動化されたテスト実行。

**GitHub Actions 例**:
```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm test
```

---

## テストのベストプラクティス

1. **1つのテストで1つのことをテスト**
```javascript
// 悪い例
test('user functions', () => {
  expect(createUser()).toBeDefined();
  expect(deleteUser()).toBeTruthy();
  expect(updateUser()).toBe('success');
});

// 良い例
test('can create user', () => {
  expect(createUser()).toBeDefined();
});

test('can delete user', () => {
  expect(deleteUser()).toBeTruthy();
});
```

2. **テスト名は明確に**
```javascript
// 悪い例
test('test1', () => { });

// 良い例
test('returns 404 when user not found', () => { });
```

3. **独立したテスト**
```javascript
// テスト間で状態を共有しない
// beforeEach で毎回初期化
```

4. **テストは速く**
```javascript
// 重い処理はモック化
// 不要な待機を避ける
```

5. **失敗時のメッセージを分かりやすく**
```javascript
expect(user.age).toBe(25);  // 失敗時: Expected: 25, Received: 24
```

---

## アンチパターン

**避けるべきこと**:
- テストのテスト
- 実装の詳細をテスト
- テストの重複
- 壊れやすいテスト
- 遅いテスト

---

## テストツール

### JavaScript
- **Jest**: オールインワン
- **Mocha + Chai**: 柔軟
- **Vitest**: Vite用、高速
- **Cypress**: E2E
- **Playwright**: E2E

### Python
- **pytest**: 標準的
- **unittest**: 組み込み

### その他
- **JUnit**: Java
- **RSpec**: Ruby
- **PHPUnit**: PHP

---

## テストの優先順位

1. **重要な機能**: 決済、認証など
2. **よく壊れる部分**: バグが多い箇所
3. **複雑なロジック**: 条件分岐が多い
4. **公開API**: 外部に公開している部分

---

## よく使うパターン

### Given-When-Then
```javascript
test('user can withdraw money', () => {
  // Given: 口座に1000円ある
  const account = new Account(1000);

  // When: 500円引き出す
  account.withdraw(500);

  // Then: 残高は500円
  expect(account.balance).toBe(500);
});
```

### データビルダー
```javascript
// テストデータを簡単に作成
function buildUser(overrides = {}) {
  return {
    id: 1,
    name: 'Test User',
    email: 'test@example.com',
    ...overrides
  };
}

test('user email validation', () => {
  const user = buildUser({ email: 'invalid' });
  expect(validateUser(user)).toBe(false);
});
```

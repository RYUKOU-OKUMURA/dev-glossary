# 開発スラング・略語

開発現場で頻繁に使われるスラングや略語を学びます。

## コードレビューでの略語

### LGTM

**説明**: コードレビューで「承認します」の意味。

**英語**: LGTM (Looks Good To Me)

**使い方**:
```
レビュアー: 「LGTM!」
→ このコードで問題ない、マージしてOK
```

---

### nit / nits

**説明**: 小さな指摘や細かい改善提案。

**英語**: nit (nitpick の略)

**使い方**:
```
レビュアー: 「nit: 変数名を userId にした方がわかりやすいかも」
→ 重要ではないが、できれば直してほしい
```

---

### PTAL

**説明**: 「レビューお願いします」の意味。

**英語**: PTAL (Please Take A Look)

**使い方**:
```
PR作成者: 「PTAL @reviewer」
→ レビューをお願いします
```

---

### IMO / IMHO

**説明**: 「私の意見では」の意味。

**英語**:
- IMO (In My Opinion)
- IMHO (In My Humble Opinion)

**使い方**:
```
「IMO、この関数は分割した方がいいと思います」
→ あくまで私の意見ですが
```

---

### IIRC

**説明**: 「確か〜だったと思う」の意味。

**英語**: IIRC (If I Recall Correctly / If I Remember Correctly)

**使い方**:
```
「IIRC、この問題は前回のリリースで修正されたはず」
→ 記憶が正しければ
```

---

### AFAIK

**説明**: 「私の知る限りでは」の意味。

**英語**: AFAIK (As Far As I Know)

**使い方**:
```
「AFAIK、このAPIは非推奨になっています」
→ 私が知っている範囲では
```

---

### TL;DR

**説明**: 「要約すると」の意味。長い文章の前につける。

**英語**: TL;DR (Too Long; Didn't Read)

**使い方**:
```
TL;DR: 新しいキャッシュ機構を導入して、レスポンス時間を50%改善しました。

詳細:
[長い説明...]
```

---

## タスク管理の略語

### WIP

**説明**: 作業中のタスクやPR。

**英語**: WIP (Work In Progress)

**使い方**:
```
PRタイトル: 「[WIP] ログイン機能の実装」
→ まだ完成していない、レビュー不要

または

コミット: 「WIP: とりあえず動く実装」
```

---

### TODO

**説明**: 後でやるべきこと。コード内にコメントで残す。

**英語**: TODO (To Do)

**使い方**:
```javascript
// TODO: エラーハンドリングを追加
function fetchUser(id) {
  return fetch(`/api/users/${id}`);
}
```

---

### FIXME

**説明**: バグや問題があり、修正が必要な箇所。

**英語**: FIXME

**使い方**:
```python
# FIXME: この処理は O(n²) で遅い
for item in list1:
    for item2 in list2:
        compare(item, item2)
```

---

### HACK

**説明**: 一時的な対処や回避策。きれいでない実装。

**英語**: HACK

**使い方**:
```javascript
// HACK: APIの仕様バグの回避策。将来的には削除予定
if (response.data === null) {
  response.data = [];
}
```

---

### NOTE / NB

**説明**: 重要な注意事項。

**英語**:
- NOTE
- NB (Nota Bene / Note Well)

**使い方**:
```python
# NOTE: このフィールドはnullになることがある
user_email = data.get('email')
```

---

## 設計・アーキテクチャのスラング

### 技術的負債

**説明**: 短期的には動くが、長期的には保守が困難になるコード。

**英語**: Technical Debt

**例**:
```
「この部分は技術的負債が溜まってるから、リファクタリングが必要」
```

**発生原因**:
- 締め切り優先で急いで実装
- 設計が不十分
- 古い技術の使用
- テストがない

---

### ボイラープレート

**説明**: 何度も書く必要がある定型的なコード。

**英語**: Boilerplate

**例**:
```javascript
// Reactのボイラープレート
import React from 'react';

function Component() {
  return <div>Hello</div>;
}

export default Component;
```

---

### マジックナンバー / マジック文字列

**説明**: 意味が不明な数値や文字列を直接書くこと。

**英語**: Magic Number / Magic String

**悪い例**:
```python
# マジックナンバー
if user.age >= 20:
    allow_access()

# 良い例
LEGAL_AGE = 20
if user.age >= LEGAL_age:
    allow_access()
```

---

### ハードコード

**説明**: 設定値などを直接コードに書き込むこと。

**英語**: Hardcode

**悪い例**:
```python
# ハードコード
api_key = "sk-1234567890abcdef"  # ❌

# 良い例
api_key = os.environ.get("API_KEY")  # ✅
```

---

### スパゲッティコード

**説明**: 構造が複雑で読みにくいコード。

**英語**: Spaghetti Code

**例**:
```javascript
// スパゲッティコード
function process(data) {
  if (data) {
    if (data.status === 'active') {
      if (data.user) {
        if (data.user.premium) {
          // 深くネストした処理...
        }
      }
    }
  }
}
```

---

### Over-engineering

**説明**: 必要以上に複雑な設計をすること。

**英語**: Over-engineering

**例**:
```
「この機能、シンプルでいいのに over-engineered じゃない？」
```

---

### Bikeshedding

**説明**: 重要でない細部に時間をかけすぎること。

**英語**: Bikeshedding

**由来**: 原子力発電所の設計会議で、重要な原子炉の議論よりも自転車置き場の色の議論に時間をかけてしまうこと。

**例**:
```
「変数名の議論に1時間もかけるのは bikeshedding だよ」
```

---

## バグ・デバッグのスラング

### バグ / Bug

**説明**: プログラムの誤り。

**英語**: Bug

**使い方**:
```
「ログイン機能にバグがあります」
「バグを修正しました」
```

---

### デバッグ / Debugging

**説明**: バグを見つけて修正すること。

**英語**: Debugging

---

### エッジケース

**説明**: 通常とは異なる特殊な状況。

**英語**: Edge Case

**例**:
```javascript
// エッジケース: 配列が空の場合
if (array.length === 0) {
  return null;
}

// エッジケース: 負の数が入力された場合
if (number < 0) {
  throw new Error('Negative number not allowed');
}
```

---

### コーナーケース

**説明**: 複数の条件が重なった極端な状況。

**英語**: Corner Case

**例**:
```
「ユーザーが登録直後にアカウント削除を試みる
コーナーケースでバグが見つかった」
```

---

### Heisenbug

**説明**: デバッグしようとすると消えるバグ。

**英語**: Heisenbug

**由来**: 量子力学のハイゼンベルグの不確定性原理から。

**例**:
```
「このバグ、デバッガで実行すると再現しないんだよね...
Heisenbug かも」
```

---

### Rubber Duck Debugging

**説明**: ゴムのアヒルに説明することでバグを見つける方法。

**英語**: Rubber Duck Debugging

**使い方**:
```
問題を誰か（または物）に説明している途中で、
自分で答えに気づくことがある。
```

---

## パフォーマンスのスラング

### ボトルネック

**説明**: システムの性能を制限している部分。

**英語**: Bottleneck

**例**:
```
「データベースへのクエリがボトルネックになってる」
```

---

### 早すぎる最適化

**説明**: まだ必要ないのに最適化すること。

**英語**: Premature Optimization

**有名な言葉**:
```
"Premature optimization is the root of all evil"
（早すぎる最適化は諸悪の根源）
- Donald Knuth
```

---

## テストのスラング

### モック

**説明**: テスト用の偽物のオブジェクト。

**英語**: Mock

**例**:
```python
# APIをモック化
mock_api = Mock()
mock_api.get_user.return_value = {'name': 'Test User'}
```

---

### スタブ

**説明**: 固定値を返すダミーの実装。

**英語**: Stub

---

### カバレッジ

**説明**: テストがコードのどれだけをカバーしているかの割合。

**英語**: Code Coverage

**例**:
```
「テストカバレッジを80%以上に保ちましょう」
```

---

### Happy Path

**説明**: エラーが発生しない正常系のテストケース。

**英語**: Happy Path

**例**:
```python
# Happy Path のテスト
def test_login_success():
    user = login('user@example.com', 'correct_password')
    assert user is not None
```

---

### Sad Path

**説明**: エラーが発生する異常系のテストケース。

**英語**: Sad Path

**例**:
```python
# Sad Path のテスト
def test_login_failure():
    user = login('user@example.com', 'wrong_password')
    assert user is None
```

---

## デプロイ・運用のスラング

### 本番 / Production

**説明**: ユーザーが実際に使う環境。

**英語**: Production / Prod

**例**:
```
「本番環境にデプロイしました」
「Prodにバグがあります！」
```

---

### ステージング / Staging

**説明**: 本番前の確認用環境。

**英語**: Staging

---

### ホットフィックス

**説明**: 本番環境の緊急バグ修正。

**英語**: Hotfix

**例**:
```
「重大なバグが見つかったので、hotfix を作ります」
```

---

### ロールバック

**説明**: 前のバージョンに戻すこと。

**英語**: Rollback

**例**:
```
「デプロイ後にバグが見つかったので rollback しました」
```

---

### ダウンタイム

**説明**: サービスが停止している時間。

**英語**: Downtime

---

### アップタイム

**説明**: サービスが稼働している時間の割合。

**英語**: Uptime

**例**:
```
「99.9% uptime を目標にしています」
```

---

## その他のスラング

### Dogfooding

**説明**: 自社製品を自分たちで使うこと。

**英語**: Dogfooding (Eating your own dog food)

**例**:
```
「新機能を社内で dogfooding してから
リリースしましょう」
```

---

### Yak Shaving

**説明**: 本来の目的とは関係ない作業に時間を費やすこと。

**英語**: Yak Shaving

**例**:
```
「バグ修正しようとしたら、開発環境の設定を直す必要があって、
そのためにDockerを学ぶ必要が出てきた... yak shaving だ」
```

---

### Bikeshedding

（前述と同じ）

---

### リファクタリング

**説明**: 動作を変えずにコードの内部構造を改善すること。

**英語**: Refactoring

**例**:
```
「このコードは読みにくいので、リファクタリングします」
```

---

### Code Smell

**説明**: バグではないが、問題がありそうなコードの兆候。

**英語**: Code Smell

**例**:
- 長すぎる関数
- 重複したコード
- 多すぎる引数
- 神オブジェクト（God Object）

---

### 神オブジェクト

**説明**: 何でもできる巨大なクラス。

**英語**: God Object

**例**:
```python
# 神オブジェクト（避けるべき）
class User:
    def login(self): ...
    def logout(self): ...
    def send_email(self): ...
    def process_payment(self): ...
    def generate_report(self): ...
    def backup_database(self): ...
    # ... 何でもできる
```

---

### レガシーコード

**説明**: 古くて保守が難しいコード。

**英語**: Legacy Code

**例**:
```
「このプロジェクトはレガシーコードだらけで、
触るのが怖い...」
```

---

### Breaking Change

**説明**: 既存のコードを壊す変更。

**英語**: Breaking Change

**例**:
```
「v2.0 では API の仕様を変更します（breaking change）」
```

---

### Deprecated

**説明**: 非推奨。将来削除される予定の機能。

**英語**: Deprecated

**例**:
```python
# 非推奨の関数
@deprecated
def old_function():
    """この関数は deprecated です。new_function() を使ってください"""
    pass
```

---

### Shim / Polyfill

**説明**: 古いブラウザで新しい機能を使えるようにするコード。

**英語**: Shim / Polyfill

---

### マージ地獄

**説明**: コンフリクトが多すぎてマージが困難な状況。

**英語**: Merge Hell

**原因**:
- 長期間ブランチを分けたまま
- 複数人が同じファイルを編集
- 大規模なリファクタリング

---

### サイロ化

**説明**: チームや部署が孤立して情報共有がない状態。

**英語**: Silos

**例**:
```
「フロントエンドチームとバックエンドチームがサイロ化してる」
```

---

### バス係数

**説明**: 何人がバスに轢かれたらプロジェクトが止まるか。

**英語**: Bus Factor

**例**:
```
「この機能は田中さんしか知らない...
バス係数が1だ。ドキュメント化しよう」
```

---

## チャット・コミュニケーション

### ACK

**説明**: 了解、確認しました。

**英語**: ACK (Acknowledgement)

---

### FYI

**説明**: 参考までに。

**英語**: FYI (For Your Information)

**使い方**:
```
「FYI: 本番環境のメンテナンスを明日実施します」
```

---

### ETA

**説明**: 完了予定時刻。

**英語**: ETA (Estimated Time of Arrival)

**使い方**:
```
「このタスクのETAは？」
「明日の午後には完了予定です」
```

---

### EOD / EOB

**説明**: 今日中、営業日終了まで。

**英語**:
- EOD (End Of Day)
- EOB (End Of Business)

**使い方**:
```
「EOD までにレビューお願いします」
```

---

### ASAP

**説明**: できるだけ早く。

**英語**: ASAP (As Soon As Possible)

**使い方**:
```
「ASAP で修正お願いします」
```

---

### Ping

**説明**: 呼びかけ、確認。

**英語**: Ping

**使い方**:
```
「@user ping - レビューの進捗どうですか？」
```

---

### SGTM

**説明**: 「いいと思います」の意味。

**英語**: SGTM (Sounds Good To Me)

**使い方**:
```
「この設計で進めましょう」
「SGTM!」
```

---

### +1

**説明**: 同意、賛成。

**使い方**:
```
「この提案に賛成です」
「+1」
```

---

## 時間・スケジュール

### タイムボックス

**説明**: 作業に時間制限を設ける。

**英語**: Timebox

**例**:
```
「このタスクは1時間でタイムボックス化して、
終わらなかったら別の方法を考えよう」
```

---

### スパイクタスク

**説明**: 技術調査や検証のためのタスク。

**英語**: Spike (Task)

**例**:
```
「まずは新しいライブラリのスパイクタスクをやります」
```

---

## まとめ

これらのスラングや略語を理解することで：
- チームとのコミュニケーションがスムーズになる
- PRやIssueの内容が理解しやすくなる
- 技術ブログやドキュメントが読みやすくなる
- プロフェッショナルな印象を与えられる

ただし、使いすぎには注意！特に初心者がいる場合は、
わかりやすい言葉で説明することも大切です。

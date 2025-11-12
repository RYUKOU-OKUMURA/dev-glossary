# エディタ/IDE

コードを書くためのツールについて学びます。

## エディタとは

**説明**: テキストファイルを編集するソフトウェア。プログラミングに特化した機能を持つ。

**英語**: Text Editor

---

## IDE

**説明**: コーディング、デバッグ、ビルドなどを統合した開発環境。

**英語**: IDE (Integrated Development Environment)

**特徴**:
- コード補完
- デバッガー
- ビルドツール統合
- Git統合

**エディタとの違い**:
- **エディタ**: 軽量、カスタマイズ性が高い
- **IDE**: 重厚、最初から多機能

---

## Visual Studio Code (VSCode)

**説明**: Microsoft製の人気テキストエディタ。

**英語**: Visual Studio Code

**特徴**:
- 無料
- 軽量で高速
- 豊富な拡張機能
- Git統合
- デバッガー内蔵

**主要な機能**:

### コマンドパレット
```
Ctrl+Shift+P (Mac: Cmd+Shift+P)
すべての機能にアクセス
```

### クイックオープン
```
Ctrl+P (Mac: Cmd+P)
ファイルを素早く開く
```

### マルチカーソル
```
Alt+クリック (Mac: Option+クリック)
複数箇所を同時編集
```

### 人気の拡張機能
- **Prettier**: コードフォーマッター
- **ESLint**: JavaScript Linter
- **GitLens**: Git強化
- **Live Server**: ローカルサーバー
- **Remote - SSH**: リモート開発

**設定例** (settings.json):
```json
{
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay"
}
```

---

## Vim

**説明**: ターミナルで動作する高機能エディタ。

**英語**: Vim (Vi IMproved)

**特徴**:
- キーボードだけで操作
- 高速
- サーバーでも使える
- カスタマイズ性が高い

**モード**:
- **ノーマルモード**: カーソル移動
- **挿入モード**: 文字入力
- **ビジュアルモード**: 選択
- **コマンドモード**: コマンド実行

**基本操作**:
```vim
# 挿入モードに入る
i  -- カーソル位置から
a  -- カーソルの次から
o  -- 新しい行

# ノーマルモードに戻る
Esc

# 保存と終了
:w   -- 保存
:q   -- 終了
:wq  -- 保存して終了
:q!  -- 保存せず終了

# カーソル移動
h  -- 左
j  -- 下
k  -- 上
l  -- 右

# 便利な移動
gg -- ファイルの先頭
G  -- ファイルの末尾
0  -- 行頭
$  -- 行末

# 削除
dd -- 行削除
dw -- 単語削除
x  -- 1文字削除

# コピー&ペースト
yy -- 行コピー
p  -- ペースト

# 検索
/検索語  -- 検索
n      -- 次の検索結果
N      -- 前の検索結果
```

---

## Emacs

**説明**: 拡張性の高い強力なエディタ。

**英語**: Emacs

**特徴**:
- カスタマイズ性が非常に高い
- Lisp で拡張できる
- エディタ以上の機能

---

## JetBrains IDE

**説明**: JetBrains社の統合開発環境シリーズ。

**主な製品**:
- **IntelliJ IDEA**: Java
- **PyCharm**: Python
- **WebStorm**: JavaScript
- **PhpStorm**: PHP

**特徴**:
- 強力なコード補完
- リファクタリング支援
- 統合デバッガー
- 有料（Community版は無料）

---

## Sublime Text

**説明**: 高速で軽量なテキストエディタ。

**特徴**:
- 高速起動
- マルチカーソル
- 美しいUI

---

## Atom

**説明**: GitHub製のテキストエディタ（開発終了）。

**注意**: 2022年に開発終了。VSCodeへの移行を推奨。

---

## エディタの選び方

**初心者向け**:
- **VSCode**: バランスが良い
- **WebStorm**: JavaScript中心

**軽量さ重視**:
- **Vim**: ターミナル派
- **Sublime Text**: GUI派

**機能重視**:
- **IntelliJ IDEA**: Java
- **PyCharm**: Python

---

## コード補完 (IntelliSense)

**説明**: コードを書く時に候補を表示してくれる機能。

**英語**: IntelliSense / Code Completion

**機能**:
- メソッド名の候補
- パラメータのヒント
- ドキュメント表示

---

## スニペット (Snippet)

**説明**: よく使うコードの雛形。

**英語**: Snippet

**例** (VSCode):
```json
{
  "Console Log": {
    "prefix": "log",
    "body": [
      "console.log('$1');",
      "$2"
    ]
  }
}
```

**使用**:
```javascript
log  ← 入力して Tab
↓
console.log('');  ← 展開される
```

---

## Linter

**説明**: コードの問題を自動検出するツール。

**英語**: Linter

**主なLinter**:
- **ESLint**: JavaScript
- **Pylint**: Python
- **RuboCop**: Ruby

**例**:
```javascript
// 未使用の変数を警告
let unused = 10;  // ← 警告

// セミコロンがない
console.log("hello")  // ← 警告
```

---

## Formatter

**説明**: コードを自動整形するツール。

**英語**: Formatter / Code Formatter

**主なFormatter**:
- **Prettier**: JavaScript/TypeScript
- **Black**: Python
- **rustfmt**: Rust

**例**:
```javascript
// 整形前
function hello(){console.log("hello")}

// 整形後
function hello() {
  console.log("hello");
}
```

---

## デバッガー

**説明**: プログラムを実行しながらバグを見つけるツール。

**英語**: Debugger

**機能**:
- ブレークポイント設定
- 変数の値を確認
- ステップ実行

**VSCodeでの使い方**:
```javascript
// ブレークポイントを設定
function calculate(a, b) {
  let result = a + b;  // ← ここで一時停止
  return result;
}

// F5 でデバッグ開始
// F10 でステップオーバー
// F11 でステップイン
```

---

## Git統合

**説明**: エディタ内でGit操作ができる機能。

**できること**:
- 変更箇所の表示
- コミット
- ブランチ切り替え
- 差分表示

**VSCode**:
- サイドバーの「Source Control」
- コマンドパレットから Git コマンド

---

## ターミナル統合

**説明**: エディタ内でターミナルを使える機能。

**VSCode**:
```
Ctrl+` (Mac: Cmd+`)
内蔵ターミナルを開く
```

**メリット**:
- エディタとターミナルを切り替えずに済む
- プロジェクトのディレクトリで自動的に開く

---

## 拡張機能 (Extension)

**説明**: エディタの機能を追加するプラグイン。

**英語**: Extension / Plugin

**VSCodeの人気拡張機能**:

### 言語サポート
- **JavaScript/TypeScript**: 標準搭載
- **Python**: Python拡張
- **Rust**: rust-analyzer

### ユーティリティ
- **Auto Rename Tag**: HTMLタグの自動リネーム
- **Bracket Pair Colorizer**: 括弧の色分け
- **Path Intellisense**: パス補完

### テーマ
- **One Dark Pro**: Atomライクなテーマ
- **Dracula**: 人気のダークテーマ

---

## ショートカット

**説明**: キーボードで素早く操作する方法。

**主要なショートカット** (VSCode):

### ファイル操作
```
Ctrl+N    新規ファイル
Ctrl+O    ファイルを開く
Ctrl+S    保存
Ctrl+W    タブを閉じる
```

### 編集
```
Ctrl+X    カット
Ctrl+C    コピー
Ctrl+V    ペースト
Ctrl+Z    元に戻す
Ctrl+Shift+Z  やり直し
Ctrl+F    検索
Ctrl+H    置換
Ctrl+/    コメントアウト
```

### カーソル
```
Home      行頭
End       行末
Ctrl+Home ファイル先頭
Ctrl+End  ファイル末尾
Ctrl+→    単語単位で移動
```

### 選択
```
Shift+矢印  選択
Ctrl+A     すべて選択
```

---

## ワークスペース

**説明**: プロジェクト単位の設定。

**英語**: Workspace

**VSCode**:
```json
// .vscode/settings.json
{
  "editor.tabSize": 2,
  "files.exclude": {
    "**/node_modules": true
  }
}
```

---

## リモート開発

**説明**: サーバー上のファイルを編集できる機能。

**VSCode Remote - SSH**:
```bash
1. 拡張機能をインストール
2. Ctrl+Shift+P → "Remote-SSH: Connect to Host"
3. SSHホストを入力
4. リモートのファイルを編集
```

**メリット**:
- ローカルと同じように編集
- サーバーの環境で実行
- 低スペックPCでも快適

---

## Live Share

**説明**: リアルタイムでコードを共同編集する機能。

**英語**: Live Share

**VSCode Live Share**:
```
1. 拡張機能をインストール
2. 共有セッションを開始
3. リンクを共有
4. 複数人で同時編集
```

**用途**:
- ペアプログラミング
- コードレビュー
- リモート教育

---

## エディタ設定のベストプラクティス

**推奨設定**:
```json
{
  // インデント
  "editor.tabSize": 2,
  "editor.insertSpaces": true,

  // 保存時の処理
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay",

  // 表示
  "editor.minimap.enabled": false,
  "editor.lineNumbers": "on",

  // Git
  "git.autofetch": true,

  // ファイル除外
  "files.exclude": {
    "**/node_modules": true,
    "**/.git": true
  }
}
```

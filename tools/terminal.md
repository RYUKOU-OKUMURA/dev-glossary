# ターミナル/シェル

コマンドラインでの操作について学びます。

## ターミナルとは

**説明**: コマンドを入力してコンピュータを操作するインターフェース。

**英語**: Terminal / Command Line / CLI

**別名**: コマンドプロンプト (Windows), コンソール

---

## シェル (Shell)

**説明**: ターミナルでコマンドを解釈して実行するプログラム。

**英語**: Shell

**主なシェル**:
- **bash**: Linux標準
- **zsh**: macOS標準（Catalina以降）
- **fish**: 初心者に優しい
- **PowerShell**: Windows

---

## 基本コマンド

### pwd（現在のディレクトリ）
```bash
pwd
# /Users/username/projects
```

### ls（ファイル一覧）
```bash
ls           # 一覧表示
ls -l        # 詳細表示
ls -a        # 隠しファイルも表示
ls -lh       # 人が読みやすい形式
```

### cd（ディレクトリ移動）
```bash
cd projects          # projectsに移動
cd ..                # 1つ上に移動
cd ~                 # ホームディレクトリに移動
cd -                 # 直前のディレクトリに戻る
cd /path/to/dir      # 絶対パスで移動
```

---

## ファイル操作

### 作成
```bash
touch file.txt       # 空ファイル作成
mkdir mydir          # ディレクトリ作成
mkdir -p a/b/c       # 親ディレクトリも作成
```

### コピー
```bash
cp file.txt copy.txt          # ファイルコピー
cp -r dir1 dir2               # ディレクトリコピー
cp file1.txt file2.txt dir/   # 複数ファイルをコピー
```

### 移動・リネーム
```bash
mv old.txt new.txt    # リネーム
mv file.txt dir/      # 移動
mv *.txt dir/         # 複数ファイル移動
```

### 削除
```bash
rm file.txt           # ファイル削除
rm -r dir/            # ディレクトリ削除
rm -rf dir/           # 強制削除（注意！）
```

---

## ファイル内容の表示

### cat（全体表示）
```bash
cat file.txt
cat file1.txt file2.txt  # 複数ファイル
```

### less（ページャー）
```bash
less file.txt
# スペース: 次のページ
# b: 前のページ
# q: 終了
```

### head / tail（先頭・末尾）
```bash
head file.txt         # 先頭10行
head -n 5 file.txt    # 先頭5行

tail file.txt         # 末尾10行
tail -f log.txt       # ログをリアルタイム監視
```

---

## テキスト処理

### grep（検索）
```bash
grep "search" file.txt        # 文字列を検索
grep -i "search" file.txt     # 大文字小文字無視
grep -r "search" dir/         # ディレクトリ内を再帰検索
grep -n "search" file.txt     # 行番号付き
```

### sed（置換）
```bash
sed 's/old/new/' file.txt           # 最初のoldをnewに
sed 's/old/new/g' file.txt          # すべてのoldをnewに
sed -i 's/old/new/g' file.txt       # ファイルを直接編集
```

### awk（列処理）
```bash
awk '{print $1}' file.txt           # 1列目を表示
awk -F',' '{print $2}' file.csv     # CSV の2列目
```

---

## パイプとリダイレクト

### パイプ (|)
```bash
# コマンドの出力を次のコマンドの入力に
ls -l | grep ".txt"
cat file.txt | grep "error" | wc -l
```

### リダイレクト
```bash
# 出力をファイルに保存
ls > output.txt         # 上書き
ls >> output.txt        # 追記

# エラー出力
command 2> error.log    # エラーのみ
command &> all.log      # すべて

# 入力
command < input.txt
```

---

## プロセス管理

### ps（プロセス一覧）
```bash
ps                # 自分のプロセス
ps aux            # すべてのプロセス
ps aux | grep node
```

### top / htop（リアルタイム監視）
```bash
top               # プロセス監視
htop              # 見やすい版（要インストール）
```

### kill（プロセス終了）
```bash
kill 1234         # PID 1234 を終了
kill -9 1234      # 強制終了
killall node      # node プロセスをすべて終了
```

### バックグラウンド実行
```bash
command &         # バックグラウンドで実行
jobs              # バックグラウンドジョブ一覧
fg                # フォアグラウンドに戻す
bg                # バックグラウンドで再開
```

---

## 権限管理

### chmod（権限変更）
```bash
chmod 755 script.sh     # rwxr-xr-x
chmod +x script.sh      # 実行権限を追加
chmod -w file.txt       # 書き込み権限を削除
```

**権限の意味**:
```
r (read)    読み取り   4
w (write)   書き込み   2
x (execute) 実行       1

755 = rwxr-xr-x
  7 = rwx (所有者)
  5 = r-x (グループ)
  5 = r-x (その他)
```

### chown（所有者変更）
```bash
chown user file.txt
chown user:group file.txt
```

---

## ネットワーク

### curl（HTTP リクエスト）
```bash
curl https://api.example.com        # GET
curl -X POST -d "data" url          # POST
curl -o file.html url               # ファイルに保存
curl -I url                         # ヘッダーのみ
```

### wget（ダウンロード）
```bash
wget https://example.com/file.zip
wget -O renamed.zip url
```

### ping
```bash
ping google.com                     # 接続確認
ping -c 4 google.com                # 4回だけ
```

### ssh（リモート接続）
```bash
ssh user@host
ssh -i key.pem user@host
```

---

## 環境変数

### 表示
```bash
echo $PATH              # PATH を表示
echo $HOME              # ホームディレクトリ
env                     # すべての環境変数
```

### 設定
```bash
# 一時的
export MY_VAR="value"

# 永続的 (.bashrc or .zshrc)
echo 'export MY_VAR="value"' >> ~/.zshrc
source ~/.zshrc
```

---

## エイリアス (Alias)

**説明**: コマンドに短縮名をつける。

**英語**: Alias

**例**:
```bash
# 設定
alias ll='ls -la'
alias gs='git status'
alias ga='git add'
alias gc='git commit'

# .bashrc or .zshrc に追加
echo "alias ll='ls -la'" >> ~/.zshrc
source ~/.zshrc

# 使用
ll  # ls -la が実行される
```

---

## パス (Path)

### 絶対パス
```bash
/Users/username/projects/app
# ルートからの完全なパス
```

### 相対パス
```bash
./file.txt        # 現在のディレクトリ
../parent.txt     # 1つ上のディレクトリ
../../grandparent.txt
```

### 特殊なパス
```bash
~                 # ホームディレクトリ
.                 # 現在のディレクトリ
..                # 親ディレクトリ
-                 # 直前のディレクトリ
```

---

## ワイルドカード

```bash
*                 # 任意の文字列
?                 # 任意の1文字
[abc]             # a, b, c のいずれか

# 例
ls *.txt          # すべての .txt ファイル
rm file?.txt      # file1.txt, fileA.txt など
ls [abc]*         # a, b, c で始まるファイル
```

---

## シェルスクリプト

**説明**: シェルコマンドをまとめたスクリプト。

**例** (script.sh):
```bash
#!/bin/bash

# 変数
name="太郎"
echo "Hello, $name"

# 条件分岐
if [ -f "file.txt" ]; then
  echo "ファイルが存在します"
else
  echo "ファイルがありません"
fi

# ループ
for i in 1 2 3; do
  echo "Number: $i"
done

# 引数
echo "第1引数: $1"
echo "第2引数: $2"
```

**実行**:
```bash
chmod +x script.sh
./script.sh arg1 arg2
```

---

## 便利なコマンド

### find（ファイル検索）
```bash
find . -name "*.txt"              # 名前で検索
find . -type f -size +1M          # 1MB以上のファイル
find . -mtime -7                  # 7日以内に変更
```

### wc（カウント）
```bash
wc file.txt                       # 行数、単語数、バイト数
wc -l file.txt                    # 行数のみ
```

### du（ディスク使用量）
```bash
du -h dir/                        # ディレクトリサイズ
du -sh dir/                       # 合計のみ
```

### df（ディスク容量）
```bash
df -h                             # ディスク容量
```

### tar（圧縮・解凍）
```bash
tar -czf archive.tar.gz dir/      # 圧縮
tar -xzf archive.tar.gz           # 解凍
```

### zip / unzip
```bash
zip archive.zip file1.txt file2.txt
unzip archive.zip
```

---

## 履歴

### history
```bash
history                           # コマンド履歴
history | grep git                # git コマンドを検索
!123                              # 123番目のコマンドを実行
!!                                # 直前のコマンドを実行
```

### Ctrl+R（履歴検索）
```bash
Ctrl+R
# 文字を入力して履歴から検索
```

---

## ショートカット

### カーソル移動
```bash
Ctrl+A            # 行頭
Ctrl+E            # 行末
Alt+B             # 前の単語
Alt+F             # 次の単語
```

### 編集
```bash
Ctrl+U            # 行頭まで削除
Ctrl+K            # 行末まで削除
Ctrl+W            # 前の単語を削除
Ctrl+Y            # ペースト
```

### 制御
```bash
Ctrl+C            # 実行中のコマンドを中断
Ctrl+D            # EOF / ログアウト
Ctrl+Z            # 一時停止
Ctrl+L            # 画面クリア（clear と同じ）
```

---

## 設定ファイル

### .bashrc / .zshrc
シェルの設定ファイル

**例**:
```bash
# エイリアス
alias ll='ls -la'
alias gs='git status'

# 環境変数
export PATH="$HOME/bin:$PATH"
export EDITOR=vim

# プロンプトのカスタマイズ
PS1='\u@\h:\w\$ '

# 関数
mkcd() {
  mkdir -p "$1"
  cd "$1"
}
```

### .bash_profile / .zprofile
ログイン時に実行される

---

## tmux / screen

**説明**: ターミナルマルチプレクサ。複数のターミナルを管理。

**英語**: Terminal Multiplexer

**tmux 基本操作**:
```bash
tmux                  # 開始
tmux ls               # セッション一覧
tmux attach           # 再接続

# セッション内
Ctrl+B %              # 縦分割
Ctrl+B "              # 横分割
Ctrl+B 矢印           # ペイン移動
Ctrl+B d              # デタッチ
```

---

## よく使うパターン

### ファイル内の文字列を一括置換
```bash
find . -name "*.txt" -exec sed -i 's/old/new/g' {} \;
```

### ディレクトリを日付付きでバックアップ
```bash
tar -czf backup_$(date +%Y%m%d).tar.gz dir/
```

### 大きなファイルを見つける
```bash
find . -type f -size +100M
```

### プロセスを名前で終了
```bash
ps aux | grep process_name | awk '{print $2}' | xargs kill
```

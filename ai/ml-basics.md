# 機械学習基礎

機械学習（Machine Learning）の基本的な用語を学びます。

## 機械学習 (Machine Learning)

**説明**: データからパターンを学習し、予測や判断を行うAI技術。

**英語**: Machine Learning (ML)

**種類**:
- **教師あり学習**: ラベル付きデータで学習
- **教師なし学習**: ラベルなしデータで学習
- **強化学習**: 試行錯誤で学習

---

## 教師あり学習

**説明**: 入力と正解のペアから学習する方法。

**英語**: Supervised Learning

**例**:
```python
# スパムメール分類
入力: メールの内容
正解: スパム or 正常

# 家の価格予測
入力: 面積、部屋数、築年数
正解: 価格
```

**主なタスク**:
- **分類**: カテゴリーを予測（スパム判定、画像認識）
- **回帰**: 数値を予測（価格予測、売上予測）

---

## 教師なし学習

**説明**: 正解なしのデータからパターンを見つける方法。

**英語**: Unsupervised Learning

**例**:
```python
# ユーザーのグループ化
入力: ユーザーの行動データ
出力: 似たユーザーをグループ分け

# 異常検知
入力: システムのログ
出力: 通常と異なるパターンを検出
```

**主なタスク**:
- **クラスタリング**: データをグループ化
- **次元削減**: データの特徴を圧縮
- **異常検知**: 普通でないデータを見つける

---

## モデル (Model)

**説明**: データから学習したパターンを表現するもの。

**英語**: Model

**例**:
```python
from sklearn.linear_model import LogisticRegression

# モデルの作成
model = LogisticRegression()

# 学習（トレーニング）
model.fit(X_train, y_train)

# 予測
predictions = model.predict(X_test)
```

---

## 学習 / トレーニング

**説明**: データからモデルを作る過程。

**英語**: Training

**例**:
```python
# データの準備
X_train = [[1, 2], [2, 3], [3, 4]]  # 特徴量
y_train = [0, 1, 1]                  # ラベル

# モデルの学習
model.fit(X_train, y_train)
```

**用語**:
- **エポック**: 全データを1回学習する単位
- **バッチ**: 一度に学習するデータの塊
- **学習率**: モデルの更新幅

---

## 推論 / 予測

**説明**: 学習済みモデルを使って新しいデータを予測すること。

**英語**: Inference / Prediction

**例**:
```python
# 新しいデータで予測
new_data = [[2.5, 3.5]]
prediction = model.predict(new_data)
print(prediction)  # [1]
```

---

## 特徴量 (Feature)

**説明**: モデルに入力するデータの要素。

**英語**: Feature

**例**:
```python
# 家の価格予測の特徴量
features = {
    '面積': 80,        # m²
    '部屋数': 3,
    '築年数': 5,
    '駅からの距離': 10  # 分
}
```

**特徴量エンジニアリング**:
- 既存の特徴量から新しい特徴量を作る
- 例: 面積 ÷ 部屋数 = 1部屋あたりの面積

---

## ラベル / ターゲット

**説明**: 予測したい正解データ。

**英語**: Label / Target

**例**:
```python
# スパム分類のラベル
labels = [0, 0, 1, 0, 1]  # 0: 正常, 1: スパム

# 価格予測のターゲット
targets = [3000, 4500, 2800, 5200]  # 万円
```

---

## 訓練データ / テストデータ

**説明**: データを学習用と評価用に分割。

**英語**: Training Data / Test Data

**分割**:
```python
from sklearn.model_selection import train_test_split

# データを 80% 訓練、20% テストに分割
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# 訓練
model.fit(X_train, y_train)

# 評価
score = model.score(X_test, y_test)
print(f"正解率: {score:.2f}")
```

**なぜ分割？**:
- 訓練データだけで評価すると、過学習を見逃す
- テストデータで汎化性能を測る

---

## 過学習 (Overfitting)

**説明**: 訓練データに適合しすぎて、新しいデータで性能が落ちる現象。

**英語**: Overfitting

**例**:
```
訓練データの正解率: 99%
テストデータの正解率: 60%  ← 過学習！
```

**対策**:
- データを増やす
- モデルをシンプルにする
- 正則化を使う
- ドロップアウト（ニューラルネットワーク）

---

## 汎化性能

**説明**: 学習していないデータでも正しく予測できる能力。

**英語**: Generalization

**良い汎化性能**:
```
訓練データ: 95%
テストデータ: 93%  ← 近い値
```

**悪い汎化性能（過学習）**:
```
訓練データ: 99%
テストデータ: 60%  ← 大きな差
```

---

## 精度 / 正解率

**説明**: 予測が当たった割合。

**英語**: Accuracy

**計算**:
```python
from sklearn.metrics import accuracy_score

# 正解
y_true = [0, 1, 1, 0, 1]
# 予測
y_pred = [0, 1, 0, 0, 1]

accuracy = accuracy_score(y_true, y_pred)
print(f"正解率: {accuracy}")  # 0.8 (80%)
```

---

## 分類 (Classification)

**説明**: データをカテゴリーに分ける問題。

**英語**: Classification

**例**:
```python
# 二値分類（2クラス）
- スパムか正常か
- 病気か健康か

# 多クラス分類
- 画像が犬、猫、鳥のどれか
- ニュースの カテゴリー（政治、経済、スポーツ）
```

---

## 回帰 (Regression)

**説明**: 連続的な数値を予測する問題。

**英語**: Regression

**例**:
```python
from sklearn.linear_model import LinearRegression

# 家の価格を予測
X = [[80], [100], [120]]  # 面積
y = [3000, 4000, 5000]    # 価格（万円）

model = LinearRegression()
model.fit(X, y)

# 90m²の家の価格を予測
print(model.predict([[90]]))  # [3500] 万円
```

---

## クラスタリング

**説明**: 似たデータをグループ化すること。

**英語**: Clustering

**例**:
```python
from sklearn.cluster import KMeans

# ユーザーを3グループに分ける
kmeans = KMeans(n_clusters=3)
kmeans.fit(user_data)

# 各ユーザーのグループを取得
groups = kmeans.labels_
```

**用途**:
- 顧客セグメンテーション
- 画像の圧縮
- 異常検知

---

## ニューラルネットワーク

**説明**: 脳の神経回路を模した機械学習モデル。

**英語**: Neural Network

**構造**:
```
入力層 → 隠れ層 → 出力層
```

**例**:
```python
from tensorflow import keras

model = keras.Sequential([
    keras.layers.Dense(64, activation='relu', input_shape=(10,)),
    keras.layers.Dense(32, activation='relu'),
    keras.layers.Dense(1, activation='sigmoid')
])

model.compile(optimizer='adam', loss='binary_crossentropy')
model.fit(X_train, y_train, epochs=10)
```

---

## ディープラーニング

**説明**: 多層のニューラルネットワークを使った学習。

**英語**: Deep Learning

**特徴**:
- 画像認識に強い
- 音声認識に強い
- 大量のデータが必要
- GPUで高速化

**有名なモデル**:
- CNN (画像)
- RNN, LSTM (系列データ)
- Transformer (言語)

---

## データセット

**説明**: 学習に使うデータのまとまり。

**英語**: Dataset

**有名なデータセット**:
- **MNIST**: 手書き数字
- **CIFAR-10**: 小さい画像（10クラス）
- **ImageNet**: 大規模画像データセット

**例**:
```python
from sklearn.datasets import load_iris

# Irisデータセットを読み込み
iris = load_iris()
X = iris.data
y = iris.target
```

---

## 前処理

**説明**: データを学習に適した形に変換すること。

**英語**: Preprocessing

**主な処理**:
```python
from sklearn.preprocessing import StandardScaler

# 1. 標準化（平均0、分散1に）
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# 2. 欠損値の処理
df.fillna(df.mean())  # 平均値で埋める

# 3. カテゴリ変数の変換
pd.get_dummies(df['category'])  # One-hot encoding
```

---

## 評価指標

**説明**: モデルの性能を測る指標。

**英語**: Evaluation Metrics

**分類**:
- **Accuracy**: 正解率
- **Precision**: 適合率
- **Recall**: 再現率
- **F1-Score**: PrecisionとRecallの調和平均

**回帰**:
- **MSE**: 平均二乗誤差
- **RMSE**: MSEの平方根
- **MAE**: 平均絶対誤差
- **R²**: 決定係数

---

## 交差検証

**説明**: データを複数の分割で評価する方法。

**英語**: Cross-Validation

**K-分割交差検証**:
```python
from sklearn.model_selection import cross_val_score

# 5分割交差検証
scores = cross_val_score(model, X, y, cv=5)
print(f"平均スコア: {scores.mean():.2f}")
```

**なぜ使う？**:
- テストデータの偶然性を減らす
- より信頼できる評価

---

## ハイパーパラメータ

**説明**: 学習前に設定する調整値。

**英語**: Hyperparameter

**例**:
```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    n_estimators=100,    # 木の数
    max_depth=10,        # 木の深さ
    min_samples_split=5  # 分割の最小サンプル数
)
```

**調整方法**:
```python
from sklearn.model_selection import GridSearchCV

param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [5, 10, 15]
}

grid_search = GridSearchCV(model, param_grid, cv=5)
grid_search.fit(X_train, y_train)
print(f"最適なパラメータ: {grid_search.best_params_}")
```

---

## 転移学習

**説明**: 既存の学習済みモデルを別のタスクに流用すること。

**英語**: Transfer Learning

**例**:
```python
from tensorflow.keras.applications import VGG16

# ImageNetで学習済みのモデルを読み込み
base_model = VGG16(weights='imagenet', include_top=False)

# 最後の層だけ自分のタスク用に変更
model = keras.Sequential([
    base_model,
    keras.layers.GlobalAveragePooling2D(),
    keras.layers.Dense(10, activation='softmax')
])

# 元のモデルは固定
base_model.trainable = False
```

**メリット**:
- 少ないデータで学習できる
- 学習時間が短い

---

## データ拡張

**説明**: データを人工的に増やす技術。

**英語**: Data Augmentation

**画像の例**:
```python
from tensorflow.keras.preprocessing.image import ImageDataGenerator

datagen = ImageDataGenerator(
    rotation_range=20,      # 回転
    width_shift_range=0.2,  # 左右移動
    height_shift_range=0.2, # 上下移動
    horizontal_flip=True,   # 左右反転
    zoom_range=0.2          # ズーム
)

datagen.fit(X_train)
```

**テキストの例**:
- 類義語に置き換え
- 文の順序を変える
- 逆翻訳（日→英→日）

---

## バイアスとバリアンス

**説明**: モデルの誤差の2つの要因。

**英語**: Bias and Variance

**バイアス（偏り）**:
- モデルが単純すぎる
- 訓練データも予測できない
- **対策**: より複雑なモデルを使う

**バリアンス（ばらつき）**:
- モデルが複雑すぎる
- 訓練データに過適合
- **対策**: データを増やす、正則化

**トレードオフ**:
```
単純なモデル → 高バイアス、低バリアンス
複雑なモデル → 低バイアス、高バリアンス
```

---

## エンベディング（機械学習）

**説明**: カテゴリーや単語を数値ベクトルに変換。

**英語**: Embedding

**単語の埋め込み**:
```python
from gensim.models import Word2Vec

sentences = [
    ['猫', 'かわいい'],
    ['犬', 'かわいい'],
    ['猫', '好き']
]

model = Word2Vec(sentences, vector_size=100, window=5, min_count=1)

# 「猫」のベクトル
cat_vector = model.wv['猫']

# 類似度
similarity = model.wv.similarity('猫', '犬')
```

---

## アンサンブル学習

**説明**: 複数のモデルを組み合わせて精度を上げる手法。

**英語**: Ensemble Learning

**方法**:
```python
from sklearn.ensemble import RandomForestClassifier, VotingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC

# 複数のモデルを組み合わせ
model1 = LogisticRegression()
model2 = RandomForestClassifier()
model3 = SVC()

ensemble = VotingClassifier(
    estimators=[('lr', model1), ('rf', model2), ('svc', model3)],
    voting='hard'
)

ensemble.fit(X_train, y_train)
```

**種類**:
- **バギング**: 複数のモデルを並列に学習
- **ブースティング**: 順番に学習して弱点を補強
- **スタッキング**: モデルの出力を別のモデルで学習

---

## 主要なライブラリ

### scikit-learn
```python
# 最もポピュラーな機械学習ライブラリ
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
```

### TensorFlow / Keras
```python
# ディープラーニングフレームワーク
import tensorflow as tf
from tensorflow import keras
```

### PyTorch
```python
# 研究でよく使われるディープラーニングフレームワーク
import torch
import torch.nn as nn
```

### pandas / numpy
```python
# データ処理
import pandas as pd
import numpy as np
```

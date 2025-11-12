# AI・生成AI基礎

AIや生成AIに関する基本的な用語を学びます。

## AI (人工知能)

**説明**: 人間の知能を模倣したコンピューターシステム。

**英語**: AI (Artificial Intelligence)

**種類**:
- **弱いAI**: 特定のタスクに特化（画像認識、音声認識など）
- **強いAI**: 人間と同等の汎用的な知能（まだ実現していない）

---

## 生成AI

**説明**: テキスト、画像、音声などのコンテンツを生成できるAI。

**英語**: Generative AI

**例**:
- **テキスト**: ChatGPT、Claude、Gemini
- **画像**: Midjourney、DALL-E、Stable Diffusion
- **音声**: ElevenLabs
- **動画**: Sora、Runway
- **コード**: GitHub Copilot、Cursor

**活用例**:
```python
# OpenAI APIでテキスト生成
import openai

response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[
        {"role": "user", "content": "Pythonで素数判定する関数を書いて"}
    ]
)

print(response.choices[0].message.content)
```

---

## LLM (大規模言語モデル)

**説明**: 大量のテキストデータで学習された言語モデル。

**英語**: LLM (Large Language Model)

**主なLLM**:
- **GPT-4** (OpenAI)
- **Claude** (Anthropic)
- **Gemini** (Google)
- **Llama** (Meta)

**特徴**:
- 自然な文章を生成
- 文脈を理解
- 多言語対応
- コード生成も可能

---

## ChatGPT

**説明**: OpenAIが開発した対話型AI。GPTモデルを使用。

**英語**: ChatGPT

**使い方**:
```
ユーザー: Reactでボタンコンポーネントを作って

ChatGPT: 以下のようなボタンコンポーネントを作成できます：

function Button({ text, onClick }) {
  return (
    <button onClick={onClick}>
      {text}
    </button>
  );
}
```

**活用例**:
- コードの説明・デバッグ
- アイデア出し
- 文章の添削
- 翻訳

---

## Claude

**説明**: Anthropicが開発した対話型AI。長い文脈を扱える。

**英語**: Claude

**特徴**:
- 長文の処理が得意（最大200Kトークン）
- より安全な応答
- コード生成に強い

---

## GitHub Copilot

**説明**: GitHubとOpenAIが開発したAIコーディングアシスタント。

**英語**: GitHub Copilot

**機能**:
- コードの自動補完
- 関数の自動生成
- コメントからコード生成
- テストコード生成

**使用例**:
```python
# コメントを書くだけでコードが提案される
# ユーザーリストを名前でソートする関数
def sort_users_by_name(users):
    # → Copilotが自動で以下を提案
    return sorted(users, key=lambda x: x['name'])
```

---

## プロンプト (Prompt)

**説明**: AIに指示を出すための入力テキスト。

**英語**: Prompt

**良いプロンプトの例**:
```
悪い例:
「コードを書いて」

良い例:
「Pythonで、CSVファイルを読み込んで、
ユーザーの年齢の平均を計算する関数を書いてください。
エラーハンドリングも含めてください。」
```

**プロンプトの要素**:
- **役割**: 「あなたは経験豊富なPythonエンジニアです」
- **タスク**: 「〜を作ってください」
- **制約**: 「〜を使わないでください」
- **出力形式**: 「JSON形式で出力してください」

---

## トークン (Token)

**説明**: LLMが処理するテキストの最小単位。

**英語**: Token

**例**:
```
テキスト: "Hello, World!"
トークン数: 4トークン
- "Hello"
- ","
- " World"
- "!"
```

**日本語の場合**:
```
テキスト: "こんにちは"
トークン数: 約5〜7トークン（文字数より多い）
```

**なぜ重要？**:
- API料金はトークン数で課金
- コンテキストウィンドウの制限がある
- 入力+出力の合計で上限がある

**トークン計算ツール**:
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)

---

## コンテキストウィンドウ

**説明**: LLMが一度に処理できる最大トークン数。

**英語**: Context Window

**例**:
- GPT-4: 8K〜128K トークン
- Claude 3: 200K トークン
- Gemini 1.5: 1M〜2M トークン

**影響**:
- 長い文書の要約
- 大きなコードベースの理解
- 長い会話の記憶

---

## Temperature (温度パラメータ)

**説明**: AIの出力のランダム性を調整するパラメータ。

**英語**: Temperature

**値の範囲**: 0.0 〜 2.0

**例**:
```python
# Temperature が低い（0.0〜0.3）
# → 決定的で予測可能な出力
response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "こんにちは"}],
    temperature=0.0
)
# 出力: 「こんにちは！何かお手伝いできることはありますか？」

# Temperature が高い（0.7〜1.0）
# → 創造的でバリエーションのある出力
response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "こんにちは"}],
    temperature=1.0
)
# 出力: 「やあ！今日はどんな話をしようか？」
```

**使い分け**:
- **低い（0.0〜0.3）**: コード生成、データ抽出、翻訳
- **中間（0.5〜0.7）**: 一般的な対話
- **高い（0.8〜1.0）**: クリエイティブな文章、アイデア出し

---

## RAG (検索拡張生成)

**説明**: 外部のデータベースから関連情報を検索してLLMに渡す手法。

**英語**: RAG (Retrieval Augmented Generation)

**仕組み**:
```
1. ユーザーの質問を受け取る
2. ベクトルデータベースから関連文書を検索
3. 検索結果をプロンプトに含める
4. LLMが回答を生成
```

**例**:
```python
# ユーザーの質問
question = "社内の休暇制度について教えて"

# ベクトル検索で関連文書を取得
relevant_docs = vector_db.search(question, top_k=3)

# プロンプトに含める
prompt = f"""
以下の情報を参考に質問に答えてください。

情報:
{relevant_docs}

質問: {question}
"""

response = llm.generate(prompt)
```

**メリット**:
- 最新情報を反映できる
- 社内ドキュメントなど独自データを活用
- Hallucination（誤情報）を減らせる

---

## Embedding (エンベディング)

**説明**: テキストを数値ベクトルに変換したもの。意味的に近い文は似たベクトルになる。

**英語**: Embedding / Vector Embedding

**例**:
```python
from openai import OpenAI
client = OpenAI()

# テキストをベクトル化
response = client.embeddings.create(
    model="text-embedding-3-small",
    input="機械学習とは何か"
)

embedding = response.data[0].embedding
# → [0.123, -0.456, 0.789, ...] (1536次元)

# 類似度計算
from numpy import dot
from numpy.linalg import norm

def cosine_similarity(a, b):
    return dot(a, b) / (norm(a) * norm(b))

# 似た意味の文は高い類似度
text1 = "機械学習とは何か"
text2 = "AIについて教えて"
similarity = cosine_similarity(embed(text1), embed(text2))
# → 0.85 (高い)
```

**用途**:
- セマンティック検索
- 文書の分類
- レコメンデーション
- RAGシステム

---

## Vector Database

**説明**: ベクトルデータを効率的に保存・検索するデータベース。

**英語**: Vector Database

**主なサービス**:
- **Pinecone**: マネージド型
- **Weaviate**: オープンソース
- **Qdrant**: Rust製、高速
- **Chroma**: シンプル、埋め込み可能
- **pgvector**: PostgreSQL拡張

**例** (Chroma):
```python
import chromadb

# データベース作成
client = chromadb.Client()
collection = client.create_collection("docs")

# ドキュメント追加
collection.add(
    documents=["Pythonは人気のプログラミング言語です"],
    metadatas=[{"source": "intro.md"}],
    ids=["doc1"]
)

# 類似検索
results = collection.query(
    query_texts=["プログラミング言語について"],
    n_results=1
)
```

---

## Fine-tuning (ファインチューニング)

**説明**: 既存のモデルを特定のタスクやデータで追加学習すること。

**英語**: Fine-tuning

**例**:
```python
# OpenAI APIでファインチューニング
import openai

# トレーニングデータの準備
training_file = openai.File.create(
    file=open("training_data.jsonl", "rb"),
    purpose="fine-tune"
)

# ファインチューニング開始
openai.FineTuningJob.create(
    training_file=training_file.id,
    model="gpt-3.5-turbo"
)
```

**用途**:
- 社内用語への対応
- 特定ドメインの知識
- 出力形式のカスタマイズ
- ブランドトーンの調整

---

## Hallucination (ハルシネーション)

**説明**: AIが事実でない情報をもっともらしく生成してしまう現象。

**英語**: Hallucination

**例**:
```
質問: 「東京タワーの高さは？」
正解: 333m

ハルシネーション例:
「東京タワーは450mです」（誤り）
```

**対策**:
- RAGで正確な情報を提供
- Temperature を低くする
- 出典を求める
- 複数回実行して一貫性を確認

---

## Zero-shot / Few-shot

**説明**: 学習時に見ていないタスクをこなす能力。

**英語**: Zero-shot Learning / Few-shot Learning

**Zero-shot (例なし)**:
```
プロンプト:
「以下の文章の感情を分析してください」
文章: 「今日は最高の一日だった！」

出力: ポジティブ
```

**Few-shot (数例あり)**:
```
プロンプト:
「以下の例を参考に、文章の感情を分析してください」

例1:
文章: 「楽しかった」
感情: ポジティブ

例2:
文章: 「最悪だ」
感情: ネガティブ

文章: 「今日は最高の一日だった！」

出力: ポジティブ
```

**One-shot**: 1つだけ例を示す

---

## System Prompt

**説明**: AIの振る舞いや役割を設定するプロンプト。

**英語**: System Prompt

**例**:
```python
messages = [
    {
        "role": "system",
        "content": "あなたは親切なプログラミングの先生です。"
                   "初心者にもわかりやすく説明してください。"
    },
    {
        "role": "user",
        "content": "変数とは何ですか？"
    }
]
```

**使い方**:
- 専門家のペルソナを設定
- 出力形式を指定
- 制約を設定

---

## Token Limit / Rate Limit

**説明**: API利用の制限。

**英語**: Token Limit, Rate Limit

**Token Limit**:
- 1分あたりの最大トークン数
- 例: 90,000 tokens/分

**Rate Limit**:
- 1分あたりの最大リクエスト数
- 例: 3,500 requests/分

**対策**:
```python
import time
from openai import RateLimitError

try:
    response = openai.ChatCompletion.create(...)
except RateLimitError:
    print("Rate limit exceeded, waiting...")
    time.sleep(60)  # 1分待つ
    response = openai.ChatCompletion.create(...)
```

---

## Prompt Engineering

**説明**: AIから望ましい出力を得るためのプロンプト設計技術。

**英語**: Prompt Engineering

詳細は [プロンプトエンジニアリング](./prompt-engineering.md) を参照。

---

## API Key

**説明**: AIサービスを使うための認証キー。

**英語**: API Key

**使い方**:
```python
import os
from openai import OpenAI

# 環境変数から読み込む（推奨）
client = OpenAI(
    api_key=os.environ.get("OPENAI_API_KEY")
)
```

**注意**:
- コードに直接書かない
- `.env` ファイルで管理
- `.gitignore` に追加

```bash
# .env
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
```

---

## モデルのバージョン

**説明**: LLMのバージョン。性能や料金が異なる。

**英語**: Model Version

**OpenAI**:
- `gpt-4-turbo`: 最新、高性能
- `gpt-4`: 標準
- `gpt-3.5-turbo`: 高速、低コスト

**Anthropic**:
- `claude-3-opus`: 最高性能
- `claude-3-sonnet`: バランス型
- `claude-3-haiku`: 高速、低コスト

**選び方**:
- 複雑なタスク → 高性能モデル
- シンプルなタスク → 低コストモデル
- リアルタイム → 高速モデル

---

## Function Calling

**説明**: LLMが外部の関数を呼び出せる機能。

**英語**: Function Calling

**例**:
```python
functions = [
    {
        "name": "get_weather",
        "description": "指定された都市の天気を取得",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {
                    "type": "string",
                    "description": "都市名"
                }
            },
            "required": ["city"]
        }
    }
]

response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "東京の天気は？"}],
    functions=functions
)

# AIが関数呼び出しを返す
# → get_weather(city="東京")
```

---

## Streaming

**説明**: AIの出力を少しずつリアルタイムで受け取る方式。

**英語**: Streaming / Stream Response

**例**:
```python
response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "長い物語を書いて"}],
    stream=True  # ストリーミングを有効化
)

for chunk in response:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

**メリット**:
- ユーザー体験の向上（待ち時間が短く感じる）
- リアルタイム感

---

## Multimodal (マルチモーダル)

**説明**: テキスト以外（画像、音声など）も扱えるAI。

**英語**: Multimodal AI

**例**:
```python
# GPT-4 Visionで画像を解析
response = openai.ChatCompletion.create(
    model="gpt-4-vision-preview",
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "この画像には何が写っていますか？"},
                {
                    "type": "image_url",
                    "image_url": "https://example.com/image.jpg"
                }
            ]
        }
    ]
)
```

**対応モデル**:
- GPT-4 Vision
- Claude 3
- Gemini Pro Vision

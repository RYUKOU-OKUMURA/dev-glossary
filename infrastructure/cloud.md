# クラウド・サーバーレス

クラウドコンピューティングは、インターネット経由でコンピューティングリソース（サーバー、ストレージ、データベースなど）を利用するサービスです。
物理サーバーを購入・管理する必要がなく、必要な分だけ利用できます。

## 📦 基本概念

### クラウドコンピューティング (Cloud Computing)
**読み**: クラウドコンピューティング
**意味**: インターネット経由でITリソースをオンデマンドで提供するサービス

**主な特徴**:
- **オンデマンド**: 必要な時に必要な分だけ
- **従量課金**: 使った分だけ支払う
- **スケーラビリティ**: リソースを柔軟に増減
- **高可用性**: 冗長化されたインフラ

**サービスモデル**:
- **IaaS** (Infrastructure as a Service): 仮想サーバー、ストレージ
- **PaaS** (Platform as a Service): アプリ実行環境
- **SaaS** (Software as a Service): 完成されたアプリケーション

---

## ☁️ 主要クラウドプロバイダー

### AWS (Amazon Web Services)
**読み**: エーダブリューエス
**意味**: Amazonが提供する世界最大のクラウドプラットフォーム

**主要サービス**:

#### EC2 (Elastic Compute Cloud)
仮想サーバー（インスタンス）を提供

```bash
# AWS CLIでEC2インスタンスを起動
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t2.micro \
  --key-name my-key-pair
```

---

#### S3 (Simple Storage Service)
オブジェクトストレージ。ファイルを保存

```bash
# ファイルをS3にアップロード
aws s3 cp file.txt s3://my-bucket/

# バケットの内容を一覧表示
aws s3 ls s3://my-bucket/

# 静的サイトホスティング
aws s3 sync ./dist s3://my-website-bucket
```

**使いどころ**:
- 静的ファイルの配信
- バックアップ
- データレイク

---

#### Lambda
サーバーレス関数実行環境

```javascript
// Lambda関数の例（Node.js）
export const handler = async (event) => {
  const name = event.queryStringParameters?.name || 'World';

  return {
    statusCode: 200,
    body: JSON.stringify({
      message: `Hello, ${name}!`
    })
  };
};
```

**特徴**:
- サーバー管理不要
- 実行時間に応じた課金
- 自動スケーリング

---

#### RDS (Relational Database Service)
マネージドデータベースサービス

```bash
# RDSインスタンスの作成
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password mypassword
```

**対応DB**:
- PostgreSQL
- MySQL
- MariaDB
- Oracle
- SQL Server

---

### GCP (Google Cloud Platform)
**読み**: ジーシーピー
**意味**: Googleが提供するクラウドプラットフォーム

**主要サービス**:

#### Compute Engine
仮想マシン（VMインスタンス）

```bash
# VMインスタンスの作成
gcloud compute instances create my-instance \
  --machine-type=e2-micro \
  --zone=us-central1-a
```

---

#### Cloud Storage
オブジェクトストレージ（S3相当）

```bash
# バケットの作成
gsutil mb gs://my-bucket

# ファイルのアップロード
gsutil cp file.txt gs://my-bucket/
```

---

#### Cloud Functions
サーバーレス関数（Lambda相当）

```javascript
// Cloud Functionの例
exports.helloWorld = (req, res) => {
  const name = req.query.name || 'World';
  res.send(`Hello, ${name}!`);
};
```

---

#### Cloud Run
コンテナベースのサーバーレスプラットフォーム

```bash
# Dockerイメージからデプロイ
gcloud run deploy my-service \
  --image gcr.io/my-project/my-app \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

**特徴**:
- 任意のコンテナを実行可能
- 自動スケーリング（0を含む）
- リクエスト単位の課金

---

### Azure (Microsoft Azure)
**読み**: アジュール
**意味**: Microsoftが提供するクラウドプラットフォーム

**主要サービス**:
- **Virtual Machines**: 仮想サーバー
- **Blob Storage**: オブジェクトストレージ
- **Azure Functions**: サーバーレス関数
- **App Service**: Webアプリホスティング
- **Azure SQL Database**: マネージドSQL

---

## 🚀 サーバーレス (Serverless)

### サーバーレスとは
**読み**: サーバーレス
**意味**: サーバーの管理を意識せずにコードを実行できるアーキテクチャ。実際にはサーバーは存在するが、開発者が管理する必要がない

**メリット**:
- サーバー管理不要
- 自動スケーリング
- 使った分だけ課金（アイドル時は0円）
- 高可用性

**デメリット**:
- コールドスタート（初回起動が遅い）
- 実行時間制限
- ベンダーロックイン

---

### AWS Lambda の例

```javascript
// API Gatewayと連携したLambda関数
export const handler = async (event) => {
  // データベースから取得
  const { DynamoDBClient, GetItemCommand } = require("@aws-sdk/client-dynamodb");
  const client = new DynamoDBClient({ region: "us-east-1" });

  const params = {
    TableName: "Users",
    Key: {
      userId: { S: event.pathParameters.id }
    }
  };

  try {
    const data = await client.send(new GetItemCommand(params));
    return {
      statusCode: 200,
      headers: {
        "Content-Type": "application/json",
        "Access-Control-Allow-Origin": "*"
      },
      body: JSON.stringify(data.Item)
    };
  } catch (error) {
    return {
      statusCode: 500,
      body: JSON.stringify({ error: error.message })
    };
  }
};
```

**インフラ構成（SAM Template）**:
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  GetUserFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      Runtime: nodejs18.x
      Events:
        GetUser:
          Type: Api
          Properties:
            Path: /users/{id}
            Method: get
      Environment:
        Variables:
          TABLE_NAME: Users
```

---

### サーバーレスフレームワーク

#### Serverless Framework
**意味**: マルチクラウド対応のサーバーレスアプリケーション開発フレームワーク

```yaml
# serverless.yml
service: my-service

provider:
  name: aws
  runtime: nodejs18.x
  region: us-east-1

functions:
  hello:
    handler: handler.hello
    events:
      - http:
          path: hello
          method: get

  createUser:
    handler: handler.createUser
    events:
      - http:
          path: users
          method: post

resources:
  Resources:
    UsersTable:
      Type: AWS::DynamoDB::Table
      Properties:
        TableName: Users
        AttributeDefinitions:
          - AttributeName: userId
            AttributeType: S
        KeySchema:
          - AttributeName: userId
            KeyType: HASH
        BillingMode: PAY_PER_REQUEST
```

```bash
# デプロイ
serverless deploy

# 関数を実行
serverless invoke -f hello

# ログを確認
serverless logs -f hello -t
```

---

## 🔧 Kubernetes (K8s)

### Kubernetes とは
**読み**: クバネティス、クーバネティス、ケーエイトエス
**意味**: コンテナオーケストレーションツール。大規模なコンテナアプリケーションを管理

**主な機能**:
- 自動スケーリング
- 自動修復（セルフヒーリング）
- ロードバランシング
- ローリングアップデート

---

### 基本リソース

#### Pod
**意味**: Kubernetesの最小デプロイ単位。1つ以上のコンテナをグループ化

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
```

```bash
# Podを作成
kubectl apply -f pod.yaml

# Podの一覧
kubectl get pods

# Podの詳細
kubectl describe pod nginx-pod

# Podのログ
kubectl logs nginx-pod
```

---

#### Deployment
**意味**: Podのレプリカを管理。ローリングアップデートやロールバックをサポート

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

```bash
# Deploymentを作成
kubectl apply -f deployment.yaml

# スケールアウト
kubectl scale deployment nginx-deployment --replicas=5

# イメージの更新（ローリングアップデート）
kubectl set image deployment/nginx-deployment nginx=nginx:1.22

# ロールバック
kubectl rollout undo deployment/nginx-deployment
```

---

#### Service
**意味**: Podへのネットワークアクセスを提供。ロードバランサーの役割

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: LoadBalancer
```

**Serviceのタイプ**:
- **ClusterIP**: クラスタ内部からのみアクセス可能
- **NodePort**: ノードのポートを公開
- **LoadBalancer**: クラウドのロードバランサーを作成

---

### マネージドKubernetes

#### EKS (AWS Elastic Kubernetes Service)
```bash
# EKSクラスタの作成
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 3
```

---

#### GKE (Google Kubernetes Engine)
```bash
# GKEクラスタの作成
gcloud container clusters create my-cluster \
  --num-nodes=3 \
  --zone=us-central1-a
```

---

#### AKS (Azure Kubernetes Service)
```bash
# AKSクラスタの作成
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 3 \
  --enable-addons monitoring
```

---

## 💡 クラウド設計のベストプラクティス

### 1. Infrastructure as Code (IaC)
インフラをコードで管理

**Terraform の例**:
```hcl
# main.tf
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "WebServer"
  }
}

resource "aws_s3_bucket" "assets" {
  bucket = "my-app-assets"

  versioning {
    enabled = true
  }
}
```

```bash
# インフラをプロビジョニング
terraform init
terraform plan
terraform apply
```

---

### 2. マルチリージョン・高可用性
複数のリージョンにデプロイして障害に備える

---

### 3. コスト最適化
- 未使用リソースの削除
- 適切なインスタンスタイプの選択
- スポットインスタンスの活用
- 自動スケーリングの設定

---

### 4. セキュリティ
- IAMロールでの権限管理
- VPCでのネットワーク分離
- 暗号化（保存時・転送時）
- セキュリティグループの適切な設定

---

## 🔗 関連用語

- [Docker](./docker.md) - コンテナ技術の基礎
- [CI/CD](./cicd.md) - クラウドへの自動デプロイ
- [セキュリティ](../security/) - クラウドセキュリティ

---

## 📚 参考リソース

- AWS Documentation: https://docs.aws.amazon.com/
- GCP Documentation: https://cloud.google.com/docs
- Azure Documentation: https://docs.microsoft.com/azure/
- Kubernetes Documentation: https://kubernetes.io/docs/

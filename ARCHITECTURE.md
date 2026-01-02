# Architecture Overview

## システム全体像

CreatorShield SNSは、全年齢向けコンテンツとR18コンテンツを安全に分離しながら、統一されたユーザーエクスペリエンスを提供するアーキテクチャを採用します。

## ハイレベルアーキテクチャ

```
┌─────────────────────────────────────────────────────────────┐
│                     ユーザー                                  │
│                   (Web/Mobile)                               │
└───────────────────┬─────────────────────────────────────────┘
                    │
         ┌──────────┴──────────┐
         │                     │
    ┌────▼────┐           ┌───▼────┐
    │  全年齢  │           │  R18   │
    │ ドメイン │           │ドメイン│
    └────┬────┘           └───┬────┘
         │                     │
    ┌────▼─────────────────────▼────┐
    │      Application Layer         │
    │    (Rails 8 + Hotwire)        │
    ├────────────────────────────────┤
    │    Authentication Service      │
    │  (JWT + OAuth + 年齢確認)      │
    ├────────────────────────────────┤
    │   Content Classification       │
    │  (LLM-based Moderation)       │
    ├────────────────────────────────┤
    │   Digital Signature Service    │
    │     (Ed25519 Signing)         │
    └────┬─────────────────────┬────┘
         │                     │
    ┌────▼────┐           ┌───▼────┐
    │全年齢DB  │           │ R18 DB │
    │Storage  │           │Storage │
    └─────────┘           └────────┘
```

## 主要コンポーネント

### 1. フロントエンド層

#### ドメイン分離戦略

**全年齢向けドメイン**: `creatorshield.net`
- 全年齢向けコンテンツのみ表示
- 18歳未満のユーザーもアクセス可能
- R18コンテンツへのリンクは一切表示されない

**R18専用ドメイン**: `creatorshield-adult.net` (例)
- 年齢確認を通過した18歳以上のみアクセス可能
- DNS、CDN、証明書も完全に分離
- 検索エンジンからの除外 (robots.txt)

#### 技術スタック
```ruby
# フロントエンド
- Hotwire (Turbo + Stimulus)
- または React/Vue.js (検討中)
- TypeScript
- Tailwind CSS

# モバイル
- React Native または Flutter (将来)
```

### 2. 認証・認可システム

#### 年齢確認フロー

```mermaid
graph TD
    A[ユーザー登録] --> B{年齢選択}
    B -->|18歳未満| C[身分証提出必須<br/>初期費用: 1万円]
    B -->|18歳以上| D[初期費用: 2万円]
    C --> E[身分証自動検証<br/>+ 手動レビュー]
    D --> F[決済確認]
    E --> G[アカウント作成]
    F --> G
    G --> H{R18コンテンツ<br/>アクセス希望?}
    H -->|Yes| I[追加の年齢確認<br/>+ オプトイン]
    H -->|No| J[全年齢アカウント]
    I --> K[R18アクセス許可]
```

#### 認証技術

```ruby
class User < ApplicationRecord
  # 年齢確認状態
  enum age_verification_status: {
    unverified: 0,      # 未確認
    minor: 1,           # 18歳未満（確認済み）
    adult: 2,           # 18歳以上（確認済み）
    adult_r18_enabled: 3 # R18アクセス有効
  }
  
  # JWT署名用の秘密鍵
  has_secure_token :jwt_secret
  
  # コンテンツ署名用のEd25519キーペア
  def signing_keypair
    Ed25519::SigningKey.new(self.ed25519_private_key)
  end
end
```

### 3. コンテンツ分類・モデレーション

#### 自動分類システム

```ruby
class ContentClassifier
  def classify(content)
    # LLMによる初期分類
    llm_result = OpenAI::Client.new.chat(
      parameters: {
        model: "gpt-4",
        messages: [
          {
            role: "system",
            content: classification_system_prompt
          },
          {
            role: "user",
            content: content.text_or_image_description
          }
        ]
      }
    )
    
    # 分類結果
    {
      rating: llm_result.dig("choices", 0, "message", "rating"),
      confidence: llm_result.dig("choices", 0, "message", "confidence"),
      flags: llm_result.dig("choices", 0, "message", "flags")
    }
  end
end
```

#### モデレーションフロー

```
┌─────────────┐
│  投稿受信    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ ユーザー設定 │ ← ユーザーがrating設定 (G/PG/R15/R18)
│   の確認    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ LLM自動判定  │ ← 設定とのズレをチェック
└──────┬──────┘
       │
       ▼
  ┌────┴────┐
  │ズレあり? │
  └─┬────┬──┘
    │No  │Yes
    ▼    ▼
   ┌──┐ ┌────────┐
   │OK│ │警告表示 │
   └──┘ │再分類要求│
        └─────────┘
```

### 4. デジタル署名システム

#### コンテンツ署名

```ruby
class Content < ApplicationRecord
  before_create :sign_content
  
  private
  
  def sign_content
    # コンテンツのハッシュを計算
    content_hash = Digest::SHA256.hexdigest(
      self.serialized_content
    )
    
    # ユーザーの秘密鍵で署名
    signature = user.signing_keypair.sign(content_hash)
    
    self.signature = Base64.encode64(signature)
    self.content_hash = content_hash
  end
  
  def verify_signature
    signature = Base64.decode64(self.signature)
    verify_key = Ed25519::VerifyKey.new(
      user.ed25519_public_key
    )
    
    verify_key.verify(signature, self.content_hash)
  rescue Ed25519::VerifyError
    false
  end
end
```

#### パーセプチュアルハッシュ（画像）

```ruby
class ImageContent < Content
  after_create :calculate_perceptual_hash
  
  def calculate_perceptual_hash
    # pHashアルゴリズムで画像の特徴を抽出
    phash = Phashion::Image.new(self.image_path).fingerprint
    self.update(perceptual_hash: phash)
  end
  
  def find_similar_images(threshold: 10)
    # ハミング距離で類似画像を検索
    ImageContent.where.not(id: self.id)
      .select { |img| 
        hamming_distance(self.perceptual_hash, img.perceptual_hash) < threshold
      }
  end
end
```

### 5. ストレージ層の分離

#### 全年齢コンテンツ

```yaml
# config/storage.yml
general_content:
  service: S3
  access_key_id: <%= ENV['AWS_ACCESS_KEY_ID'] %>
  secret_access_key: <%= ENV['AWS_SECRET_ACCESS_KEY'] %>
  region: us-east-1
  bucket: creatorshield-general-content
```

#### R18コンテンツ

```yaml
r18_content:
  service: S3  # またはR18対応の専門プロバイダー
  access_key_id: <%= ENV['R18_ACCESS_KEY_ID'] %>
  secret_access_key: <%= ENV['R18_SECRET_ACCESS_KEY'] %>
  region: eu-west-1  # 異なるリージョン
  bucket: creatorshield-r18-content
  # 追加のセキュリティ設定
  encryption: AES256
  public_access_block: true
```

### 6. データベース設計

#### ユーザーテーブル

```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  encrypted_password VARCHAR(255) NOT NULL,
  
  -- 年齢確認
  age_verification_status INTEGER DEFAULT 0,
  date_of_birth DATE,
  identity_document_verified_at TIMESTAMP,
  
  -- R18設定
  r18_content_enabled BOOLEAN DEFAULT FALSE,
  r18_opted_in_at TIMESTAMP,
  
  -- 署名キー
  ed25519_public_key BYTEA NOT NULL,
  ed25519_private_key_encrypted BYTEA NOT NULL,
  
  -- その他
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

#### コンテンツテーブル

```sql
CREATE TABLE contents (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT REFERENCES users(id),
  
  -- コンテンツタイプ
  content_type VARCHAR(50), -- 'text', 'image', 'video', 'audio'
  
  -- 評価・分類
  rating VARCHAR(10) NOT NULL, -- 'G', 'PG', 'R15', 'R18'
  auto_classified_rating VARCHAR(10),
  moderation_status VARCHAR(20) DEFAULT 'pending',
  
  -- 署名・ハッシュ
  signature TEXT NOT NULL,
  content_hash VARCHAR(64) NOT NULL,
  perceptual_hash BIGINT, -- 画像の場合
  
  -- 公開設定
  visibility_level INTEGER DEFAULT 0,
  -- 0: 閲覧のみ
  -- 1: コピー・保存可
  -- 2: 二次利用可（AI学習除く）
  -- 3: AI学習可（ロイヤリティあり）
  -- 4: AI学習可（ロイヤリティフリー）
  
  -- ストレージ
  storage_service VARCHAR(50), -- 'general_content' or 'r18_content'
  storage_key TEXT,
  
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);

-- インデックス
CREATE INDEX idx_contents_rating ON contents(rating);
CREATE INDEX idx_contents_user_id ON contents(user_id);
CREATE INDEX idx_contents_perceptual_hash ON contents(perceptual_hash);
```

### 7. CDN・キャッシング戦略

```
┌───────────────┐
│  Cloudflare   │ ← 全年齢コンテンツ
│   (or 他CDN)   │
└───────┬───────┘
        │
┌───────▼───────┐
│  Origin Server │
│  (全年齢)      │
└───────────────┘

┌───────────────┐
│  BunnyCDN     │ ← R18コンテンツ（R18対応CDN）
│  (or 他R18対応)│
└───────┬───────┘
        │
┌───────▼───────┐
│  Origin Server │
│  (R18専用)     │
└───────────────┘
```

### 8. 決済システム

#### 全年齢向け

```ruby
# Stripe（全年齢コンテンツの課金）
class GeneralPaymentService
  def charge(user, amount)
    Stripe::Charge.create(
      amount: amount,
      currency: 'usd',
      customer: user.stripe_customer_id
    )
  end
end
```

#### R18向け

```ruby
# R18対応決済プロバイダー（例: CCBill）
class R18PaymentService
  def charge(user, amount)
    CCBill::Payment.create(
      amount: amount,
      customer_id: user.ccbill_customer_id
    )
  end
end

# または暗号通貨
class CryptoPaymentService
  def generate_payment_address(user)
    # Bitcoin/Ethereum アドレス生成
  end
end
```

### 9. セキュリティ

#### レート制限

```ruby
# config/initializers/rack_attack.rb
Rack::Attack.throttle("req/ip", limit: 300, period: 5.minutes) do |req|
  req.ip
end

# R18コンテンツへのアクセスはより厳格に
Rack::Attack.throttle("r18/ip", limit: 100, period: 5.minutes) do |req|
  req.ip if req.path.start_with?('/r18/')
end
```

#### HTTPS強制

```ruby
# config/environments/production.rb
config.force_ssl = true
config.ssl_options = {
  hsts: { 
    expires: 1.year, 
    subdomains: true, 
    preload: true 
  }
}
```

### 10. モニタリング・ログ

```ruby
# 監査ログ
class AuditLog < ApplicationRecord
  # R18コンテンツへのアクセスを記録
  def self.log_r18_access(user, content)
    create(
      user_id: user.id,
      action: 'r18_content_access',
      content_id: content.id,
      ip_address: user.current_sign_in_ip,
      user_agent: user.current_sign_in_user_agent
    )
  end
end
```

## スケーラビリティ

### 水平スケーリング

```yaml
# docker-compose.yml (簡略版)
services:
  web:
    image: creatorshield:latest
    deploy:
      replicas: 3
  
  worker:
    image: creatorshield:latest
    command: bundle exec solid_queue:work
    deploy:
      replicas: 5
  
  postgres:
    image: postgres:16
    
  redis:
    image: redis:7
```

### 将来的な分散化

- ActivityPub対応による連合型SNS化
- IPFS/Arweaveによる分散ストレージ
- ブロックチェーンによるコンテンツ所有権の証明

## まとめ

このアーキテクチャは以下を実現します：

✅ **完全な分離**: R18と全年齢コンテンツの技術的分離
✅ **スケーラビリティ**: 将来的な成長に対応できる設計
✅ **セキュリティ**: 多層防御とデジタル署名
✅ **法的コンプライアンス**: 年齢確認と監査ログ
✅ **柔軟性**: 新しい技術への対応が容易

詳細な実装については、今後のRFCとプロトタイプで具体化していきます。

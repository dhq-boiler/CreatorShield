# Contributing to CreatorShield SNS

まず、このプロジェクトへの貢献を検討していただき、ありがとうございます！

CreatorShield SNSは、クリエイターを守るという共通の目標に向かって、様々な形での貢献を歓迎しています。

## 🌈 貢献の種類

### コードによる貢献

- 新機能の実装
- バグ修正
- パフォーマンス改善
- テストコードの追加
- リファクタリング

### コード以外の貢献

- ドキュメントの改善・翻訳
- UI/UXデザイン
- バグ報告・機能提案
- コードレビュー
- コミュニティサポート
- セキュリティ監査
- 法的アドバイス

## 🚀 始め方

### 1. 開発環境のセットアップ

```bash
# リポジトリのクローン
git clone https://github.com/[your-org]/creatorshield-sns.git
cd creatorshield-sns

# 依存関係のインストール
bundle install
yarn install

# データベースのセットアップ
rails db:setup

# 開発サーバーの起動
bin/dev
```

詳細は [DEVELOPMENT.md](DEVELOPMENT.md) を参照してください。

### 2. Issueを見つける

- [Good First Issue](https://github.com/[your-org]/creatorshield-sns/labels/good%20first%20issue) - 初心者向け
- [Help Wanted](https://github.com/[your-org]/creatorshield-sns/labels/help%20wanted) - 支援が必要なタスク
- [Discussions](https://github.com/[your-org]/creatorshield-sns/discussions) - アイデアや質問

### 3. 作業を開始する前に

大きな機能を追加する前に、必ずIssueまたはDiscussionで提案してください。重複作業を避け、方向性を確認するためです。

## 📝 Pull Requestのワークフロー

### 1. Forkとブランチ作成

```bash
# リポジトリをFork（GitHubのUIで）

# あなたのForkをクローン
git clone https://github.com/YOUR_USERNAME/creatorshield-sns.git
cd creatorshield-sns

# アップストリームを追加
git remote add upstream https://github.com/[your-org]/creatorshield-sns.git

# 機能ブランチを作成
git checkout -b feature/your-feature-name
```

### 2. コーディング

- **コーディングスタイル**: RuboCopの設定に従う
- **テスト**: 新機能には必ずテストを追加
- **コミットメッセージ**: 明確で説明的なメッセージを書く

```bash
# 良いコミットメッセージの例
git commit -m "Add digital signature verification for images

- Implement Ed25519 signature verification
- Add perceptual hash calculation for duplicate detection
- Include tests for signature validation"
```

### 3. テストの実行

```bash
# すべてのテストを実行
bundle exec rspec

# 特定のテストファイルを実行
bundle exec rspec spec/models/content_spec.rb

# RuboCopでコードスタイルをチェック
bundle exec rubocop
```

### 4. 変更をPush

```bash
# 最新のmainブランチと同期
git fetch upstream
git rebase upstream/main

# あなたのForkにPush
git push origin feature/your-feature-name
```

### 5. Pull Requestを作成

1. GitHubでPull Requestを作成
2. PRテンプレートに従って説明を記入
3. レビュアーを待つ

## ✅ Pull Requestのチェックリスト

- [ ] コードはRuboCopの基準を満たしている
- [ ] 新機能にはテストが含まれている
- [ ] すべてのテストが通過している
- [ ] ドキュメントが更新されている（必要な場合）
- [ ] コミットメッセージが明確である
- [ ] PRの説明が十分である

## 🎨 コーディング規約

### Ruby/Rails

- [Railsスタイルガイド](https://github.com/rubocop/rails-style-guide)に従う
- RuboCopの警告をゼロにする
- メソッドは短く、単一責任原則を守る

### JavaScript

- ESLintの設定に従う
- モダンなES6+構文を使用
- 必要に応じてTypeScriptを検討

### データベース

- マイグレーションは可逆的に（rollback可能）
- 本番データを考慮した設計
- インデックスを適切に追加

### テスト

- RSpecを使用
- FactoryBotでテストデータを作成
- カバレッジ80%以上を目指す

## 🐛 バグ報告

バグを発見した場合、以下の情報を含めてIssueを作成してください:

- **バグの概要**: 何が起きたか
- **再現手順**: 1. 〇〇する 2. △△する...
- **期待される動作**: 本来どうあるべきか
- **実際の動作**: 実際に何が起きたか
- **環境情報**: OS、ブラウザ、Railsバージョンなど
- **スクリーンショット**: あれば添付

## 💡 機能提案

新機能を提案する場合:

1. まず既存のIssueを検索して、重複がないか確認
2. Discussionsで議論を開始（大きな機能の場合）
3. 提案の背景、目的、実装案を明確に説明

## 🔐 セキュリティ脆弱性の報告

セキュリティ上の問題を発見した場合、**公開Issueではなく**以下に報告してください:

- Email: security@creatorshield.example.com（設定予定）
- PGP Key: [公開鍵]（設定予定）

## 📞 質問とサポート

- **一般的な質問**: [GitHub Discussions](https://github.com/[your-org]/creatorshield-sns/discussions)
- **技術的な質問**: [Stack Overflow](https://stackoverflow.com/questions/tagged/creatorshield-sns)
- **リアルタイムチャット**: [Discord](https://discord.gg/[invite-link])（準備中）

## 🏆 貢献者の認定

すべての貢献者は [CONTRIBUTORS.md](CONTRIBUTORS.md) に記載されます。また、以下の形で認定されます:

- 定期的な貢献者は「Core Contributor」として認定
- 大きな貢献にはソーシャルメディアで感謝を表明
- 年間MVPの選出（投票制）

## 📜 ライセンスへの同意

貢献することで、あなたの貢献がAGPL-3.0ライセンスの下で公開されることに同意したものとみなされます。

## 🙏 最後に

あなたの貢献が、世界中のクリエイターを守る力になります。小さな貢献も大きな貢献も、すべてが価値あるものです。

一緒に、クリエイターのための最高のSNSを作りましょう！

---

質問がある場合は、遠慮なく [Discussions](https://github.com/[your-org]/creatorshield-sns/discussions) で聞いてください。

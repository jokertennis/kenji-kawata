# Kenji Kawata / 川田 剣士

**Backend / Platform Engineer**

Go・Java・AWSを中心に、バックエンドとインフラの設計・開発に取り組んでいます。

複雑な業務要件や非機能要件を整理し、大規模データ処理、高トラフィック、障害分離、長期利用される共通基盤など、技術的な難易度が高い課題を運用可能なシステムへ落とし込むことを得意としています。

現在はバックエンド＋インフラ領域のテックリードとして、プロダクト横断の開発生産性・品質向上、AI Agentを活用した開発基盤、統合テスト・E2Eテスト基盤の整備を担当しています。

[Qiita](https://qiita.com/kenji-kawata) · [Selected Writing](#selected-writing) · [Career](#career)

## Selected Impact

| 成果 | 内容 |
|---|---|
| **約4時間 → 約30秒** | 1,000万セル規模のExcelレポート生成を高速化 |
| **最大3,000 RPSを想定** | 最大300万人への配信を要件とするアンケート基盤を設計・実装 |
| **10分2秒 → 38秒** | CIのテストジョブを約94%短縮 |
| **3分 → 20秒** | Dockerコンテナの起動時間を約89%短縮 |

## What I Do

- **Architecture Design**：トラフィック、可用性、レイテンシ、コスト、障害影響範囲を整理し、実装・運用可能な構成へ落とし込む
- **Performance Engineering**：ログ、実行時間、実行計画、データ量、計算量を基にボトルネックを特定し、アプリケーションから実行基盤まで改善する
- **Platform Engineering**：テスト、レビュー、セキュリティ検査、AI Agent活用など、複数の開発者へ効果が広がる仕組みを構築する
- **Technical Leadership**：要件整理、非機能要件、見積もり、タスク設計、コードレビュー、設計ワークショップまで一貫して担当する

## Selected Work

<details>
<summary><strong>大規模Excelレポート生成：1,000万セルを約4時間から約30秒へ</strong></summary>

### Context

Snowflakeから取得したデータをExcelテンプレートへ書き込み、最大2,000万セル規模のレポートを生成する機能を開発しました。大量データ処理によるOOMや異常終了を、Webサービス全体へ波及させない構成も必要でした。

### Design & Implementation

- 最終要素数を見積もったスライスの事前確保
- two-pointer法による、ソート済みデータの`O(m+n)`マージ
- 不要なソートの排除
- Excelize StreamWriterの制約を満たす書き込み順序の事前解決
- レポート生成依頼のキュー管理
- 1ジョブにつき1コンテナを動的に起動する障害分離

### Result

1,000万セル規模の生成時間を約4時間から約30秒へ短縮しました。生成処理をWebアプリケーションから分離し、OOMや異常終了の影響をジョブ単位に限定しました。最大約100件の生成依頼を受け付け、個別ジョブとして処理できる構成へ拡張しています。

**Role:** 要件整理、非機能要件、バックエンド設計・実装、AWS実行基盤、性能改善  
**Tech:** Go / AWS / Snowflake / Excelize / Docker

</details>

<details>
<summary><strong>最大300万人・3,000 RPSを想定したアンケート基盤</strong></summary>

### Context

配信直後のスパイクアクセスを想定しながら、アンケート側と既存プロダクトの障害影響範囲を分離する必要がありました。

### Design & Implementation

- API Gateway＋Lambdaによる閲覧・回答API
- CloudFront＋S3による静的ページとアンケート定義の配信
- 期限付きトークンによる閲覧対象の制限
- DynamoDBのアクセスパターン、PK・SK・GSI設計
- 集計更新のホットキーを避けるwrite sharding
- Firehose、S3、Lambda、Snowflakeによる非同期データ連携
- 既存プロダクト、アンケート配信、回答処理、分析基盤の障害境界を分離

### Result

最大300万人への配信、ピーク3,000 RPS、可用性99.9%という設計要件に対し、トラフィック、データ保存、分析連携、障害分離を一貫して考慮したアーキテクチャを構築しました。

**Role:** Epic Owner、要件整理、コスト見積もり、バックエンド設計・実装、AWSインフラ設計・実装  
**Tech:** Go / API Gateway / Lambda / CloudFront / S3 / DynamoDB / Firehose / Snowflake

</details>

<details>
<summary><strong>複数の分析機能で約2年間利用される動的フォーム共通基盤</strong></summary>

### Context

顧客ごとに保有するデータ項目や分析条件が異なる一方、従来は画一的な入力画面しか提供できませんでした。各機能がフォームと問い合わせ処理を個別実装すると、重複と変更コストが増える状態でした。

### Design & Implementation

- 入力フォームを単一選択、複数選択、数値範囲、期間、マスタ参照などへ分類
- 変化する振る舞いだけをInterfaceとして分離
- 画面表示用モデルと集計処理用モデルを分離
- 共通基盤への定義追加によって、フォームと問い合わせ条件を拡張できる構成

### Result

複数の分析機能・複数の開発者が利用する共通基盤として定着しました。約2年間、基盤全体を作り直す大規模変更を行わず、既存の拡張ポイントへ新しいフォームや処理を追加する形で開発を継続しています。

**Role:** 要件整理、共通モデル設計、バックエンド設計・実装  
**Tech:** Go / TypeScript / Vue.js / Snowflake

</details>

<details>
<summary><strong>プロダクト横断の開発生産性・品質基盤</strong></summary>

バックエンド＋インフラ領域のテックリードとして、約10名のProduct Engineerを支援するPlatform Engineeringに取り組んでいます。

- PRの差分と変更対象をAI Agentが解析し、変更リスクに応じてレビュー経路を振り分けるセルフマージ判定
- 実DBへ接続する統合テスト環境と、AI Agentが実装・テスト・修正を一連で行うためのルール整備
- AIによるコード固有のリスク検査とDependabotによる既知脆弱性検査
- マイクロサービスを横断するゴールデンテスト型E2E基盤
- DDDを軸とした設計ワークショップ
- 1年以上、隔週で継続するバックエンド／システム設計勉強会

個人の実装速度だけでなく、開発組織全体が安全に速く変更できる状態をつくることを重視しています。

</details>

<details>
<summary><strong>OPTiM Storeリプレイスと開発環境改善</strong></summary>

複雑な多段商流、買い切り・月額・年額商品、商品ごとに異なるプロビジョニングを扱うマーケットプレイスのリプレイスへ、バックエンドエンジニアとして参画しました。

- Java 17、Spring Boot、jOOQを用いたマイクロサービスの設計・実装
- DDDとオニオンアーキテクチャを用いた、ドメインロジックと外部依存の分離
- 境界値・同値分割を意識した請求計算のテスト
- CIテストジョブを10分2秒から38秒へ短縮
- コンテナ起動時間を3分から20秒へ短縮
- MySQLの実行計画を用いたクエリ・インデックス調査
- レビュー観点を記事と社内説明会へ展開し、新規参画者の立ち上がりを支援

**Tech:** Java 17 / Spring Boot / jOOQ / MySQL / Docker / GitLab CI/CD / Kubernetes / Terraform / Datadog

</details>

## Leadership

- **Platform Engineer / Tech Lead**：約10名のProduct Engineerに対し、バックエンド・インフラ・品質・開発基盤を横断して支援
- **Epic Owner**：PdMとの要件整理、非機能要件、優先順位、見積もり、進捗管理、コードレビューを担当
- **Knowledge Sharing**：DDDワークショップと、隔週のバックエンド／システム設計勉強会を1年以上継続

## Career

| 期間 | 会社・役割 |
|---|---|
| 2026年4月〜現在 | 株式会社GROWTH VERSE — Platform Engineer / バックエンド＋インフラ テックリード |
| 2023年11月〜2026年4月 | 株式会社GROWTH VERSE — バックエンドエンジニア兼Epic Owner |
| 2022年〜2023年10月 | 株式会社オプティム — OPTiM Storeリプレイスのバックエンド設計・開発 |

## Tech Stack

| Area | Technologies |
|---|---|
| Languages | Go / Java / TypeScript |
| Backend | Spring Boot / jOOQ / REST API / Microservices / DDD |
| Cloud & Infrastructure | AWS Lambda / API Gateway / S3 / CloudFront / Firehose / Docker / Kubernetes / Terraform |
| Data | MySQL / DynamoDB / Snowflake |
| Quality & Operations | GitLab CI/CD / Datadog / Test Automation / E2E Testing / Dependabot |

技術を列挙することより、要件・制約・運用条件に応じて選定理由とトレードオフを説明できることを重視しています。

## Selected Writing

- [1,000万件のExcelレポート生成処理を約4時間から約30秒に高速化](https://growth-verse.hatenablog.jp/entry/2025/04/30/132737)
- [大量データのExcel出力でSetCellValueを選択した理由](https://growth-verse.hatenablog.jp/entry/2025/01/28/151255)
- [CIの自動テストのjobを10分2秒から38秒へ短縮](https://qiita.com/kenji-kawata/items/6fc2846918cfbde33e3d)
- [Dockerコンテナの起動時間を3分から20秒へ短縮](https://qiita.com/kenji-kawata/items/fceba7b8cc7c3dabac21)

その他の記事は[Qiita](https://qiita.com/kenji-kawata)にまとめています。

## Interests

Senior Backend Engineer、Tech Lead、Platform Engineerとして、次のような課題に関心があります。

- 大規模データ処理や高トラフィックを扱うバックエンド
- 複雑な業務ドメインのモデリングとアーキテクチャ設計
- プロダクトの要件整理から実装・改善までを一貫して担当できる開発
- 複数チームへ効果が広がる開発基盤・品質基盤


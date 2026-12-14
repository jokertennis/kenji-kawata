# Kenji Kawata / 川田 剣士

**Backend / Platform Engineer**

Go・Java・AWSを中心に、バックエンドとインフラの設計・開発に取り組んでいます。

複雑な業務要件や非機能要件を整理し、大規模データ処理、高トラフィック、障害分離、長期利用される共通基盤など、技術的な難易度が高い課題を運用可能なシステムへ落とし込むことを得意としています。

現在はバックエンド＋インフラ領域のテックリードとして、Claude Codeを活用したAI Agent、リスクベースのレビューフロー、統合テスト・E2Eテスト基盤など、プロダクト横断の開発生産性・品質向上に取り組んでいます。

[Qiita](https://qiita.com/kenji-kawata) 

## Selected Impact

| 成果 | 内容 |
|---|---|
| **約4時間 → 約30秒** | 1,000万セル規模のExcelレポート生成を高速化 |
| **最大300万人への配信規模** | 配信対象規模を前提に、顧客ごとの期限付きトークンとデータ保存を設計 |
| **最大3,000 RPSの閲覧負荷** | 配信直後のスパイクアクセスを想定したアンケート閲覧基盤を設計・実装 |
| **PostgreSQL 14 → 17** | 年間約390万円の延長サポート料金を回避。4サービスが共有するAuroraを顧客への影響なくアップグレード（dev・qa・stg・demoで実施、prodは手順書化） |
| **10分2秒 → 38秒** | CIのテストジョブを約94%短縮 |
| **3分 → 20秒** | Dockerコンテナの起動時間を約89%短縮 |
| **Claude Code × AI Agent** | リスク判定、統合テスト、コードスキャンを開発フローへ組み込み |

## What I Do

- **Architecture Design**：トラフィック、可用性、レイテンシ、コスト、障害影響範囲を整理し、実装・運用可能な構成へ落とし込む
- **Performance Engineering**：ログ、実行時間、実行計画、データ量、計算量を基にボトルネックを特定し、アプリケーションから実行基盤まで改善する
- **Platform Engineering**：Claude Codeを活用したAI Agent、テスト、レビュー、セキュリティ検査など、複数の開発者へ効果が広がる仕組みを構築する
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
<summary><strong>AIMSTAR内で生成レポートを共有するメール配信基盤</strong></summary>

### Context

レポート機能で生成したファイルを、Gmailなどの外部メールサービスを介さず、AIMSTAR内からメールで共有できる機能を開発しました。レポートの送信機能だけでなく、受信者が生成済みレポートへ安全にアクセスする仕組み、送信ドメインの認証、メール配信を支えるAWSインフラまで一貫して設計する必要がありました。

### Design & Implementation

- Epic Ownerとして、機能要件・非機能要件の整理、タスク設計、インフラコストの見積もりを担当
- メール作成・送信など、レポートメール機能のバックエンド全般を設計・実装
- Amazon SES、SNS、Lambdaの連携をTerraformで設計・構築
- SES Configuration Setを作成し、メール配信基盤の設定をコード化
- SPF、DKIM、DMARCを設定し、送信ドメインを認証する仕組みをTerraformで構築
- 受信者が生成済みレポートへアクセスするための署名付きURLを発行するLambdaを実装
- 想定するメール配信量からAWSインフラコストを試算

### Result

レポートの生成からメールによる共有までをAIMSTAR内で完結できる機能を構築しました。送信ドメイン認証、メール配信、署名付きURLの発行をAWS上で連携させ、Terraformによって再現可能なインフラとして管理しました。また、実装前に想定配信量を基にコストを試算し、機能要件だけでなくセキュリティと運用コストを含めて設計しました。

**Role:** Epic Owner / バックエンドエンジニア / インフラエンジニア  
**Tech:** Amazon SES / SNS / Lambda / Terraform / SPF / DKIM / DMARC 

</details>

<details>
<summary><strong>Aurora PostgreSQL 14→17：コスト削減のためのメジャーアップグレードを方針整理から推進</strong></summary>

### Context

4つのマイクロサービスが共有するAurora PostgreSQL 14系の標準サポート終了が近づき、そのままでは延長サポート料金が発生する状況でした。お客様が日常的に利用している環境も含まれるため、コストを削減しつつ、お客様への影響を最小限に抑えてアップグレードを進める必要がありました。

### Design & Implementation

- アップグレード方式とダウンタイム、切り戻し時の影響範囲を整理した複数案を作成し、CSと方針の合意を取得
- お客様への影響に応じて環境ごとに方式を使い分け、開発環境はin-place、お客様が利用する環境はBlue/Green Deploymentsでアップグレード
- 切り替え後に問題が起きた場合に備え、新環境から旧環境へ逆向きの論理レプリケーションを用意し、データを保ったまま旧バージョンへ戻せる経路を確保
- 方針整理から手順書作成、関係者への共有、作業の実施までを一貫して推進

### Result

dev・qa・stg・demo環境で、お客様への影響なく14系から17系へのアップグレードを完了し、延長サポート料金の発生を防ぎました。回避した料金は、4環境で年間約390万円（延長サポートの3年目は年間約780万円）と試算しています。prod環境については、これらの環境での実施結果を反映した手順書をまとめました。

参考として、prod環境も同じ条件で試算すると、年間約470万円（3年目は年間約940万円）の延長サポート料金がかかる見込みです。

※ 試算：直近30日の平均ACU（dev・qa・stg・demoの合計 約29 ACU、prod 約35 ACU）× 東京リージョンのAurora Serverless v2延長サポート料金（1・2年目 0.102ドル / ACU時間、3年目 0.204ドル）× 8,760時間。1ドル150円で換算。

**Role:** 方針整理、CS・関係者との合意形成、dev・qa・stg・demoでの作業の実施、prodの手順書作成  
**Tech:** Aurora PostgreSQL / RDS Blue/Green Deployments / Logical Replication / Terraform

</details>

<details>
<summary><strong>配信対象最大300万人・閲覧ピーク3,000 RPSを要件としたアンケート基盤</strong></summary>

### Context

複数テナントを合計して最大300万人へアンケートURLを配信する要件があり、顧客ごとに一意な期限付きトークンを発行・管理する必要がありました。一方、配信直後のアンケート閲覧では最大3,000 RPSのスパイクアクセスを想定していました。さらに、アンケート側と既存プロダクトの障害影響範囲を分離する必要がありました。

### Design & Implementation

- API Gateway＋Lambdaによる閲覧・回答API
- CloudFront＋S3による静的ページとアンケート定義の配信
- シナリオ・顧客・アンケートの組み合わせごとに発行する期限付きトークンによる閲覧対象の制限
- DynamoDBのアクセスパターン、PK・SK・GSI設計
- 集計更新のホットキーを避けるwrite sharding
- Firehose、S3、Lambda、Snowflakeによる非同期データ連携
- 既存プロダクト、アンケート配信、回答処理、分析基盤の障害境界を分離

### Result

最大300万人への配信要件に対しては、顧客単位のトークンと配信から分析連携までのデータを管理できる構成を設計しました。閲覧ピーク3,000 RPSと可用性99.9%の目標に対しては、API Gateway＋LambdaとCloudFront＋S3を組み合わせ、閲覧負荷を既存プロダクトから分離した基盤を構築しました。

**Role:** Epic Owner、要件整理、コスト見積もり、バックエンド設計・実装、AWSインフラ設計・実装  
**Tech:** Go / API Gateway / Lambda / CloudFront / S3 / DynamoDB / Firehose / Snowflake

</details>

<details>
<summary><strong>最大6軸のクロス集計を実現する座標設計と動的SQL生成</strong></summary>

### Context

顧客データに対し、縦軸・横軸をそれぞれ最大3本、合計最大6軸まで組み合わせ、購入者数、平均購入金額、LTV、購入率など15種類以上の集計値を表示するクロス集計機能を開発しました。実行ごとに軸数と各軸のカテゴリ数が変わる多次元データを2次元表として表現し、各セルを一意に特定する必要がありました。また、ユーザーが選択したセルから元の軸条件を復元し、その条件に該当する顧客をセグメントとして保存できることが求められました。

### Design & Implementation

- 各軸のカテゴリ数を基数とするmixed-radix方式を採用し、複数軸の組み合わせを一意な整数へ符号化
- 縦軸と横軸でそれぞれ座標を算出し、1つのセルIDとして管理
- セル番号を各軸のカテゴリ数で順に割り、商と余りから元の軸条件を復元する逆算処理を実装
- 母集団、縦軸、横軸、集計値、分類条件を独立した生成部品へ分解したSnowflake向けSQLビルダーを設計
- 購入者数、平均購入金額、購入率、LTVなど15種類以上の集計式と、ゼロ除算・NULL処理を実装
- SQLの軸列順とmixed-radixで利用する軸順を一致させ、集計結果と画面上のセル座標のずれを防止
- サーバー側で定義した軸・集計値の部品だけを組み合わせ、許可していない構文が生成されにくい構成を採用

### Result

軸数と各軸のカテゴリ数が変化する最大6次元の集計結果を、2次元表のセルへ一意にマッピングできる仕組みを構築しました。同じ座標体系を表示とセグメント抽出の両方で利用することで、ユーザーが選択したセルと抽出条件のずれを防ぎました。また、軸や集計値を独立した部品として管理し、新しい分析項目を既存のSQLビルダーへ追加できる構成としました。

**Role:** Epic Owner / バックエンド設計・実装 / Snowflake向けSQL設計  
**Tech:** Go / Snowflake / SQL / Mixed-radix Encoding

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
<summary><strong>Claude Codeを活用したAI Agent・品質基盤</strong></summary>

### Context

AI駆動開発によってコード変更量が増える一方、すべての変更を同じレビューフローへ通すことによる待ち時間と、人手だけではバグ・セキュリティリスクを網羅しにくいことが課題でした。また、既存のテストはMockを利用したUnit Testが中心で、実DBやマイクロサービス間連携の確認を手動作業へ依存していました。

### Design & Implementation

- Claude Codeを利用し、PRの差分と変更対象から変更リスクを判定するAI Agentを構築
- 低リスクの変更だけをセルフマージ候補とし、重要ロジックや影響範囲の大きい変更は人によるレビューを必須とするルールを実装
- テストケースの考え方、テストコードの作成・実行方法をClaude CodeのSkillとして定義
- 実DBへ接続する統合テストを、AI Agentが実装・実行・修正する開発フローへ統合
- Claude CodeのDynamic Workflowsを利用し、リポジトリ全体から潜在的なバグやセキュリティリスクを抽出するコードスキャンツールを内製
- Dependabotによる依存ライブラリの既知脆弱性検査と役割を分担
- マイクロサービスを横断するゴールデンテスト型E2E基盤を構築

### Result

低リスクな変更ではレビュー待ちを減らし、人によるレビューを高リスクな変更へ集中させるフローを整備しました。また、実DBを含むリグレッションテストとサービス横断のE2Eテストを自動化し、Claude Codeによる継続的なコードスキャンでは、リリース前に重大な問題候補を検知できる検査フローを構築しました。

**Role:** Platform Engineer / バックエンド＋インフラ テックリード  
**Scope:** 約10名のProduct Engineerを支援するプロダクト横断基盤  
**Tech:** Claude Code / Dynamic Workflows / AI Agent Skills / Dependabot / Integration Testing / E2E Testing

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

## Speaking

### GolangプロジェクトをDDDで開発してみた！

**golang.tokyo #35 〜カンファレンス後夜祭！〜 / LT / 2024年6月**

Go Conference 2024の1週間後に開催されたコミュニティLTイベントで、Goで開発した給与管理システムを題材に、DDDの設計と実装について発表しました。

- Value Object、Entity、Aggregate、RepositoryのGoでの実装
- ドメインモデル貧血症を避け、モデルへ性質と振る舞いを持たせる設計
- 固定データと個別データのモデル分割を見直し、共通モデルとして扱ったドメインモデリングの事例

Event URL:https://golangtokyo.connpass.com/event/317973/
Slides:https://docs.google.com/presentation/d/19OqSL75SX6QzVrqgkWO3srvs_PeE731J/edit?usp=sharing

## Career

| 期間 | 会社・役割 |
|---|---|
| 2026年4月〜2026年12月 | 株式会社GROWTH VERSE — Platform Engineer / バックエンド＋インフラ テックリード |
| 2025年4月〜2026年3月 | 株式会社GROWTH VERSE — バックエンドエンジニア兼Epic Owner（AWSインフラの設計・実装を兼任） |
| 2023年11月〜2025年3月 | 株式会社GROWTH VERSE — バックエンドエンジニア兼Epic Owner |
| 2022年〜2023年10月 | 株式会社オプティム — OPTiM Storeリプレイスのバックエンド設計・開発 |

## Tech Stack

| Area | Technologies |
|---|---|
| Languages | Go / Java |
| Frameworks & Libraries | Spring Boot / Gin / Excelize |
| Backend & Architecture | REST API / RDB / Microservices / DDD / Event-driven Architecture / Distributed System |
| Databases & Analytics | MySQL / PostgreSQL (Aurora) / MongoDB / DynamoDB / Redis / Snowflake |
| AWS | Lambda / API Gateway / S3 / CloudFront / Firehose / SES / SNS / SQS / RDS / EventBridge |
| Email Delivery & Security | SES Configuration Sets / SPF / DKIM / DMARC |
| Infrastructure & Operations | Docker / Terraform / GitLab CI/CD / Datadog / NewRelic |
| AI-assisted Development | Claude Code / Dynamic Workflows / AI Agent Skills / AI-based Code Scanning |
| Quality & Security | Test Automation / Integration Testing / E2E Testing / Dependabot |

## Selected Writing

| Article | Focus |
|---|---|
| [1,000万件のExcelレポート生成処理を約4時間から約30秒に高速化](https://growth-verse.hatenablog.jp/entry/2025/04/30/132737) | Go / アルゴリズム / メモリ・性能最適化 |
| [Goで迷わないための設計指針：composition・embedding・interfaceの使い分け](https://qiita.com/kenji-kawata/items/4333ec1f994d5db2b183) | Go / ソフトウェア設計 |
| [RDB理解者向けのDynamoDB入門記事](https://qiita.com/kenji-kawata/items/06db3e606b66b85b98ab) | DynamoDB / データモデリング / コスト設計 |
| [キャッシュを超えて理解するRedisの仕組みと設計判断](https://qiita.com/kenji-kawata/items/c9060492737d6de57175) | Redis / データ構造 / ストレージ選定 |
| [Saga Patternに関してGolangでまとめてみた！](https://qiita.com/kenji-kawata/items/a2f9cbb52d68edd4c0dc) | Go / 分散トランザクション / マイクロサービス |
| [dockerコンテナの起動時間を3分から20秒まで縮めることに成功した経験談](https://qiita.com/kenji-kawata/items/fceba7b8cc7c3dabac21) | Docker / ボトルネック調査 / 性能改善 |

その他の記事は[Qiita](https://qiita.com/kenji-kawata)にまとめています。

## Interests

Senior Backend Engineer、Tech Lead、Platform Engineerとして、次のような課題に関心があります。

- 大規模データ処理や高トラフィックを扱うバックエンド
- 複雑な業務ドメインのモデリングとアーキテクチャ設計
- プロダクトの要件整理から実装・改善までを一貫して担当できる開発
- 複数チームへ効果が広がる開発基盤・品質基盤

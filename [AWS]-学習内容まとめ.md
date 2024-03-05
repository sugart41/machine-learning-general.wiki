# 0. AWS学習ロードマップ
- AWS学習ロードマップ: [リンク](https://qiita.com/KurokawaKouhei/items/3836802fc3a0286f668f)
- AWSサービス別資料集: [リンク](https://aws.amazon.com/jp/events/aws-event-resource/archive/?cards.sort-by=item.additionalFields.SortDate&cards.sort-order=desc&awsf.tech-category=tech-category%23compute&awsm.page-cards=1)
# 1. 基礎
- AWS責任共有モデル： [リンク](https://aws.amazon.com/jp/compliance/shared-responsibility-model/)
    - AWS側: ハード(コンピューティング/ストレージ/データベース/ネットワーク), ソフトウェア
    - ユーザ側: 暗号化(クライアント側データ/サーバ側データ/ネットワークトラフィック), OS/ネットワーク/ファイアウォール構成, プラットフォーム/アプリ/IDアクセス管理/顧客データ
- パブリックサービス/プライベートサービス
    - AWSドキュメント: [リンク](https://aws.amazon.com/jp/compare/the-difference-between-public-cloud-and-private-cloud/)
    - 概要説明サイト: [リンク](https://www.openupitengineer.co.jp/column/awsengineer/1429)
    - Youtube: [リンク](https://www.youtube.com/watch?v=dmTzY3zpoi0&list=PL2nCE2iR-lpm7XFAJR0ngD1rkheHgX_0b&index=6)
- クラウドコンピューティング 6つの長所: [リンク](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)
- ★ Well-Architected-Framework: [リンク1](https://dev.classmethod.jp/articles/aws-well-architected-guide/),  [リンク2](https://qiita.com/Nikk0r0/items/482d0d6d0919f88ebd8f)
- 3層アーキテクチャ: [リンク](https://www.ibm.com/jp-ja/topics/three-tier-architecture)
- ★ バックアップ戦略: [リンク](https://aws.amazon.com/jp/blogs/news/top-10-security-best-practices-for-securing-backups-in-aws/)
- タグ戦略: [リンク1](https://qiita.com/zumax/items/6fcecf3b6d996e4fbc0f), [リンク2](https://dev.classmethod.jp/articles/aws-tagging-basic/)
- AWS Cost Explorer: [リンク1](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/ce-what-is.html), [リンク2](https://tenshoku-careerchange.jp/column/3638/), [スライド1](https://pages.awscloud.com/rs/112-TZM-766/images/20200129_BlackBelt_CostExplorer.pdf)
- 請求アラート: [リンク1](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html), [リンク2](https://zenn.dev/mn87/articles/ec5a57228c491c), [リンク3](https://note.alhinc.jp/n/ncb72772312e8)

# 2. ネットワーク / コンテンツ配信
## 2.1 VPC
- VPC基本: [リンク](https://en-junior.com/vpc/#index_id2)
    - VPC: AWSで作業するための自分専用の土地 (同一VPC内は通信可能, VPCはリージョンサービス)
    - サブネット: VPCを更に細かい区画に分類(サブネットはAZサービス)
    - インターネットゲートウェイ: (パブリック)サブネットとインターネットを通信するための門
    - NATゲートウェイ: (プライベート)サブネットからインターネットへ通信ができるようにするために、(パブリック)サブネットに設置する門。プライベートサブネットから要求した通信の返信のみしか外からは受け付けないためセキュリティ的に安全度が高い。
    - セキュリティグループ: EC2インスタンスなどサービスに対して設定する。通信して良い相手か確認する。(許可設定が可能)
    - ネットワークACL: サブネットに対して付与する。通信して良い相手か確認する。(拒否設定/許可設定共に可能)
- ルートテーブル: [概要リンク1](https://en-junior.com/routetable/), [概要リンク2](https://and-engineer.com/articles/YNAgFhMAAPVEJWdD), [ドキュメント](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Route_Tables.html)
- インターネットゲートウェイ/NATゲートウェイ: [リンク](https://ops.jig-saw.com/tech-cate/aws_gateway)
    - NATゲートウェイ/冗長性→複数のアベイラビリティゾーンにリソースがある場合は、アベイラビリティゾーンごとにNATゲートウェイを作成する方が冗長性あり。1つのAZが倒れても平気なように。
    - NATゲートウェイ/ElasticIP: NATゲートウェイ作成時に割り当てたElasticIPがあり、それでIPアドレスを識別する。
- ★セキュリティグループ/ネットワークACL: [リンク](https://en-junior.com/security-group/)
- VPCピアリング: [リンク](https://dev.classmethod.jp/articles/handson-vpc-peering/), [ハンズオン](https://dev.classmethod.jp/articles/try-vpc-peering/)
- ★AWS ENI: [リンク](https://tenshoku-careerchange.jp/column/548/)
- VPCエンドポイント: [リンク1](https://dev.classmethod.jp/articles/aws-vpcendpoint-privatelink-beginner/), [リンク2](https://qiita.com/miyuki_samitani/items/9d9f7a0c417cb75a6c85), [リンク3](https://qiita.com/charita/items/fe94680133419a03aade)
- VPCフローログ: [リンク1](https://www.sunnycloud.jp/column/20221115-01/), [リンク2](https://dev.classmethod.jp/articles/try-vpc-flow-logs/)

## 2.2 ELB
- AWS資料: [リンク](https://pages.awscloud.com/rs/112-TZM-766/images/AWS-Black-Belt_2023_Elastic-Load-Balancing_0525_v1.pdf)
- ELB(ALB/NLB): [リンク1](https://www.sunnycloud.jp/column/20221109-01/), [リンク2](https://www.stylez.co.jp/aws_columns/explain_aws_services_that_are_difficult_to_differentiate/what_is_the_difference_between_alb_and_elb/)
- ターゲットグループ/リスナー: [リンク](https://zenn.dev/taiki_asakawa/books/dfc00287d5b8c7/viewer/a9d77b)
    - ターゲットグループ: ロードバランシングする対象群のことを指す。ターゲットに対してどのようにリクエストを振り分けるかというルーティンのアルゴリズムなどが設定可能。
    - リスナー: ELBで受信するプロトコルやポート、ELBからインスタンスに連携するプロトコルやポートを設定可能。
- ★ パスベースルーティング: [リンク](https://www.akahige-life.com/alb-path-based-routing/)
    - 指定されたパスへ送る機能?
- スティッキーセッション: [リンク](https://qiita.com/miyuki_samitani/items/6622d0a77723f9cac53b)
- HTTPSリダイレクト: [リンク](https://techblog.cartaholdings.co.jp/entry/archives/8244)
    - リダイレクト: ウェブサイトの移設などでドメイン変更をする際に、旧ドメインから新ドメインにリダイレクトすることがある。それをELBで実現する機能。
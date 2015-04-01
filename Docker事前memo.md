# Docker事前memo

### やること
* Dockerを使って開発環境、本番環境を簡単に構築  
* Rails、DB(PostgreSQL)、Web/APサーバ、cordovaを自動インストール

### OS
基本的にLinuxであればOKだが2014年以降はDockerに特化した軽量OSが登場。代表的なものは以下の３つ。
* Core OS  
  →Chrome OSから派生。Dockerに最適化したOSを目指して作られたが、最近はDockerと袂を分かち独自のコンテナ実行エンジン「Rocket」を開発。今後もDockerのサポート自体は続けるようだがどうなるかは不明。
* Project Atomic  
  →Red Hat系OS上でDockerを安定稼動させる目的で作られた。Red HatとCent OSで今のところ異なる路線をとっており、Red Hatは商用稼動を見据えた安定稼動を目指すが、Cent OSはkubernetesを取り入れるなど、Dockerの拡大路線に追従する動きあり。
* Snappy Ubuntu Core  
  →Ubuntuベース。最も軽いOS。

参考．Docker向けの軽量Linux OS 主要3種を比較する  
http://thinkit.co.jp/story/2015/03/06/5672  
参考．kubernetes ←Googleが提供するDockerオーケストレーションツール（今はいらない）
http://kubernetes.io/

### AWS + Docker
* AWS Elastic Beanstalk  
  →AWSにアプリをデプロイするサービス。ローカルのIDE環境やGitリポジトリ、AWSマネジメントコンソールからアップロード可能。
追加料金なし
* Amazon EC2 Container Service  
  →複数のEC2インスタンス上のDockerコンテナ向けオーケストレーションサービス。2015年4月現在無料プレビュー版を利用可能。（今はいらない）  
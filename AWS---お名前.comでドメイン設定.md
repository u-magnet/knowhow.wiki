## 設定イメージ

AWS EC2インスタンス Global IP  
　　　　　　　　　　　　↕  
AWS EC2インスタンス Elastic IP  
　　　　　　　　　　　　↕  
お名前.com　　　　　DNSレコード設定  
　　　　　　　　　　　　↕  
お名前.com　　　　　取得したドメイン  


## 手順

1. AWSでEC2インスタンスをlaunchする(ここはググって下さい)
2. 80番ポートを開ける
  * EC2DashBoard→NETWORK&SECURITY→SecurityGroup→CreateSecurityGroup→InboundタブでEdit→HTTP/TCP/80/Anywhereを設定
3. AWSでElasticIPを取得する
  * EC2DashBoard→NETWORK&SECURITY→ElasticIPs→AllocateNewAddress
4. 2のElasticIPの設定で、1のEC2インスタンスと紐付ける
  * EC2DashBoard→NETWORK&SECURITY→ElasticIPs→AssociateAddress→1のEC2インスタンスのIDを選択
5. お名前.comでドメインを取得
6. 取得したドメインと、AWS ElasticIPを紐付ける
  * ドメインNaviログイン→「ドメイン設定」タブ→DNS関連機能の設定→ドメインを選択→「DNSレコード設定を利用する」→ホスト名は空のままValueにElasticIPを入力
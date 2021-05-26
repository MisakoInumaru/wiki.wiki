# Azure Web App
## 概要
REST APIおよびモバイルバックエンドをホストするための HTTP ベースのサービス。
## App Service プラン
### Free, Shared
他のユーザのアプリと同じ Azure VM 上でアプリを実行する。  
リソースはスケールアウトできない。

### Basic, Standard, Premium v2, Premium v3
専用の Azure VM 上で実行する。  
同じ App Service プラン内のアプリのみが同じコンピューティングリソースを共有する。  
レベルが高いほど、スケールアウトに使用できる VM インスタンスが多くなる。

### Isolated, Isolated v2
専用の Azure 仮想ネットワーク上で専用の Azure VM が実行する。  
最大のスケールアウト機能を提供する。

## 使い方
#### インスタンス間でディレクトリをマウントして共有したい
`WEBSITES_ENABLE_APP_SERVICE_STORAGE` をtrueに設定する。

# Azure Resource Manager(ARM) テンプレート
## 概要
インフラストラクチャの手法をJSONで定義する。
## 記述方法
`resourceGroup().location`  
リソースをデプロイする場所を指定する。

# Azure Container Registory
##  概要
Docker レジストリ サービス

## Role

|ロール/アクセス許可|Resource Manager へのアクセス|レジストリの作成/削除|イメージのプッシュ|イメージのプル|イメージ データを削除する|ポリシーの変更|イメージの署名|
|---|---|---|---|---|---|---|---|
|Owner         |X|X|X|X|X|X| |
|Contributor   |X|X|X|X|X|X| |
|Reader        |X| | |X| | | |
|AcrPush       | | |X|X| | | |
|AcrPull       | | | |X| | | |
|AcrDelete     | | | | |X| | |
|AcrImageSigner| | | | | | |X|

# Azure Security Center
## 概要
統合インフラストラクチャ セキュリティ管理システムです。  
クラウド内とオンプレミス上のハイブリッド ワークロード全体を保護することができる。

### Just-In-Time(JIT)
VM へのインバウンド トラフィックをロックダウンすることができる。

# Azure Monitor
## ログの送信先・条件
* Log Analytics ワークスペース
  * 監視対象のリソースと同じリージョンにする必要はない
* Event Hubs
  * Event Hubs にストリーミングするには、管理、送信、リッスンの各アクセス許可が必要
  * ストリーミングを含めるように診断設定を更新するには、その Event Hubs の承認規則に対する ListKey アクセス許可が必要
  * イベント ハブ名前空間は、リソースがリージョン別の場合、監視対象のリソースと同じリソースにする必要がある
* Azure Storage アカウント
  * ストレージ アカウントは、リソースがリージョン別の場合、監視対象のリソースと同じリソースにする必要がある
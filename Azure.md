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

# Azure Resource Manager(ARM) テンプレート
## 概要
インフラストラクチャの手法をJSONで定義する。
## 記述方法
`resourceGroup().location`  
リソースをデプロイする場所を指定する。

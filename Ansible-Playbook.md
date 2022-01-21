#### block
複数のタスクを一つにまとめる

#### file
ファイルやディレクトリの作成、属性の設定を行う  
https://docs.ansible.com/ansible/latest/collections/ansible/builtin/file_module.html
* path: 対象のファイルパスを指定する
* src: リンク先のパスを指定する(state=link時)
* state:
  * absent: ディレクトリの場合は再帰的に削除、シンボリックリンクはリンクを削除する
  * directory: 中間ディレクトリが存在しない場合は作成する
  * link: シンボリックリンクを作成または変更する

#### ignore_errors
エラーが発生しても無視する

#### loop
loopで定義した値はタスク内で{{ item }}として受け取れる

#### meta
Ansibleの内部実行などに影響を与える(ある処理をいますぐさせたいとか？)  
https://docs.ansible.com/ansible/2.9_ja/modules/meta_module.html
* flush_handlers: これまでに通知された全てのhandlerを実行する

#### notify
handlersで定義したタスクを自動で実行する

##### register
結果を格納する  
プロパティを使用して、結果を確認することができる  
https://qiita.com/tiibun/items/02897ef788d21f3f05e0

#### stat
ファイル・ディレクトリの存在を確認する

#### service
serviceコマンドを実行する  
https://qiita.com/moiwa/items/c320c7073a7ef086c5c9  
* enabled: マシン起動時に自動起動させるかを定義する  
* state
  * started: サービスを開始する
  * stopped: サービスを停止する

#### template
jinja2テンプレートをサーバへ送信する
* src: 送信するテンプレートファイルのパスを指定する
* dest: テンプレートファイル送信先のパスを指定する
* mode: ファイルのパーミッションを設定する

#### unarchive
圧縮ファイルを解凍する
* src: 圧縮ファイルのパスを指定する
* dest: 解凍したファイルの保存先を指定する

#### when
条件分岐を定義する
* {{ some_variable }} is defined: 変数が定義されているかどうかを確認する
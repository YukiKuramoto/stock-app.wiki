開発において起こった問題とそれに対する対応を記載する

### mysqlのコンテナが立ち上がらない
sail立ち上げ時に以下のメッセージが出てmysqlコンテナが立ち上がらない
```
[Error][Server] Another process with pid 62 is using unix socket file. docker
[Error][Server] Unable to setup unix socket lock file.
```
mysql-serverイメージだとエラーになることがあるため、docker-compose.yml内を以下のようにdocker公式のmysqlイメージに変更
```:docker-compose.yml
- image: 'mysql/mysql-server:8.0'
+ image: 'mysql'
```

### pythonライブラリのインストール
当アプリで株価取得に必要なpython-pipとpandas_datareaderをコンテナ内にインストールするために実施した手順を以下に記載
1. DockerFileの作成
1. python-pipとpandas_datareaderをインストールするコマンドを記述
1. containerの再作成
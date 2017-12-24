# Set up

## Requirements

### Node.js
Install Node.js first.

### React Native
[React Native](https://facebook.github.io/react-native/)をインストール．

### CouchDB
[CouchDB](http://couchdb.apache.org/)をインストール．
OS Xならbrewで入る．

Ubuntuリモートサーバーの場合は[How To Install CouchDB and Futon on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-install-couchdb-and-futon-on-ubuntu-14-04)が参考になる

ASHA fusionを動かす際にはCouchDBは常時起動しておく．

```
$ couchdb
```

#### Access control
CouchDBの設定画面(Localでデフォルトのポートで起動していれば http://localhost:5984/_utils )にアクセスする．

初期状態では非ログイン状態でAdmin権限があるので，まずAdminユーザーを作る（ローカルなら不要かも？）
https://github.com/nolanlawson/pouchdb-authentication#first-step-disable-the-admin-party

次に http://localhost:5984/_utils/config.html で

```
httpd.bind_address = 0.0.0.0
httpd.enable_cors = true
cors.credentials = true
cors.origins = *
```

に設定する．
存在しない項目は画面下部の"Add a new section"で新しく追加する．

これで，あらゆるIPアドレスからの接続を受け付けるようになる．
開発環境は利便性のためこのようにしているが，本番環境はもっとセキュアな設定にする．

#### DB作成
CouchDBの管理画面の`Create Database ...`ボタンからデータベースを作成する。
データベース名は`asha-fusion-dev`（ASHA fusionのログイン時に指定できるが、これがデフォルト値）。

#### ログイン機能
CouchDBのセキュリティを設定し，ログインを必須にする:

1. https://github.com/asha-nepal/add-cors-to-couchdb
2. 
```
cd add-cors-to-couchdb
node ./bin.js <url> -u <username> -p <password>
```

`<url>`は`http://localhost:5984`など．
`<username>`, `<password>`は（設定していれば）adminユーザーのユーザー名，パスワード

### Geny motion (optional)
androidエミュレータ．

androidアプリ開発時，実機でなくエミュレータを使えると便利．
Geny motionはデフォルトのエミュレータより軽量で便利．


## Run ASHA fusion

### Download and install dependencies
```sh
$ git clone git@github.com:yuichiroTCY/AshaFusionCross.git
$ cd AshaFusionCross
$ npm install
```

### Build
```sh
$ npm run build
```


`public`ディレクトリにweb版がビルドされる．

##### エラー
`ERROR in ENOENT: no such file or directory, scandir '/home/ubuntu/AshaFusionCross/node_modules/node-sass/vendor'` みたいなエラーが出たら:
```
$ npm rebuild node-sass
```


### Run web app
```sh
$ npm run server
```

開発サーバーが起動する．
http://localhost:8080/ でアクセスできる．
（初回は上記`npm run build`でビルドし，`public`ディレクトリを作っておかないと表示されない）

### Run native app
#### iOS
```sh
$ react-native run-ios
```

#### android
実機をPCに接続しておく or エミュレータを起動しておく．

```sh
$ react-native run-android
```

## Run web app in production env
上記`npm run build`でビルドしたあと，以下のコマンドで本番サーバを起動する．
環境によっては`sudo`が必要．

```sh
$ NODE_ENV=production PORT=80 npm run server
```
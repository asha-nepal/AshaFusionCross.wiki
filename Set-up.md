# Set up

## Requirements

### Node.js
Install Node.js first.

### gulp, webpack
```sh
$ npm install -g gulp webpack webpack-dev-server
```

### React Native
[React Native](https://facebook.github.io/react-native/)をインストール．


### CouchDB
[CouchDB](http://couchdb.apache.org/)をインストール．
OS Xならbrewで入る．
ASHA fusionを動かす際にはCouchDBは常時起動しておく．

```
$ couchdb
```

#### Access control
CouchDBの設定画面(Localでデフォルトのポートで起動していれば http://localhost:5984/_utils/config.html )で，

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
$ gulp build
```

`public`ディレクトリにweb版がビルドされる．

### Run web app
```sh
$ webpack-dev-server
```

開発サーバーが起動する．
http://localhost:8080/ でアクセスできる．
（最初は上記`gulp build`でビルドし，`public`ディレクトリを作っておかないと表示されない）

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

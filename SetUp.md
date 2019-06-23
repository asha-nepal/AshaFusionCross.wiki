# Set up

## Requirements

### Node.js
Install Node.js first. (Currently it builds with version 10.15.0)

On OSX with homebrew:
```
brew install node
```
If message such as `node 11.8.0 is already installed` appears, you already have node.

If your installed version is below 8, run `brew upgrade node`. <br>
If your installed version is 12 or above, it may not run, so either roll back node to version `10.15.0` or use the node version manager `nvm`:

```
brew install nvm
cd AshaFusion
nvm use 10.15.0
```

### React Native (Optional)
Install [React Native](https://facebook.github.io/react-native/) to develop android / iOS app.
(Not necessary if you develop only web app)

### CouchDB
Install [CouchDB](http://couchdb.apache.org/).
You can install it via homebrew if you're using OSX with `brew install couchdb`.

As for remote server running ubuntu, see [How To Install CouchDB and Futon on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-install-couchdb-and-futon-on-ubuntu-14-04).

```
$ couchdb
```

ASHA fusion uses CouchDB as backend database server.<br>
It has to be running while you're developing / using ASHA fusion app.<br>
Couchdb can be launched from any directory and runs by default on port `5984`.

#### Access control
You have to configure the access control just after installing CouchDB.

First, access to the admin page (if CouchDB is running on localhost with default settings, it'll be `http://localhost:5984/_utils` ).

You have to create Admin user first because with default configuration, anyone can access the database with Admin authority.
https://github.com/nolanlawson/pouchdb-authentication#first-step-disable-the-admin-party


Next, access to `http://localhost:5984/_utils/config.html` and configure it as below in order to accept all access from all hosts. These settings are convenient for development, however, have to be more secure for production.

```
httpd.bind_address = 0.0.0.0
httpd.enable_cors = true
cors.credentials = true
cors.origins = *
```

#### Create the first DB
Create a database via `Create Database ...` button on the couchdb admin page and name it `asha-fusion-dev` (This is the default name while you can specify it at logging in ASHA fusion).

#### Configure auth (Optional)

You can configure the database so that users have to log in:

1. https://github.com/asha-nepal/add-cors-to-couchdb
2. 
```
cd add-cors-to-couchdb
node ./bin.js <url> -u <username> -p <password>
```

`<url>` is like `http://localhost:5984`.
`<username>`, `<password>` are username and password of Admin user (if set).

### Geny motion (optional)
An android emulator, which runs faster than default emulator and is convenient for development.

## Run ASHA fusion

### Download and install dependencies
```sh
$ git clone https://github.com/asha-nepal/AshaFusionCross.git
$ cd AshaFusionCross
$ npm install
```

### Build
```sh
$ npm run build
```

Then, web app is built in `public` directory.


##### Error
If you get an error like: 
`ERROR in ENOENT: no such file or directory, scandir '/home/ubuntu/AshaFusionCross/node_modules/node-sass/vendor'`
```
$ npm rebuild node-sass
```


### Run web app
Start a development server.
```sh
$ npm run server
```

You can access it via `http://localhost:8080/`

You have to build the app by the command above and create `public` dir before running the dev server.

### Run native app
#### iOS
```sh
$ react-native run-ios
```

#### android
Connect a device to your PC / Start the emulator.

```sh
$ react-native run-android
```

## Run web app in production env
Run the production server by the command below after building the app by the command above.
(`sudo` may be required in some env)

```sh
$ NODE_ENV=production PORT=80 npm run server
```
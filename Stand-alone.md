## Make a folder

`mkdir example`

`cd example`

## Copy storage to example folder

`cp -r ./some-path/storage ./example/storage`

## Install npm for storage

`cd ./storage`

`npm install`

## Create config file and permission file

see readme.md

## Create app.js

```
var storage = require('./storage');
var config = require('./storage.config');
var permission = require('./storage.permission');
storage(config, permission);
```

## Run your expess app
`mongod`
`node app.js`

## Test upload file

Open ./sorage/example/upload.html
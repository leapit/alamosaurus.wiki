## Make a folder

`mkdir example`

`cd example`

## Install storage

`npm install @leapit/storage`

## Create config file and permission file

see readme.md

## Create app.js

```
var storage = require('@leapit/storage');
var config = require('./storage.config');
var permission = require('./storage.permission');
storage(config, permission);
```

## Run your expess app
`mongod`
`node app.js`

## Test upload file

Open ./sorage/example/upload.html
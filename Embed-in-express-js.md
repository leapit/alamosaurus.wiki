## Make a folder

`mkdir example`

`cd example`

## Install express generator(if you never installed it)

`npm install -g express-generator`

## Generator your express app,simply:

`express`

## Install express npm

`npm install`

## Install storage

`npm install @leapit/storage`

## create config file and permission file

see readme.md

## Embed storage in app.js (about line 27)

```
var storage = require('@leapit/storage');
var config = require('./storage.config');
var permission = require('./storage.permission');
storage(config, permission);
```

## Run your expess app
`mongod`

`node ./bin/www`

## Test upload file

Open ./sorage/example/upload.html
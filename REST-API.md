# Routing principles
## Generally
Route interface defined in restapi.js

# All apis

#### 1.Upload file

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 8080/ | POST |||token | upload a local file |

Return:
```
{"id":"V1OJYhkol","files":[{"clientid":"clientid","userid":"userid","fid":"iktefjvu16hne6df553ryudu","field":"upload","file":"upload_463a45b1c425f7563217406be4627ec4.png","name":"Analysis.png","size":26455,"type":"image/png","hash":null,"share":{"level":"1","to":["VJZnd0PFl","E1QwuAPKe"]},"timestamp":1455868359786,"description":"miaosu","star":0,"tag":["tag1","tag2"],"container":"my-path","thumb":"thumb_upload_463a45b1c425f7563217406be4627ec4.png","_id":"56c6c9c7cb33901bd71f3df0"}],"fields":[{"container":"my-path"},{"tag":"tag1"},{"tag":"tag2"},{"description":"miaosu"},{"sharelevel":"1"},{"shareto":"VJZnd0PFl"},{"shareto":"E1QwuAPKe"}],"errors":[]}
```

#### 2.Download file

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/file/:id | GET  |the file id||token | download a remote file|

#### 3.Show file info

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/info/:id | GET  |the file id|| token| show file info|

Return:
```
{"info":{"clientid":"clientid","userid":"userid","fid":"iktefjvu16hne6df553ryudu","field":"upload","file":"upload_463a45b1c425f7563217406be4627ec4.png","name":"Analysis.png","size":26455,"type":"image/png","hash":null,"share":{"level":"1","to":["VJZnd0PFl","E1QwuAPKe"]},"timestamp":1455868359786,"description":"miaosu","star":0,"tag":["tag1","tag2"],"container":"my-path","thumb":"thumb_upload_463a45b1c425f7563217406be4627ec4.png"}}
```

#### 4.List root files

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/files | GET  ||| token| show all files at root category|

Return:
```
{"list":[{"fid":"iktefjvu16hne6df553ryudu","field":"upload","file":"upload_463a45b1c425f7563217406be4627ec4.png","name":"Analysis.png","size":26455,"type":"image/png","hash":null,"share":{"level":"1","to":["VJZnd0PFl","E1QwuAPKe"]},"timestamp":1455868359786,"description":"miaosu","star":0,"tag":["tag1","tag2"],"thumb":"thumb_upload_463a45b1c425f7563217406be4627ec4.png"}]}
```

#### 5.List cotainer files

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/files/container/:id | GET  |container id|| token| list all files under a container|

Return:
```
{"list":[{"fid":"ik92plnk0l2ee6df55d31xi7","field":"upload","file":"upload_5142bf77baf2af6a1cdc886bd26aba90.jpg","name":"File Model Json.jpg","size":38309,"type":"image/jpeg","hash":null,"share":{"level":"1","to":["VJZnd0PFl","E1QwuAPKe"]},"timestamp":1454639349728,"description":"miaosu","star":0,"tag":["tag1","tag2"],"container":"my-path","thumb":"thumb_upload_5142bf77baf2af6a1cdc886bd26aba90.jpg"}]}
```

#### 6.Change file cotainer

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/container/:id | PUT  |file id|container id| token| change a file container|

Return:
```
{"result":{"ok":1,"nModified":1,"n":1}}

```

#### 7.List files with certain tag

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/files/tag/:id | GET  |tag id|| token| list all files with a tag|

Return:
```
{"list":[{"fid":"iktplk4c1dfae6df55386v13","field":"upload","file":"upload_0f72b32f86c787107fbee214b935b2d5.png","name":"File Model.png","size":35944,"type":"image/png","hash":null,"share":{"level":"1","to":["VJZnd0PFl","E1QwuAPKe"]},"timestamp":1455887115804,"description":"miaosu","star":0,"tag":["tag3","tag2"],"container":"my-path","thumb":"thumb_upload_0f72b32f86c787107fbee214b935b2d5.png"}]}
```

#### 8.Add a tag to file

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/tag/:id | POST  |file id|tag id| token| add a tag to file|

Return:
```
{"result":{"ok":1,"nModified":1,"n":1}}

```
#### 9.Remove a tag from file

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/tag/:id | DELETE  |file id|tag id| token| add a tag to file|

Return:
```
{"result":{"ok":1,"nModified":1,"n":1}}

```
#### 10.List files shared to me

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/files/share | GET  ||| token| show all files shared to me|

Return:
```
{"list":[{"fid":"ikyqkk0w0y48e6df55aokwax","field":"upload","file":"upload_aaf6e11ddec3156c5eea9cd29577110e.png","name":"mb.png","size":57325,"type":"image/png","hash":null,"share":{"level":"1","to":["wojiaotanzhiguo","E1QwuAPKe","userid"]},"timestamp":1456191079520,"description":"miaosu","star":0,"tag":["tag1","tag2"],"container":"my-path","thumb":"thumb_upload_aaf6e11ddec3156c5eea9cd29577110e.png"}]}
```
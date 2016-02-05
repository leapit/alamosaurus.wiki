# Routing principles
## Generally
Route interface defined in restapi.js

# All apis

> 8080/**action**/:todo

### 1.Upload file

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 8080/ | POST | |...,...| | upload a local file |

### 2.Download file

|Path|Method|Params|Body|Query|Resp|
|---|------|------|-----|----|----|
| 9090/file/:id | GET | |the file id| | download a remote file|

more....

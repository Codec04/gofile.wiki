## Description

Upload a file to the website.

If you specify a `folderId`, the file will be added to that folder.

## Usage

```py
response = uploadFile(
    file="path/to/file",
    token="account-token",
    folderId="folder-id",
    description="file description",
    password="password-to-access-file",
    tags="tags,separated,by,commas",
    expire=956188800, # unix timestamp
    server="store"
)
```

Response:

```py
{
    'downloadPage': 'https://gofile.io/d/file-code',
    'code': 'file-code',
    'parentFolder': 'parent-folder-id',
    'fileId': 'file-id',
    'fileName': 'file-name.extension',
    'md5': 'md5-hash',
    'directLink': 'https://server.gofile.io/download/direct-download-link/filename.extention',
    'info': 'info-text'
}
```

## Function parameters

### file `string` `required`

Must contain one file.
If you want to upload multiple files, call uploadFile again and specify the folderId of the first file uploaded.

### token `string`

The access token of an account. Can be retrieved from the profile page.
If valid, the file will be added to this account.
If undefined, a guest account will be created to receive the file.

### folderId `string`

The ID of a folder.
If valid, the file will be added to this folder.
If undefined, a new folder will be created to receive the file.
When using the folderId, you must pass the account token.

### description `string`

If valid, will set a description for the newly created folder.
Markdown syntax can be used.
Not applicable if you specify a folderId.

### password `string`

If valid, will set a password for the newly created folder.
Not applicable if you specify a folderId.

### tags `string`

If valid, will set tags for the newly created folder.
If multiple tags, separate them with comma (example : tags1,tags2).
Not applicable if you specify a folderId.

### expire `integer`

If valid, will set an expiration date for the newly created folder.
Must be in the form of [unix timestamp](https://www.unixtimestamp.com/).
Not applicable if you specify a folderId.

### server `string`

If valid, will set the server to upload to.
If not used, will pick the best server.

## Examples

```py
import gofile
response = gofile.uploadFile(file="/home/user/downloads/file.txt", server="store7")
print(response["downloadPage"])
```
```py
from gofile import uploadFile
print(
    uploadFile(file="C:\\Users\\User\\Downloads\\file.txt", password="very-secure-password", expire=1893456000)
)
```

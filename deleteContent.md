## Description

Delete a file or folder.

## Usage

```py
response = deleteContent(
    contentId="content-id",
    token="account-token"
)
```

Response:

```py
{} # api call only returns a status, no data
```

## Function parameters

### contentId `string` `required`

The file or folder ID. 

### token `string` `required`

The access token of an account. Can be retrieved from the profile page.

## Examples

```py
import gofile
response = gofile.deleteContent("content-id", "token")
print(response)
```
```py
from gofile import deleteContent
print(
    deleteContent(contentId="content-id", token="token")
)
```

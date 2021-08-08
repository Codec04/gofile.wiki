## Description

Retrieve account information.

## Usage

```py
response = getAccountDetails(
    token="account-token"
    allDetails=True
)
```

Response:

If `allDetails` is not `True` only info up to `rootFolder` will be returned.

```py
{
    'token': 'account-token',
    'email': 'account-email@example.com',
    'tier': 'account-tier',
    'rootFolder': 'root-folder-id'
    'foldersFilesCount': 3,
    'totalSize': 51200, # in bytes
    'totalSizeLimit': None,
    'totalDownloadCount': 1,
    'usedDDLTraffic': 0,
    'usedDDLTrafficLimit': None
}
```

## Function parameters

### token `string` `required`

The access token of an account. Can be retrieved from the profile page.

### allDetails `boolean`

If set, all details will be returned.
If undefined, minimal information will be returned.

## Examples

```py
import gofile
response = gofile.getAccountDetails(token="account-token", allDetails=True)
print(response["totalSize"])
```

```py
from gofile import getAccountDetails
print(
    getAccountDetails("account-token")
)
```

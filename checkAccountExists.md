## Description

Check if an account with the specified token exists. 

## Usage

```py
response = checkAccountExists(
    token="account-token"
)
```

Response:

`True` if account exists.

`False` if account does not exist.

## Parameters

### token `string` `required`

The access token of an account. Can be retrieved from the profile page.

## Examples

```py
import gofile
response = gofile.checkAccountExists("token")
print(response)
```

```py
from gofile import checkAccountExists
print(
    checkAccountExists("token")
)
```

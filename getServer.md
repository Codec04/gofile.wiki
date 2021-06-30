### Description

Returns the best server available to receive files.

## Usage

```py
response = getServer()
```

Response:

```py
{
    'server': 'server-name'
}
```

## Examples

```py
import gofile
response = gofile.getServer()
print(response["server"])
```

```py
from gofile import getServer
print(
    getServer()
)
```

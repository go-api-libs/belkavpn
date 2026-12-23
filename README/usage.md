To install the library, use the following command:

```shell
go get github.com/go-api-libs/belkavpn/pkg/belkavpn
```

### Authentication

None: `NewClient` reads no variable, and the API answers without a key.

### Example: List the SOCKS5 proxy servers

```go
package main

import (
	"context"
	"fmt"

	"github.com/go-api-libs/belkavpn/pkg/belkavpn"
)

func main() {
	c, err := belkavpn.NewClient()
	if err != nil {
		panic(err)
	}

	list, err := c.ListSocksServers(context.Background())
	if err != nil {
		panic(err)
	}

	for _, s := range list.Data {
		if s.Type == belkavpn.SocksServerTypeFree {
			fmt.Printf("%s: %s:%d\n", s.Name, s.IP, s.Port)
		}
	}
}
```

### Errors

The call takes no input, so nothing a caller passes makes it fail, and the specification declares no error. An answer other than 200 comes back as an `*api.Error`, of `github.com/go-api-libs/api`, holding the response.

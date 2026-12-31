---
tagline: The proxy servers of BelkaVPN, in Go
---
A Go client that lists the proxy servers of [BelkaVPN](https://belkavpn.com/), a VPN service, with their addresses and countries, and which of them are free. It needs no key.

The API is not documented by the service: the call is known from [a community client](https://github.com/l0v3m0n3y/belkavpn), and needs no key.

- `ListSocksServers` (`GET /socks`): every SOCKS5 proxy server of the service, each with its address, port, country and tier, `free` or `paid`.

The specification in `api/openapi.json` is typed from the calls recorded in `api/interactions.json`.

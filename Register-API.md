## Register API

> **Notice:** Usage of this API subject to the Domainr API [Terms of Use](https://github.com/domainr/api/wiki/Terms).

The register API takes a domain parameter and responds with an HTTP redirect to a supporting registrar:

> [https://domainr.com/api/register?domain=try.me&client_id=example](https://domainr.com/api/register?domain=try.me&client_id=example)

The API also accepts an optional registrar parameter:

> [https://domainr.com/api/register?domain=try.me&registrar=namecheap.com&client_id=example](https://domainr.com/api/register?domain=try.me&registrar=namecheap.com&client_id=example)
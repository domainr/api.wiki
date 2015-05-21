# Domainr API (v1)

## Authentication

Try the Domainr API [for free at Mashape](https://www.mashape.com/nbio/domainr), and use [your Mashape API key to authenticate](http://docs.mashape.com/api-keys) via the `mashape-key=` query parameter.

For high-volume commercial usage, [contact us](mailto:ping@domainr.com).

### Endpoints

- `https://domainr.p.mashape.com/` — Mashape developers
  - example query: `https://domainr.p.mashape.com/v1/search?mashape-key={your-Mashape-API-key}&q=acme%20cafe`
- `https://api.domainr.com/` — High-volume commercial developers

## Methods

The Domainr version 1 API has two methods: `Search` and `Info`. Each responds to a `GET` request. When called with the optional `callback` parameter, the return value will be wrapped with your callback function:

Request:

> ```
> /v1/info?q=example.com&callback=foobar
> ```

Response:

> ```json
> foobar({"query":"example", "results":[]})
> ```

### Cross-Domain and JSONP

Mashape developers: see [Mashape's JavaScript documentation](http://docs.mashape.com/javascript) for details.

High-volume commercial developers: the Domainr API supports [CORS](http://enable-cors.org) (Cross-Origin Resource Sharing) for cross-domain API access from the browser. API clients must whitelist their origin hosts (`example.com www.example.com staging.example.com`) prior to accessing the API. Note: `localhost` (and equivalent IP addresses) are automatically whitelisted.

## Methods

### Search

Responds to a `GET` request with arguments specified in the query string:

> `/v1/search?q=domai.nr`

The server will respond with a JSON object:

```json
{
  "query": "domai.nr",
  "results": [{
    "domain": "domai.nr",
    "register_url": "http://domai.com/domai.nr/register",
    "host": "",
    "path": "",
    "subdomain": "domai.nr",
    "availability": "taken"
  },
  {
    "domain": "dom.ai",
    "register_url": "https://domainr.com/dom.ai/register",
    "host": "",
    "path": "/nr",
    "subdomain": "dom.ai",
    "availability": "available"
  },
  {
    "domain": "doma.in",
    "register_url": "https://domainr.com/doma.in/register",
    "host": "",
    "path": "/r",
    "subdomain": "doma.in",
    "availability": "taken"
  },
  {
    "domain": "do.ma",
    "register_url": "https://domainr.com/do.ma/register",
    "host": "",
    "path": "/i.nr",
    "subdomain": "do.ma",
    "availability": "maybe"
  },
  {
    "domain": "d.om",
    "register_url": "https://domainr.com/d.om/register",
    "host": "",
    "path": "/ai.nr",
    "subdomain": "d.om",
    "availability": "unavailable"
  },
  {
    "domain": "do",
    "register_url": "https://domainr.com/do/register",
    "host": "",
    "path": "/mai.nr",
    "subdomain": "do",
    "availability": "tld"
  }]
}
```

Availability status:

- **available**: the domain has not yet been registered.
- **taken**: the domain is registered or reserved.
- **unavailable**: registration of the domain isn’t permitted. Example: foo.ck
- **maybe**: the domain may or may not be registered, caused by a TLD with flaky or wildcard DNS.
- **known**: the result is a known second-level domain or registrar. Examples: .co.jp, godaddy.com
- **tld**: the result is a TLD. Examples: .com, .io
- **unknown**: Domainr cannot determine the status or availability of the domain.

The server will return errors, if any, in a top level key in the response object:

```json
{
  "query": "",
  "results": [],
  "error": {
    "status": 404,
    "message": "No results found."
  }
}
```

### Info

Responds to a `GET` request with the arguments specified in the query string:

> `/v1/info?q=domai.nr`

The response will be a JSON object:

```json
{
  "domain": "domai.nr",
  "whois_url": "https://domainr.com/domai.nr/whois",
  "register_url": "https://domainr.com/domai.nr/register",
  "tld": {
    "domain": "nr",
    "domain_idna": "nr",
    "wikipedia_url": "http://wikipedia.org/wiki/.nr",
    "iana_url": "http://www.iana.org/domains/root/db/nr.html"
  },
  "registrars": [{
    "registrar": "cenpac.net.nr",
    "name": "CenpacNET",
    "register_url": "https://domainr.com/domai.nr/register/cenpac.net.nr"
  }],
  "host": "",
  "path": "",
  "www_url": "https://domainr.com/domai.nr/www",
  "query": "domai.nr",
  "subdomain": "domai.nr",
  "domain_idna": "domai.nr",
  "availability": "taken"
}
```

# Domainr API V2 (preview)

## Notes

- This API is currently in development, and may change at any time.
- The version 2 API *requires* a valid `client_id` parameter (your API key).
- Requests must come from a whitelisted [CORS](http://enable-cors.org) origin. Please let us know which hostnames you’d like supported. Note: `www.domain.com` and `domain.com` are considered separate origins. You do not need to specify `localhost` or `127.0.0.1`. For mobile apps, we will whitelist your API key with `*`.
- Please get in touch with any questions or comments: <partners@domainr.com>

## General

- The base URL for all API commands is: `https://api.domainr.com/v2`
- The API server will respond identically on port 80 (http) and port 443 (https).
- All API commands require a `client_id` parameter (your API key).

### Requests

API arguments should be URL-encoded UTF-8 strings in the querystring of the request URL.

### Responses

Responses are in [JSON](http://www.json.org/) format (`application/json`). On success or failure, the server will respond with an appropriate HTTP response code (2xx, 4xx, 5xx). In the event of an error, the response will include `"message"` key describing the error.

```json
{
  "message": "Too legit to quit."
}
```

### Cross-Domain and JSONP

The version 2 API fully supports the [CORS](http://enable-cors.org) (Cross-Origin Resource Sharing) standard for cross-domain API access from the browser. API clients must whitelist their origin hosts (`example.com www.example.com staging.example.com`) prior to accessing the API. Note: `localhost` (and equivalent IP addresses) are automatically whitelisted.

#### JSONP

To query the Domainr API from a browser that does not support CORS, you can request a [JSOP](http://json-p.org) response by including the `callback` parameter with the name of a JavaScript function to call in any API URL. Note: all JSON requests will respond with a `200 OK` status to ensure the browser evaluates the response.

## API Commands

### Search

The `search` command performs a real-time query of the search term(s) against the known zone database, making recommendations, stemming, Unicode folding, IDN normalization, and other refinements. It accepts the following arguments:

- `query` (required) — term(s) to search against.
- `country` — optionally override the IP location detection for country-code TLDs.
- `registrar` — the *domain name* of a specific registrar to filter results by that registrar’s supported list of extensions.

#### Example

##### Request

```
curl "https://api.domainr.com/v2/search?client_id={client_id}&query=acecafe"
```

##### Response
```json
{
  "results": [
    {
      "domain": "ace.coffee",
      "host": "",
      "subdomain": "ace.",
      "zone": "coffee",
      "path": "",
      "registerURL": "https://api.domainr.com/v1/register?domain=ace.coffee&registrar=&source=api"
    },
    {
      "domain": "ace.bar",
      "host": "",
      "subdomain": "ace.",
      "zone": "bar",
      "path": "",
      "registerURL": "https://api.domainr.com/v1/register?domain=ace.bar&registrar=&source=api"
    },
    {
      "domain": "ace.eat",
      "host": "",
      "subdomain": "ace.",
      "zone": "eat",
      "path": "",
      "registerURL": "https://api.domainr.com/v1/register?domain=ace.eat&registrar=&source=api"
    }
  ]
}
```

### Status

The `status` command checks the availabilty status of one or more domain names. It accepts a single argument `domain` as a comma-delimited list of domain names.

The response will contain a JSON array of `status` objects with three keys: `domain`, `status`, and `summary`. The `status` key is a space-delimited list of status types for the given domain, in increasing order of precedence. The `summary` key will always contain the last value in the `status` key.

#### Example

##### Request

```
curl "https://api.domainr.com/v2/status?client_id={client_id}&domain=ace.coffee,acecafe.com,acecafe.net,acecafe.co,acecafe.io"
```

##### Response

```json
{
  "status": [
    {
      "domain": "ace.coffee",
      "status": "active",
      "summary": "active"
    },
    {
      "domain": "acecafe.net",
      "status": "active",
      "summary": "active"
    },
    {
      "domain": "acecafe.com",
      "status": "active",
      "summary": "active"
    },
    {
      "domain": "acecafe.co",
      "status": "active",
      "summary": "active"
    },
    {
      "domain": "acecafe.io",
      "status": "undelegated inactive",
      "summary": "inactive"
    }
  ]
}
```

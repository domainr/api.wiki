# Domainr developer API

The Domainr API lets you programmatically interact with [Domainr](https://domainr.com/).

There are two APIs: an HTML forms API for simple integrations, and a JSON-based API for web services and client-side implementations written in JavaScript.

## News and updates

Join the [domainr-api announcement list](https://groups.io/org/groupsio/domainr-api) for infrequent updates. Subscribe by email: `domainr-api+subscribe@groups.io`

## Terms of use

Domainr provides an open platform for finding available domain names, and the Domainr API lets you integrate domain search into your projects. Principles we'd like you to follow when using the Domainr API:

- Identification — append an identifying `client_id` query parameter to your requests, e.g. `&client_id={your-app-name}`
- Registrations — use our Register API to register any domain names you (or your app's users) find via the Search API. Commissions from these registrations allow us to keep Domainr and its API freely available. If you’d like to use your own affiliate links, [get in touch](mailto:ping+api-affiliate@domainr.com) and we’ll work with you to find a solution.
- Powered by Domainr — give Domainr a shoutout, like "Powered by Domainr," in your site or app.
- Query volume — don’t DOS our servers. We ban abusers without notice. [Contact us](mailto:ping+api@domainr.com) regarding commercial and/or high-volume API usage.
- Don’t [front-run](http://en.wikipedia.org/wiki/Domain_name_front_running) or anything similarly lame. Your customers and our customers will thank you.

If you build something with the Domainr API, [we'd love to hear about it](mailto:ping+api@domainr.com)!

## JSON API

### Introduction

The JSON API has two methods: `Search` and `Info`.

Each responds to a `GET` request. When called with the optional `callback` parameter, the return value will be wrapped with your callback function:

[https://domainr.com/api/json/info?callback=foobar&client_id=example&q=domai.nr](https://domainr.com/api/json/info?callback=foobar&client_id=example&q=domai.nr)

> `foobar({"query":"domainr", "results":[]})`

### Methods

#### Search

Responds to a `GET` request with the arguments specified in the query string:

> [https://domainr.com/api/json/search?client_id=example&q=domai.nr](https://domainr.com/api/json/search?client_id=example&q=domai.nr)

The server will respond with a JSON object:

```json
{
  "query": "domai.nr",
  "results": [{
    "domain": "domai.nr",
    "register_url": "http://domai.nr/domai.nr/register",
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

#### Info

Responds to a `GET` request with the arguments specified in the query string:

> [https://domainr.com/api/json/info?client_id=example&q=domai.nr](https://domainr.com/api/json/info?client_id=example&q=domai.nr)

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


## Register API

The register API takes a domain parameter and responds with an HTTP redirect to a supporting registrar:

> [https://domainr.com/api/register?domain=try.me](https://domainr.com/api/register?domain=try.me)

The API also accepts an optional registrar parameter:

> [https://domainr.com/api/register?domain=try.me&registrar=namecheap.com](https://domainr.com/api/register?domain=try.me&registrar=namecheap.com)

## HTML Forms

Domainr supports simple integration via HTML forms. The following code snippets demonstrate search and register integration.

### Domain Search

<form method="GET" action="https://domainr.com/" target="new">
  <input type="text" name="q" />
  <input type="submit" value="Search">
</form>

```html
<form method="GET" action="https://domainr.com/" target="new">
  <input type="text" name="q" />
  <input type="submit" value="Search" />
</form>
```

### Register a domain

<form method="GET" action="https://domainr.com/api/register" target="new">
  <input type="text" name="domain" />
  <input type="submit" value="Register" />
</form>

```html
<form method="GET" action="https://domainr.com/api/register" target="new">
  <input type="text" name="domain" />
  <input type="submit" value="Register" />
</form>
```


### Specify a registrar

<form method="GET" action="https://domainr.com/api/register" target="new">
  <input type="text" name="domain" />
  <select name="registrar">
    <option value="dreamhost.com">Dreamhost</option>
    <option value="101domain.com">101 Domain</option>
    <option value="godaddy.com">Go Daddy</option>
  </select>
  <input type="submit" value="Register" />
</form>

```html
<form method="GET" action="https://domainr.com/api/register" target="new">
  <input type="text" name="domain" />
  <select name="registrar">
    <option value="dreamhost.com">Dreamhost</option>
    <option value="101domain.com">101 Domain</option>
    <option value="godaddy.com">Go Daddy</option>
  </select>
  <input type="submit" value="Register" />
</form>
```

## API integrations

### Official Domainr apps

- [Domainr for web](https://domainr.com/) by [nb.io, LLC](http://nb.io/)
- [Domainr for iPhone](http://itunes.apple.com/us/app/domainr/id366250105?at=10l4Wj) by [Sahil Desai](https://twitter.com/sahil) — [iOS v1-6, source on Github](https://github.com/nbio/domainr-iphone)
- [Domainr for Android](https://play.google.com/store/apps/details?id=com.domainr) by [Connor Hindley](https://github.com/connyay) — [source on Github](https://github.com/nbio/domainr-android)
- [Domainr for Chrome](https://chrome.google.com/webstore/detail/domainr/ckimnhkhhfcedianojdljjgpgachccpf) by [Connor Montgomery](http://cnnr.me/) — [source on Github](https://github.com/nbio/domainr-chrome)
- [Domainr for Windows Phone](http://windowsphone.com/s?appid=67806bb0-2461-40af-af03-ba6ac7b99b92) by [Scott Lovegrove](http://www.scottisafool.co.uk/) — [source on Github](https://github.com/nbio/domainr-windows-phone)

### Third-party apps

#### Web

- [Dandydomains](http://zaccolley.com/dandydomains/) by [Zac Colley](http://zaccolley.com/)
- [We Domain Search](http://wedomainsearch.com/) by [Andrey Petrov](http://shazow.net/)
- [Project Name Chooser](http://project-naming.herokuapp.com/) by [Hartley Brody](http://blog.hartleybrody.com/)

#### Android

- [Domainrer](https://play.google.com/store/apps/details?id=com.singlebyte.domainrer) by [SingleByte](http://singlebyte.net/)
- [Exygy Domains](https://play.google.com/store/apps/details?id=com.exygy.domains) by [Exygy](http://exygy.com/)

#### IRC

- [CloudBot plugin](https://github.com/ClouDev/CloudBot/blob/develop/plugins/domainr.py) by [Daniel Barnes](https://github.com/nasonfish)
- [UltrosBot plugin](https://github.com/UltrosBot/Ultros-contrib/tree/master/Domai.nr) by [Sean Gordon](https://github.com/rakiru)

#### Other

- [dNominator for iOS](http://dnominator.com/) by [Alpis Design](http://alpisdesign.com/)
- [Dominio for webOS](https://github.com/rmxdave/dominio) by [David Strack](http://dave.li/)
- [Domain Search for Blackberry](http://appworld.blackberry.com/webstore/content/34042887/) by Olaf Klejnstrup-Jensen
- [Twitter bot](https://github.com/connor/checkthisdomain-bot) by [Connor Montgomery](http://cnnr.me/)
- [Alfred workflow](https://github.com/dingyi/Alfred-Workflows/tree/master/Domainr) by [Yi Ding](http://dingis.me/)
- [DomainFindr for Windows](http://domainfindr.joe.gl/) by [Joe Glombek](http://joe.gl/)
- [WhoSMS](http://whosms-nealrs.rhcloud.com/) by [Neal Shyam](http://nealshyam.com/)

### Language clients

#### C#

- [Client](https://github.com/ScottIsAFool/DomainrSharp) & [nuget](https://nuget.org/packages/DomainrSharp/) by [Scott Lovegrove](http://www.scottisafool.co.uk/)

#### Factor

- [Client](https://github.com/mrjbq7/re-factor/blob/master/domainr/domainr.factor) by [John Benediktsson](http://re-factor.blogspot.com/2013/08/domainr.html)

#### Node.js

- [Client](https://github.com/connor/Domainr-Node) by [Connor Montgomery](http://cnnr.me/)
- [CLI](https://github.com/rmlewisuk/is-available) by [Robb Lewis](http://robblewis.me/)

#### Objective-C

- [Client](https://github.com/connor/domainr-objectiveC) by [Connor Montgomery](http://cnnr.me/)

#### PHP

- [Client](https://github.com/kflorence/domainr-php) by [Kyle Florence](http://kflorence.com/)
- [cURL class](https://github.com/php-curl-class/php-curl-class/blob/master/examples/domainr_search_domain_name_availability.php) by [Zach Borboa](https://github.com/zachborboa)

#### Python

- [CLI](https://github.com/talsafran/domainr) by [Tal Safran](http://www.talsafran.com/)
- [CLI](https://github.com/zachwill/dom/) by [Zack Williams](http://zachwill.com/)
- [Client](https://github.com/connor/domainr-python) & [CLI](https://github.com/connor/domainr) by [Connor Montgomery](http://cnnr.me/)
- [Client](https://github.com/davemenninger/domainr.py) by [Dave Menninger](http://davemenninger.blogspot.com/)

#### Ruby

- [Client](https://github.com/stve/domainr) by [Steve Agalloco](https://github.com/stve)
- [Gem](https://github.com/Pablo-Merino/domainr-gem) by [Pablo Merino](https://github.com/Pablo-Merino)

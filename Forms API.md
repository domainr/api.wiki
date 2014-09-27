# Forms API

> **Notice:** Usage of this API is subject to the Domainr API [Terms of Use](https://github.com/domainr/api/wiki/Terms)

Domainr supports simple integration via HTML forms. The following code snippets demonstrate search and register integration.

### Domain Search

```html
<form method="GET" action="https://domainr.com/" target="new">
  <input type="text" name="q" />
  <input type="submit" value="Search" />
</form>
```

### Register a domain

```html
<form method="GET" action="https://domainr.com/api/register" target="new">
  <input type="text" name="domain" />
  <input type="submit" value="Register" />
</form>
```

### Specify a registrar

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
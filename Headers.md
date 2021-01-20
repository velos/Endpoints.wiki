# Headers

An HTTP header name and category

``` swift
public struct Headers: Hashable, ExpressibleByStringLiteral
```

## Inheritance

`ExpressibleByStringLiteral`, `Hashable`

## Initializers

### `init(name:category:)`

Initializes a Headers instance with the name and a category.

``` swift
public init(name: String, category: HeaderCategory = .general)
```

#### Parameters

  - name: The name of the Header. Example: "Accept-Language"
  - category: The category of the header. Defaults to `.general`

### `init(stringLiteral:)`

Initializes a Headers instance with the name of the header as a string literal. The category defaults to `.general`

``` swift
public init(stringLiteral value: StringLiteralType)
```

#### Parameters

  - value: \<\#value description\#\>

## Properties

### `name`

The name of the header. Example:​ "Accept-Language"

``` swift
let name: String
```

### `category`

The category of the header.
See:​ https:​//www.w3.org/Protocols/rfc2616/rfc2616-sec4.html\#sec4.2

``` swift
let category: HeaderCategory
```

### `accept`

See [Accept](https:​//developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) header documentation.

``` swift
let accept
```

### `acceptCharset`

``` swift
let acceptCharset
```

### `acceptEncoding`

``` swift
let acceptEncoding
```

### `acceptLanguage`

``` swift
let acceptLanguage
```

### `authorization`

``` swift
let authorization
```

### `expect`

``` swift
let expect
```

### `from`

``` swift
let from
```

### `host`

``` swift
let host
```

### `ifMatch`

``` swift
let ifMatch
```

### `ifModifiedSince`

``` swift
let ifModifiedSince
```

### `ifNoneMatch`

``` swift
let ifNoneMatch
```

### `ifRange`

``` swift
let ifRange
```

### `ifUnmodifiedSince`

``` swift
let ifUnmodifiedSince
```

### `maxForwards`

``` swift
let maxForwards
```

### `proxyAuthorization`

``` swift
let proxyAuthorization
```

### `range`

``` swift
let range
```

### `referer`

``` swift
let referer
```

### `te`

``` swift
let te
```

### `userAgent`

``` swift
let userAgent
```

### `allow`

``` swift
let allow
```

### `contentEncoding`

``` swift
let contentEncoding
```

### `contentLanguage`

``` swift
let contentLanguage
```

### `contentLength`

``` swift
let contentLength
```

### `contentLocation`

``` swift
let contentLocation
```

### `contentMD5`

``` swift
let contentMD5
```

### `contentRange`

``` swift
let contentRange
```

### `contentType`

``` swift
let contentType
```

### `expires`

``` swift
let expires
```

### `lastModified`

``` swift
let lastModified
```

### `cacheControl`

``` swift
let cacheControl
```

### `connection`

``` swift
let connection
```

### `date`

``` swift
let date
```

### `pragma`

``` swift
let pragma
```

### `trailer`

``` swift
let trailer
```

### `transferEncoding`

``` swift
let transferEncoding
```

### `upgrade`

``` swift
let upgrade
```

### `via`

``` swift
let via
```

### `warning`

``` swift
let warning
```

### `keepAlive`

``` swift
let keepAlive
```

### `cookie`

``` swift
let cookie
```

### `setCookie`

``` swift
let setCookie
```

### `clearSiteData`

``` swift
let clearSiteData
```

### `acceptRanges`

``` swift
let acceptRanges
```

### `age`

``` swift
let age
```

### `eTag`

``` swift
let eTag
```

### `location`

``` swift
let location
```

### `proxyAuthenticate`

``` swift
let proxyAuthenticate
```

### `retryAfter`

``` swift
let retryAfter
```

### `server`

``` swift
let server
```

### `vary`

``` swift
let vary
```

### `wwwAuthenticate`

``` swift
let wwwAuthenticate
```

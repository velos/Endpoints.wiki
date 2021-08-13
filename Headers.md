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
public let name: String
```

### `category`

The category of the header.
See:​ https:​//www.w3.org/Protocols/rfc2616/rfc2616-sec4.html\#sec4.2

``` swift
public let category: HeaderCategory
```

### `accept`

See [Accept](https:​//developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept) header documentation.

``` swift
public static let accept 
```

### `acceptCharset`

``` swift
public static let acceptCharset 
```

### `acceptEncoding`

``` swift
public static let acceptEncoding 
```

### `acceptLanguage`

``` swift
public static let acceptLanguage 
```

### `authorization`

``` swift
public static let authorization 
```

### `expect`

``` swift
public static let expect 
```

### `from`

``` swift
public static let from 
```

### `host`

``` swift
public static let host 
```

### `ifMatch`

``` swift
public static let ifMatch 
```

### `ifModifiedSince`

``` swift
public static let ifModifiedSince 
```

### `ifNoneMatch`

``` swift
public static let ifNoneMatch 
```

### `ifRange`

``` swift
public static let ifRange 
```

### `ifUnmodifiedSince`

``` swift
public static let ifUnmodifiedSince 
```

### `maxForwards`

``` swift
public static let maxForwards 
```

### `proxyAuthorization`

``` swift
public static let proxyAuthorization 
```

### `range`

``` swift
public static let range 
```

### `referer`

``` swift
public static let referer 
```

### `te`

``` swift
public static let te 
```

### `userAgent`

``` swift
public static let userAgent 
```

### `allow`

``` swift
public static let allow 
```

### `contentEncoding`

``` swift
public static let contentEncoding 
```

### `contentLanguage`

``` swift
public static let contentLanguage 
```

### `contentLength`

``` swift
public static let contentLength 
```

### `contentLocation`

``` swift
public static let contentLocation 
```

### `contentMD5`

``` swift
public static let contentMD5 
```

### `contentRange`

``` swift
public static let contentRange 
```

### `contentType`

``` swift
public static let contentType 
```

### `expires`

``` swift
public static let expires 
```

### `lastModified`

``` swift
public static let lastModified 
```

### `cacheControl`

``` swift
public static let cacheControl 
```

### `connection`

``` swift
public static let connection 
```

### `date`

``` swift
public static let date 
```

### `pragma`

``` swift
public static let pragma 
```

### `trailer`

``` swift
public static let trailer 
```

### `transferEncoding`

``` swift
public static let transferEncoding 
```

### `upgrade`

``` swift
public static let upgrade 
```

### `via`

``` swift
public static let via 
```

### `warning`

``` swift
public static let warning 
```

### `keepAlive`

``` swift
public static let keepAlive 
```

### `cookie`

``` swift
public static let cookie 
```

### `setCookie`

``` swift
public static let setCookie 
```

### `clearSiteData`

``` swift
public static let clearSiteData 
```

### `acceptRanges`

``` swift
public static let acceptRanges 
```

### `age`

``` swift
public static let age 
```

### `eTag`

``` swift
public static let eTag 
```

### `location`

``` swift
public static let location 
```

### `proxyAuthenticate`

``` swift
public static let proxyAuthenticate 
```

### `retryAfter`

``` swift
public static let retryAfter 
```

### `server`

``` swift
public static let server 
```

### `vary`

``` swift
public static let vary 
```

### `wwwAuthenticate`

``` swift
public static let wwwAuthenticate 
```

# EndpointTaskError

A error when creating or requesting an Endpoint

``` swift
public enum EndpointTaskError<ErrorResponseType>
```

## Inheritance

`Error`

## Enumeration Cases

### `endpointError`

``` swift
case endpointError(: EndpointError)
```

### `responseParseError`

``` swift
case responseParseError(: Error)
```

### `unexpectedResponse`

``` swift
case unexpectedResponse(code: Int)
```

### `errorResponse`

``` swift
case errorResponse(code: Int, response: ErrorResponseType)
```

### `errorResponseParseError`

``` swift
case errorResponseParseError(: Error)
```

### `urlLoadError`

``` swift
case urlLoadError(: Error)
```

### `internetConnectionOffline`

``` swift
case internetConnectionOffline
```

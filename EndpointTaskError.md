# EndpointTaskError

A error when creating or requesting an Endpoint

``` swift
public enum EndpointTaskError<ErrorResponseType>: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `endpointError`

``` swift
case endpointError(EndpointError)
```

### `responseParseError`

``` swift
case responseParseError(data: Data, error: Error)
```

### `unexpectedResponse`

``` swift
case unexpectedResponse(httpResponse: HTTPURLResponse)
```

### `errorResponse`

``` swift
case errorResponse(httpResponse: HTTPURLResponse, response: ErrorResponseType)
```

### `errorResponseParseError`

``` swift
case errorResponseParseError(httpResponse: HTTPURLResponse, data: Data, error: Error)
```

### `urlLoadError`

``` swift
case urlLoadError(Error)
```

### `internetConnectionOffline`

``` swift
case internetConnectionOffline
```

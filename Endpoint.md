# Endpoint

``` swift
public struct Endpoint<T: RequestType> 
```

## Initializers

### `init(method:path:parameters:headers:)`

Initializes an Endpoint with the given properties, defining all dynamic pieces as type-safe parameters.

``` swift
public init(method: Method, path: PathTemplate<T.PathComponents>, parameters: [Parameter<T.Parameters>] = [], headers: [Headers: HeaderField<T.HeaderValues>] = [:]) 
```

#### Parameters

  - method: The HTTP method to use when fetching this Endpoint
  - path: The path template representing the path and all path-related parameters
  - parameters: The parameters passed to the endpoint. Either through query or form body.
  - headerValues: The headers associated with this request

## Properties

### `method`

The HTTP method of the Endpoint

``` swift
public let method: Method
```

### `path`

A template including all elements that appear in the path

``` swift
public let path: PathTemplate<T.PathComponents>
```

### `parameters`

The parameters (form and query) that are included in the Endpoint

``` swift
public let parameters: [Parameter<T.Parameters>]
```

### `headers`

The headers that are included in the Endpoint

``` swift
public let headers: [Headers: HeaderField<T.HeaderValues>]
```

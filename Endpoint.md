# Endpoint

``` swift
public struct Endpoint<T: RequestType>
```

## Initializers

### `init(method:path:parameters:headers:)`

Initializes an Endpoint with the given properties, defining all dynamic pieces as type-safe parameters.

``` swift
public init(method: Method, path: PathTemplate<T.PathComponents>, parameters: [Parameter<T.Parameters>] = [], headers: [Headers: HeaderField<T.Headers>] = [:])
```

#### Parameters

  - method: - method: The HTTP method to use when fetching this Endpoint
  - path: - path: The path template representing the path and all path-related parameters
  - parameters: - parameters: The parameters passed to the endpoint. Either through query or form body.
  - headers: - headers: The headers associated with this request

## Properties

### `method`

The HTTP method of the Endpoint

``` swift
let method: Method
```

### `path`

A template including all elements that appear in the path

``` swift
let path: PathTemplate<T.PathComponents>
```

### `parameters`

The parameters (form and query) that are included in the Endpoint

``` swift
let parameters: [Parameter<T.Parameters>]
```

### `headers`

The headers that are included in the Endpoint

``` swift
let headers: [Headers: HeaderField<T.Headers>]
```

## Methods

### `response(data:response:error:)`

``` swift
func response(data: Data?, response: URLResponse?, error: Error?) -> Result<Data, T.TaskError>
```

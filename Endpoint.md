# Endpoint

``` swift
public struct Endpoint<T: RequestDataType>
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

### `request(in:for:)`

Generates a `URLRequest` given the associated request value. Throws an `EndpointError` if the request is invalid.

``` swift
public func request(in environment: EnvironmentType, for request: T) throws -> URLRequest
```

#### Parameters

  - environment: - environment: The environment in which to create the request
  - request: - request: The associated request value to use to fill in call-time pieces of the Endpoint

### `response(data:response:error:)`

``` swift
func response(data: Data?, response: URLResponse?, error: Error?) -> Result<Data, T.TaskError>
```

# Endpoint

``` swift
public struct Endpoint<T: RequestDataType>
```

## Initializers

### `init(method:path:parameters:headers:)`

``` swift
public init(method: Method, path: PathTemplate<T.PathComponents>, parameters: [Parameter<T.Parameters>] = [], headers: [String: KeyPath<T.Headers, String>] = [:])
```

## Properties

### `method`

``` swift
let method: Method
```

### `path`

``` swift
let path: PathTemplate<T.PathComponents>
```

### `parameters`

``` swift
let parameters: [Parameter<T.Parameters>]
```

### `headers`

``` swift
let headers: [String: KeyPath<T.Headers, String>]
```

## Methods

### `request(in:for:)`

Generates a `URLRequest` given the associated request value. Throws an `EndpointError` if the request is invalid.

``` swift
public func request(in environment: EnvironmentType, for request: T) throws -> URLRequest
```

#### Parameters

  - environment: The environment in which to create the request
  - request: The associated request value to use to fill in call-time pieces of the Endpoint

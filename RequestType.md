# RequestType

The `Response` is an associated type which defines the response from the server. Note that this is just type information which helpers, such as the built-in `URLSession` extensions, can use to know how to handle particular types. For instance, if this type conforms to `Decodable`, then a JSON decoder is used on the data coming from the server. If it's typealiased to `Void`, then the extension can know to ignore the response. If it's `Data`, then it can deliver the response data unmodified.
An `ErrorResponse` type can be associated to define what value conforming to `Decodable` to use when parsing an error response from the server. This can be useful if your server returns a different JSON structure when there's an error versus a success. Often in a project, this can be defined globally and `typealias` can be used to associate this global type on all `RequestType`s.

``` swift
public protocol RequestType 
```

## Default Implementations

### `urlRequest(in:)`

Generates a `URLRequest` given the associated request value.

``` swift
public func urlRequest(in environment: EnvironmentType) throws -> URLRequest 
```

#### Parameters

  - environment: The environment in which to create the request

#### Throws

An `EndpointError` which describes the error filling in data to the associated `Endpoint`.

#### Returns

A `URLRequest` ready for requesting with all values from `self` filled in according to the associated `Endpoint`.

### `body`

``` swift
var body: Body 
```

### `pathComponents`

``` swift
var pathComponents: PathComponents 
```

### `parameters`

``` swift
var parameters: Parameters 
```

### `headerValues`

``` swift
var headerValues: HeaderValues 
```

### `responseDecoder`

``` swift
static var responseDecoder: ResponseDecoder 
```

### `errorDecoder`

``` swift
static var errorDecoder: ErrorDecoder 
```

### `bodyEncoder`

``` swift
static var bodyEncoder: BodyEncoder 
```

### `TaskError`

Shorthand for an `EndpointTaskError` with the request's generic `ErrorResponse`

``` swift
public typealias TaskError = EndpointTaskError<ErrorResponse>
```

## Requirements

### Response

``` swift
associatedtype Response
```

### ErrorResponse

``` swift
associatedtype ErrorResponse: Decodable = EmptyResponse
```

### Body

``` swift
associatedtype Body: Encodable = EmptyResponse
```

### PathComponents

``` swift
associatedtype PathComponents = Void
```

### Parameters

``` swift
associatedtype Parameters = Void
```

### HeaderValues

``` swift
associatedtype HeaderValues = Void
```

### BodyEncoder

``` swift
associatedtype BodyEncoder: EncoderType = JSONEncoder
```

### ErrorDecoder

``` swift
associatedtype ErrorDecoder: DecoderType = JSONDecoder
```

### ResponseDecoder

``` swift
associatedtype ResponseDecoder: DecoderType = JSONDecoder
```

### body

The instance of the associated `Body` type. Must be `Encodable`.

``` swift
var body: Body 
```

### pathComponents

The instance of the associated `PathComponents` type. Used for filling in request data into the path template of the endpoint.
If none are necessary, this can be `Void`

``` swift
var pathComponents: PathComponents 
```

### parameters

The instance of the associated `Parameters` type. Used for filling in request data into the query and form parameters of the endpoint.

``` swift
var parameters: Parameters 
```

### headerValues

The instance of the associated `Headers` type. Used for filling in request data into the headers of the endpoint.

``` swift
var headerValues: HeaderValues 
```

### bodyEncoder

The decoder instance to use when decoding the associated `Body` type

``` swift
static var bodyEncoder: BodyEncoder 
```

### errorDecoder

The decoder instance to use when decoding the associated `ErrorResponse` type

``` swift
static var errorDecoder: ErrorDecoder 
```

### responseDecoder

The decoder instance to use when decoding the associated `Response` type

``` swift
static var responseDecoder: ResponseDecoder 
```

### endpoint

``` swift
static var endpoint: Endpoint<Self> 
```

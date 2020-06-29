# RequestType

``` swift
public protocol RequestType
```

## Requirements

## Response

``` swift
associatedtype Response
```

## ErrorResponse

``` swift
associatedtype ErrorResponse
```

## Body

``` swift
associatedtype Body
```

## PathComponents

``` swift
associatedtype PathComponents
```

## Parameters

``` swift
associatedtype Parameters
```

## Headers

``` swift
associatedtype Headers
```

## BodyEncoder

``` swift
associatedtype BodyEncoder
```

## ErrorDecoder

``` swift
associatedtype ErrorDecoder
```

## ResponseDecoder

``` swift
associatedtype ResponseDecoder
```

## body

The instance of the associated `Body` type. Must be `Encodable`.

``` swift
var body: Body
```

## pathComponents

The instance of the associated `PathComponents` type. Used for filling in request data into the path template of the endpoint.
If none are necessary, this can be `Void`

``` swift
var pathComponents: PathComponents
```

## parameters

The instance of the associated `Parameters` type. Used for filling in request data into the query and form parameters of the endpoint.

``` swift
var parameters: Parameters
```

## headers

The instance of the associated `Headers` type. Used for filling in request data into the headers of the endpoint.

``` swift
var headers: Headers
```

## bodyEncoder

The decoder instance to use when decoding the associated `Body` type

``` swift
var bodyEncoder: BodyEncoder
```

## errorDecoder

The decoder instance to use when decoding the associated `ErrorResponse` type

``` swift
var errorDecoder: ErrorDecoder
```

## responseDecoder

The decoder instance to use when decoding the associated `Response` type

``` swift
var responseDecoder: ResponseDecoder
```

## endpoint

``` swift
var endpoint: Endpoint<Self>
```

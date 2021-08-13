# Types

  - [EndpointError](https://github.com/velos/Endpoints/wiki/EndpointError)
  - [Parameter](https://github.com/velos/Endpoints/wiki/Parameter)
  - [HeaderField](https://github.com/velos/Endpoints/wiki/HeaderField)
  - [Method](https://github.com/velos/Endpoints/wiki/Method):
    The HTTP Method
  - [EndpointTaskError](https://github.com/velos/Endpoints/wiki/EndpointTaskError):
    A error when creating or requesting an Endpoint
  - [HeaderCategory](https://github.com/velos/Endpoints/wiki/HeaderCategory):
    The Header category.
    See: https://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html\#sec4.2
  - [EmptyResponse](https://github.com/velos/Endpoints/wiki/EmptyResponse):
    A placeholder type for representing empty encodable or decodable Body values and ErrorResponse values.
  - [Endpoint](https://github.com/velos/Endpoints/wiki/Endpoint)
  - [Headers](https://github.com/velos/Endpoints/wiki/Headers):
    An HTTP header name and category
  - [PathTemplate](https://github.com/velos/Endpoints/wiki/PathTemplate):
    A template representing a URL path
  - [PathTemplate.StringInterpolation](https://github.com/velos/Endpoints/wiki/PathTemplate_StringInterpolation)

# Protocols

  - [EncoderType](https://github.com/velos/Endpoints/wiki/EncoderType)
  - [DecoderType](https://github.com/velos/Endpoints/wiki/DecoderType)
  - [RequestType](https://github.com/velos/Endpoints/wiki/RequestType):
    The `Response` is an associated type which defines the response from the server. Note that this is just type information which helpers, such as the built-in `URLSession` extensions, can use to know how to handle particular types. For instance, if this type conforms to `Decodable`, then a JSON decoder is used on the data coming from the server. If it's typealiased to `Void`, then the extension can know to ignore the response. If it's `Data`, then it can deliver the response data unmodified.
    An `ErrorResponse` type can be associated to define what value conforming to `Decodable` to use when parsing an error response from the server. This can be useful if your server returns a different JSON structure when there's an error versus a success. Often in a project, this can be defined globally and `typealias` can be used to associate this global type on all `RequestType`s.
  - [EnvironmentType](https://github.com/velos/Endpoints/wiki/EnvironmentType)
  - [ParameterRepresentable](https://github.com/velos/Endpoints/wiki/ParameterRepresentable):
    A type that can be converted for use on the value of a Parameter
  - [PathRepresentable](https://github.com/velos/Endpoints/wiki/PathRepresentable)

# Extensions

  - [Array](https://github.com/velos/Endpoints/wiki/Array)
  - [Bool](https://github.com/velos/Endpoints/wiki/Bool)
  - [Date](https://github.com/velos/Endpoints/wiki/Date)
  - [Double](https://github.com/velos/Endpoints/wiki/Double)
  - [Int](https://github.com/velos/Endpoints/wiki/Int)
  - [Optional](https://github.com/velos/Endpoints/wiki/Optional)
  - [String](https://github.com/velos/Endpoints/wiki/String)
  - [TimeZone](https://github.com/velos/Endpoints/wiki/TimeZone)
  - [URLSession](https://github.com/velos/Endpoints/wiki/URLSession)

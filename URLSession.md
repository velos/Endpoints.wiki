# Extensions on URLSession

## Methods

### `endpointTask(in:with:completion:)`

Creates a session data task using the Endpoint associated with the passed in request on the passed in environment.
This function does not expect a result value from the endpoint.
Note:​ This does not start the request. That must be done with `resume()`.

``` swift
public func endpointTask<T: RequestType>(in environment: EnvironmentType, with request: T, completion: @escaping (Result<T.Response, T.TaskError>) -> Void) throws -> URLSessionDataTask where T.Response == Void 
```

#### Parameters

  - environment: An instance conforming to EnvironmentType, which is used to build the full request.
  - request: The request data to use when filling in the Endpoint
  - completion: The completion handler to call when the load request is complete. This handler is executed on the delegate queue.

#### Throws

Throws an `EndpointTaskError` of `.endpointError(EndpointError)` if there is an issue constructing the request.

#### Returns

The new session data task.

### `endpointTask(in:with:completion:)`

Creates a session data task using the Endpoint associated with the passed in request on the passed in environment.
This function expects a result value of `Data`.
Note:​ This does not start the request. That must be done with `resume()`.

``` swift
public func endpointTask<T: RequestType>(in environment: EnvironmentType, with request: T, completion: @escaping (Result<T.Response, T.TaskError>) -> Void) throws -> URLSessionDataTask where T.Response == Data 
```

#### Parameters

  - environment: An instance conforming to EnvironmentType, which is used to build the full request.
  - request: The request data to use when filling in the Endpoint
  - completion: The completion handler to call when the load request is complete. This handler is executed on the delegate queue.

#### Throws

Throws an `EndpointTaskError` of `.endpointError(EndpointError)` if there is an issue constructing the request.

#### Returns

The new session data task.

### `endpointTask(in:with:completion:)`

Creates a session data task using the Endpoint associated with the passed in request on the passed in environment.
This function expects a result value which is `Decodable`.
Note:​ This does not start the request. That must be done with `resume()`.

``` swift
public func endpointTask<T: RequestType>(in environment: EnvironmentType, with request: T, completion: @escaping (Result<T.Response, T.TaskError>) -> Void) throws -> URLSessionDataTask where T.Response: Decodable 
```

#### Parameters

  - environment: An instance conforming to EnvironmentType, which is used to build the full request.
  - request: The request data to use when filling in the Endpoint
  - completion: The completion handler to call when the load request is complete. This handler is executed on the delegate queue.

#### Throws

Throws an `EndpointTaskError` of `.endpointError(EndpointError)` if there is an issue constructing the request.

#### Returns

The new session data task.

### `endpointPublisher(in:with:)`

Creates a publisher and starts the request for the given Endpoint. This function does not expect a result value from the endpoint.

``` swift
public func endpointPublisher<T: RequestType>(in environment: EnvironmentType, with request: T) -> AnyPublisher<T.Response, T.TaskError> where T.Response == Void 
```

#### Parameters

  - environment: The environment with which to make the request
  - request: The request data to insert into the Endpoint

#### Returns

A Publisher which fetches the Endpoints contents. Any failures when creating the request are sent as errors in the Publisher

### `endpointPublisher(in:with:)`

Creates a publisher and starts the request for the given Endpoint. This function expects a result value of `Data`.

``` swift
public func endpointPublisher<T: RequestType>(in environment: EnvironmentType, with request: T) -> AnyPublisher<T.Response, T.TaskError> where T.Response == Data 
```

#### Parameters

  - environment: The environment with which to make the request
  - request: The request data to insert into the Endpoint

#### Returns

A Publisher which fetches the Endpoints contents. Any failures when creating the request are sent as errors in the Publisher

### `endpointPublisher(in:with:)`

Creates a publisher and starts the request for the given Endpoint. This function expects a result value which is `Decodable`.

``` swift
public func endpointPublisher<T: RequestType>(in environment: EnvironmentType, with request: T) -> AnyPublisher<T.Response, T.TaskError> where T.Response: Decodable 
```

#### Parameters

  - environment: The environment with which to make the request
  - request: The request data to insert into the Endpoint

#### Returns

A Publisher which fetches the Endpoints contents. Any failures when creating the request are sent as errors in the Publisher

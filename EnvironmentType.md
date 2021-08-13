# EnvironmentType

``` swift
public protocol EnvironmentType 
```

## Default Implementations

### `requestProcessor`

``` swift
var requestProcessor: (URLRequest) -> URLRequest 
```

## Requirements

### baseUrl

The baseUrl of the Environment

``` swift
var baseUrl: URL 
```

### requestProcessor

Processes the built URLRequest right before sending in order to attach any Environment related authentication or data to the outbound request

``` swift
var requestProcessor: (URLRequest) -> URLRequest 
```

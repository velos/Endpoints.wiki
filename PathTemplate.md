# PathTemplate

A template representing a URL path

``` swift
public struct PathTemplate<T> 
```

## Inheritance

`ExpressibleByStringInterpolation`, `ExpressibleByStringLiteral`

## Nested Type Aliases

### `StringLiteralType`

``` swift
public typealias StringLiteralType = String
```

## Initializers

### `init()`

``` swift
public init() 
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral: String) 
```

### `init(stringInterpolation:)`

``` swift
public init(stringInterpolation: StringInterpolation) 
```

## Methods

### `path(with:)`

``` swift
public func path(with value: T) -> String 
```

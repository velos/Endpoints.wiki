# PathTemplate.StringInterpolation

``` swift
public struct StringInterpolation: StringInterpolationProtocol
```

## Inheritance

`StringInterpolationProtocol`

## Initializers

### `init(literalCapacity:interpolationCount:)`

``` swift
public init(literalCapacity: Int, interpolationCount: Int)
```

## Properties

### `path`

``` swift
var path: PathTemplate<T>
```

## Methods

### `appendLiteral(_:)`

``` swift
mutating public func appendLiteral(_ literal: String)
```

### `appendInterpolation(path:includesSlash:)`

``` swift
mutating public func appendInterpolation<U: PathRepresentable>(path value: KeyPath<T, U>, includesSlash: Bool = true)
```

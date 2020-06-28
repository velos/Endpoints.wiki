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

## Properties

### `pathComponents`

``` swift
var pathComponents: [RepresentableInfo]
```

### `keyPathComponents`

``` swift
var keyPathComponents: [(Int, PartialKeyPath<T>, Bool)]
```

### `currentIndex`

``` swift
var currentIndex: Int
```

## Methods

### `append(path:indexOverride:includesSlash:)`

``` swift
mutating func append(path: PathRepresentable, indexOverride: Int? = nil, includesSlash: Bool = true)
```

### `append(keyPath:indexOverride:includesSlash:)`

``` swift
mutating func append(keyPath: PartialKeyPath<T>, indexOverride: Int? = nil, includesSlash: Bool = true)
```

### `append(template:)`

``` swift
mutating func append(template: PathTemplate<T>)
```

### `path(with:)`

``` swift
public func path(with value: T) -> String
```

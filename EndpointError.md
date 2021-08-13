# EndpointError

``` swift
public enum EndpointError: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `invalid`

``` swift
case invalid(components: URLComponents, relativeTo: URL)
```

### `invalidQuery`

``` swift
case invalidQuery(named: String, type: Any.Type)
```

### `invalidForm`

``` swift
case invalidForm(named: String, type: Any.Type)
```

### `invalidHeader`

``` swift
case invalidHeader(named: String, type: Any.Type)
```

### `invalidBody`

``` swift
case invalidBody(Error)
```

# EndpointError

``` swift
public enum EndpointError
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

### `invalidBodyParameter`

``` swift
case invalidBodyParameter
```

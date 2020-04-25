# Parameter

``` swift
public enum Parameter<T>
```

## Enumeration Cases

### `form`

``` swift
case form(key: String, value: PartialKeyPath<T>)
```

### `formValue`

``` swift
case formValue(key: String, value: PathRepresentable)
```

### `query`

``` swift
case query(key: String, value: PartialKeyPath<T>)
```

### `queryValue`

``` swift
case queryValue(key: String, value: PathRepresentable)
```

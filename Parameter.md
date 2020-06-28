# Parameter

``` swift
public enum Parameter<T>
```

## Enumeration Cases

### `form`

``` swift
case form(: String, path: PartialKeyPath<T>)
```

### `formValue`

``` swift
case formValue(: String, value: PathRepresentable)
```

### `query`

``` swift
case query(: String, path: PartialKeyPath<T>)
```

### `queryValue`

``` swift
case queryValue(: String, value: PathRepresentable)
```

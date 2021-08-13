# DecoderType

``` swift
public protocol DecoderType 
```

## Requirements

### decode(\_:​from:​)

``` swift
func decode<T: Decodable>(_ type: T.Type, from data: Data) throws -> T
```

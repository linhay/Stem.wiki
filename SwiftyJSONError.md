# SwiftyJSONError

``` swift
public enum SwiftyJSONError
```

## Inheritance

`CustomNSError`, `Int`, `Swift.Error`

## Enumeration Cases

### `unsupportedType`

``` swift
case unsupportedType
```

### `indexOutOfBounds`

``` swift
case indexOutOfBounds
```

### `elementTooDeep`

``` swift
case elementTooDeep
```

### `wrongType`

``` swift
case wrongType
```

### `notExist`

``` swift
case notExist
```

### `invalidJSON`

``` swift
case invalidJSON
```

## Properties

### `errorDomain`

return the error domain of SwiftyJSONError

``` swift
var errorDomain: String
```

### `errorCode`

return the error code of SwiftyJSONError

``` swift
var errorCode: Int
```

### `errorUserInfo`

return the userInfo of SwiftyJSONError

``` swift
var errorUserInfo: [String: Any]
```

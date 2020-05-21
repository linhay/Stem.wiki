# RegexPattern

``` swift
public enum RegexPattern
```

## Enumeration Cases

### `none`

``` swift
case none
```

### `ipv4`

``` swift
case ipv4
```

### `url`

``` swift
case url
```

### `phone`

``` swift
case phone
```

### `email`

``` swift
case email
```

### `number`

``` swift
case number(equal: Int)
```

### `numbers`

``` swift
case numbers(low: Int, upper: Int)
```

### `isPositiveInteger`

``` swift
case isPositiveInteger
```

### `double`

``` swift
case double(prefix: Int, suffix: Int)
```

### `custom`

``` swift
case custom(str: String)
```

## Properties

### `pattern`

``` swift
var pattern: String
```

## Methods

### `==(lsh:rsh:)`

``` swift
static func ==(lsh: RegexPattern, rsh: RegexPattern) -> Bool
```

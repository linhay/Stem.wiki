# OBJC.Method

``` swift
public class Method
```

## Inheritance

`CustomStringConvertible`

## Initializers

### `init(value:)`

``` swift
public init(value: OpaquePointer)
```

## Properties

### `pointer`

``` swift
let pointer: OpaquePointer
```

### `imp`

``` swift
var imp: IMP
```

### `typeEncoding`

函数类型编码

``` swift
var typeEncoding: String?
```

### `argTypes`

参数类型

``` swift
var argTypes: [OBJC.Encode]
```

### `returnType`

返回值类型

``` swift
var returnType: OBJC.Encode
```

### `selector`

Selector

``` swift
var selector: Selector
```

### `description`

``` swift
var description: String
```

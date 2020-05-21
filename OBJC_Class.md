# OBJC.Class

类型

``` swift
public struct Class
```

## Inheritance

`CustomStringConvertible`

## Initializers

### `init(type:)`

``` swift
public init(type: AnyClass)
```

### `init?(name:bundle:)`

``` swift
public init?(name: String, bundle: Bundle = Bundle.main)
```

### `init?(name:bundle:)`

``` swift
public init?(name: UnsafePointer<Int8>, bundle: Bundle = Bundle.main)
```

## Properties

### `type`

类型实例

``` swift
var type: AnyClass
```

### `name`

类型名

``` swift
var name: String
```

### `bundle`

所在 bundle

``` swift
var bundle: Bundle
```

### `metaClass`

元类

``` swift
var metaClass: OBJC.Class?
```

### `description`

``` swift
var description: String
```

### `methods`

获取方法列表

``` swift
var methods: [OBJC.Method]
```

#### Parameters

  - classType: - classType: 所属类型

#### Returns

方法列表

### `properties`

获取属性列表

``` swift
var properties: [OBJC.Property]
```

#### Parameters

  - classType: - classType: 所属类型

#### Returns

属性列表

### `protocols`

获取协议列表

``` swift
var protocols: [Protocol]
```

#### Parameters

  - classType: - classType: 所属类型

#### Returns

协议列表

### `ivars`

成员变量列表

``` swift
var ivars: [Ivar]
```

#### Parameters

  - classType: - classType: 类型

#### Returns

成员变量

## Methods

### `load(_:)`

加载动态库

``` swift
@discardableResult static func load(_ path: String) -> Bool
```

#### Parameters

  - path: - path: 动态库路径

### `new()`

初始化实例

``` swift
func new() -> OBJC.Object?
```

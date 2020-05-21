# Device

``` swift
public class Device
```

## Properties

### `wlanAddress`

<dl>
<dt><code>!os(watchOS) && canImport(SystemConfiguration)</code></dt>
<dd>

获取局域网IP

``` swift
var wlanAddress: String?
```

</dd>
</dl>

### `cpu`

``` swift
let cpu
```

### `diskSpace`

磁盘空间

``` swift
let diskSpace
```

### `memorySpace`

内存空间

``` swift
let memorySpace
```

### `type`

设备类型

``` swift
var type: Type
```

### `version`

设备版本类型

``` swift
var version: Version
```

### `versionCode`

apple 机型内部版本标识

``` swift
let versionCode: String
```

### `info`

``` swift
let info: (type: Type, version: Version)
```

### `isHasNotch`

是否存在刘海

``` swift
var isHasNotch: Bool
```

### `isSupportTaptic`

是否支持 Taptic Engine 功能

``` swift
var isSupportTaptic: Bool
```

### `isJailbroken`

是否越狱

``` swift
var isJailbroken: Bool
```

## Methods

### `` `is`(type:) ``

判断设备类型

``` swift
static func `is`(type: Type) -> Bool
```

#### Parameters

  - type: - type: 设备类型

#### Returns

true or false

### `` `is`(version:) ``

判断设备版本

``` swift
static func `is`(version: Version) -> Bool
```

#### Parameters

  - version: - version: 设备版本

#### Returns

true or false

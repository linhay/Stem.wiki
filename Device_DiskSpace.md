# Device.DiskSpace

``` swift
struct DiskSpace
```

## Properties

### `free`

磁盘剩余空间 byte

``` swift
var free: Int
```

### `total`

磁盘空间总量 byte

``` swift
var total: Int
```

### `used`

磁盘空间使用量 byte

``` swift
var used: Int
```

### `attributesOfFileSystem`

``` swift
var attributesOfFileSystem: [FileAttributeKey: Any]
```

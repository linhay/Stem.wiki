# DiskFileStorage

``` swift
public class DiskFileStorage
```

## Initializers

### `init(type:)`

``` swift
public init(type: PathType = PathType.document(folder: "default"))
```

## Properties

### `manager`

``` swift
let manager
```

### `encode`

``` swift
let encode
```

### `decode`

``` swift
let decode
```

### `folderPath`

``` swift
let folderPath: String
```

### `path`

``` swift
var path: String
```

### `queue`

``` swift
var queue: DispatchQueue
```

## Methods

### `size()`

``` swift
func size() throws -> UInt64
```

### `files()`

``` swift
func files() throws -> [File]
```

### `set(value:for:)`

``` swift
func set<T: Codable>(value: T, for key: String) -> Bool
```

### `get(key:)`

``` swift
func get<T: Codable>(key: String) -> T?
```

### `set(data:for:completion:)`

``` swift
func set(data: Data?, for key: String, completion: ((Bool) -> Void)? = nil)
```

### `get(key:completion:)`

``` swift
func get(key: String, completion: ((Data?) -> Void)? = nil)
```

### `set(data:for:)`

``` swift
func set(data: Data?, for key: String) -> Bool
```

### `get(key:)`

``` swift
func get(key: String) -> Data?
```

### `createDirectoryIfNeeded(url:)`

``` swift
private func createDirectoryIfNeeded(url: String) throws
```

### `removeAll()`

``` swift
func removeAll() -> Bool
```

### `remove(key:)`

``` swift
func remove(key: String) -> Bool
```

### `remove(expired:)`

``` swift
func remove(expired before: Date) -> Bool
```

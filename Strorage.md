# Strorage

``` swift
public class Strorage
```

## Properties

### `memory`

``` swift
var memory: MemoryStrorage
```

### `disk`

``` swift
var disk: DiskFileStorage?
```

## Methods

### `set(value:for:)`

``` swift
func set<T: Codable>(value: T?, for key: String) -> Bool
```

### `get(key:)`

``` swift
func get<T: Codable>(key: String) -> T?
```

### `remove(key:)`

``` swift
func remove(key: String)
```

### `removeAll()`

``` swift
func removeAll()
```

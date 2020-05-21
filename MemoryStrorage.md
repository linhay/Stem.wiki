# MemoryStrorage

``` swift
public class MemoryStrorage
```

## Initializers

### `init()`

``` swift
init()
```

## Properties

### `cache`

``` swift
var cache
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

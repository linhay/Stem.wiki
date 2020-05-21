# Index

``` swift
public enum Index<T: Any>
```

## Inheritance

`Comparable`

## Enumeration Cases

### `array`

``` swift
case array(: Int)
```

### `dictionary`

``` swift
case dictionary(: DictionaryIndex<String, T>)
```

### `null`

``` swift
case null
```

## Methods

### `==(lhs:rhs:)`

``` swift
static public func ==(lhs: Index, rhs: Index) -> Bool
```

### `<(lhs:rhs:)`

``` swift
static public func <(lhs: Index, rhs: Index) -> Bool
```

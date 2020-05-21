# Delegate

``` swift
public class Delegate<Input, Output>
```

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `block`

``` swift
var block: ((Input) -> Output?)?
```

## Methods

### `delegate(on:block:)`

``` swift
public func delegate<T: AnyObject>(on target: T, block: ((T, Input) -> Output)?)
```

### `call(_:)`

``` swift
public func call(_ input: Input) -> Output?
```

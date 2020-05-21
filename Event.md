# Event

``` swift
public class Event<Value>
```

## Initializers

### `init(key:parsable:)`

``` swift
public convenience init(key: String, parsable: EventParsable<Value>.Type? = nil)
```

### `init(key:parsable:)`

``` swift
public init(key: Notification.Name, parsable: EventParsable<Value>.Type? = nil)
```

## Properties

### `key`

``` swift
let key: Notification.Name
```

### `parsable`

``` swift
let parsable: EventParsable<Value>.Type?
```

## Methods

### `accept(_:)`

``` swift
func accept(_ value: Value?)
```

### `subscribe(queue:using:)`

``` swift
func subscribe(queue: OperationQueue? = nil, using block: @escaping (Value?) -> Void) -> EventToken
```

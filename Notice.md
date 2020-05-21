# Notice

``` swift
public class Notice<Parsable: NoticeParsable>
```

## Initializers

### `init(key:)`

``` swift
public convenience init(key: String)
```

### `init(key:)`

``` swift
public init(key: Notification.Name)
```

## Properties

### `key`

``` swift
let key: Notification.Name
```

## Methods

### `accept(_:)`

``` swift
func accept(_ parsable: Parsable)
```

### `subscribe(by:queue:using:)`

``` swift
func subscribe(by object: NSObject, queue: OperationQueue? = nil, using block: @escaping (Parsable) -> Void)
```

### `subscribe(by:queue:using:)`

``` swift
func subscribe(by object: NoticeProtocol, queue: OperationQueue? = nil, using block: @escaping (Parsable) -> Void)
```

### `subscribe(queue:using:)`

``` swift
private func subscribe(queue: OperationQueue? = nil, using block: @escaping (Parsable) -> Void) -> NoticeToken
```

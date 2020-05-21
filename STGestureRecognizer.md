# STGestureRecognizer

``` swift
public final class STGestureRecognizer: UIGestureRecognizer
```

## Inheritance

`UIGestureRecognizer`

## Properties

### `startPoint`

``` swift
var startPoint: CGPoint
```

### `lastPoint`

``` swift
var lastPoint: CGPoint
```

### `currentPoint`

``` swift
var currentPoint: CGPoint
```

### `actionStore`

``` swift
var actionStore: [State: ((_ gesture: STGestureRecognizer, _ state: State) -> Void)]
```

## Methods

### `touchesBegan(_:with:)`

``` swift
public override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent)
```

### `touchesMoved(_:with:)`

``` swift
public override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent)
```

### `touchesEnded(_:with:)`

``` swift
public override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent)
```

### `touchesCancelled(_:with:)`

``` swift
public override func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent)
```

### `add(for:action:)`

``` swift
public func add(for state: State, action: ((_ gesture: STGestureRecognizer, _ state: State) -> Void)?)
```

### `reset()`

``` swift
public override func reset()
```

### `cancel()`

``` swift
public func cancel()
```

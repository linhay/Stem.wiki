# CIFilter.Transition.BarsSwipeTransition

``` swift
public struct BarsSwipeTransition: CIFilterContainerProtocol
```

## Inheritance

[`CIFilterContainerProtocol`](/CIFilterContainerProtocol)

## Initializers

### `init()`

``` swift
init()
```

## Properties

### `filter`

``` swift
var filter: CIFilter
```

### `image`

A CIImage object whose display name is Image.

``` swift
var image: CIImage?
```

### `targetImage`

A CIImage object whose display name is Target Image.

``` swift
var targetImage: CIImage?
```

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 3.14

``` swift
var angle: NSNumber
```

### `width`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 30.00

``` swift
var width: NSNumber
```

### `barOffset`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Bar Offset.
Default value: 10.00

``` swift
var barOffset: NSNumber
```

### `time`

An NSNumber object whose attribute type is CIAttributeTypeTime and whose display name is Time.
Default value: 0.00

``` swift
var time: NSNumber
```

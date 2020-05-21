# CIFilter.Transition.ModTransition

``` swift
public struct ModTransition: CIFilterContainerProtocol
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

### `center`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `time`

An NSNumber object whose attribute type is CIAttributeTypeTime and whose display name is Time.
Default value: 0.00

``` swift
var time: NSNumber
```

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 2.00

``` swift
var angle: NSNumber
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 150.00

``` swift
var radius: NSNumber
```

### `compression`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Compression.
Default value: 300.00

``` swift
var compression: NSNumber
```

# CIFilter.Blur.MotionBlur

and later and in iOS 9 and later.

``` swift
public struct MotionBlur: CIFilterContainerProtocol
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

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 20.00

``` swift
var radius: NSNumber
```

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 0.00

``` swift
var angle: NSNumber
```

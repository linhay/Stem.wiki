# CIFilter.DistortionEffect.CircularWrap

Discussion
The distortion of the image increases with the distance from the center of the circle.

``` swift
public struct CircularWrap: CIFilterContainerProtocol
```

and later and in iOS 9 and later.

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

### `center`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 150.00

``` swift
var radius: NSNumber
```

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 0.00

``` swift
var angle: NSNumber
```

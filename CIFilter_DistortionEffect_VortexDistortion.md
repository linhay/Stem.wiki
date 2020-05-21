# CIFilter.DistortionEffect.VortexDistortion

Discussion
You can specify the number of rotations as well the center and radius of the effect.

``` swift
public struct VortexDistortion: CIFilterContainerProtocol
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

### `center`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 300.00

``` swift
var radius: NSNumber
```

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 56.55

``` swift
var angle: NSNumber
```

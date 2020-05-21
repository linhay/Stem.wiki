# CIFilter.GeometryAdjustment.LanczosScaleTransform

Discussion
You typically use this filter to scale down an image.

``` swift
public struct LanczosScaleTransform: CIFilterContainerProtocol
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

### `scale`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Scale.
Default value: 1.00

``` swift
var scale: NSNumber
```

### `aspectRatio`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Aspect Ratio.
Default value: 1.00

``` swift
var aspectRatio: NSNumber
```

# CIFilter.GeometryAdjustment.StraightenFilter

Discussion
The image is scaled and cropped so that the rotated image fits the extent of the input image.

``` swift
public struct StraightenFilter: CIFilterContainerProtocol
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

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Angle.
Default value: 0.00

``` swift
var angle: NSNumber
```

# CIFilter.GeometryAdjustment.Crop

Discussion
The size and shape of the cropped image depend on the rectangle you specify.

``` swift
public struct Crop: CIFilterContainerProtocol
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

### `rectangle`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is Rectangle.
Default value: \[0 0 300 300\]

``` swift
var rectangle: CIVector
```

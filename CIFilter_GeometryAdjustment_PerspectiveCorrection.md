# CIFilter.GeometryAdjustment.PerspectiveCorrection

Discussion
The extent of the rectangular output image varies based on the size and placement of the specified quadrilateral region in the input image.

``` swift
public struct PerspectiveCorrection: CIFilterContainerProtocol
```

Available in OS X v10.10 and later and in iOS 8.0 and later.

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

### `topLeft`

The point in the input image to be mapped to the top left corner of the output image.
A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Top Left.
Default value: \[118 484\] Identity: (null)

``` swift
var topLeft: CIVector
```

### `topRight`

The point in the input image to be mapped to the top right corner of the output image.
A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Top Right.
Default value: \[646 507\] Identity: (null)

``` swift
var topRight: CIVector
```

### `bottomRight`

The point in the input image to be mapped to the bottom right corner of the output image.
A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Bottom Right.
Default value: \[548 140\] Identity: (null)

``` swift
var bottomRight: CIVector
```

### `bottomLeft`

The point in the input image to be mapped to the bottom left corner of the output image.
A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Bottom Left.
Default value: \[155 153\] Identity: (null)

``` swift
var bottomLeft: CIVector
```

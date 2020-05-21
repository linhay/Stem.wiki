# CIFilter.GeometryAdjustment.PerspectiveTransformWithExtent

Discussion
You can use the perspective filter to skew an the portion of the image defined by extent. See CIPerspectiveTransform for an example of the output of this filter when you supply the input image size as the extent.

``` swift
public struct PerspectiveTransformWithExtent: CIFilterContainerProtocol
```

Available in iOS 6.0 and later.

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

### `extent`

A CIVector object whose whose attribute type is CIAttributeTypeRectangle. If you pass \[image extent\] you’ll get the same result as using the CIPerspectiveTransform filter.

``` swift
var extent: CIVector?
```

### `topLeft`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Top Left.
Default value: \[118 484\]

``` swift
var topLeft: CIVector
```

### `topRight`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Top Right.
Default value: \[646 507\]

``` swift
var topRight: CIVector
```

### `bottomRight`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Bottom Right.
Default value: \[548 140\]

``` swift
var bottomRight: CIVector
```

### `bottomLeft`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Bottom Left.
Default value: \[155 153\]

``` swift
var bottomLeft: CIVector
```

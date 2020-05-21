# CIFilter.ColorEffect.ColorCubeWithColorSpace

Discussion
See CIColorCube for more details on the color cube operation. To provide a CGColorSpaceRef object as the input parameter, cast it to type id. With the default color space (null), which is equivalent to kCGColorSpaceGenericRGBLinear, this filter’s effect is identical to that of CIColorCube.
Figure 24 uses the same color cube as Figure 23, but with the sRGB color space.

``` swift
public struct ColorCubeWithColorSpace: CIFilterContainerProtocol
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

### `cubeDimension`

An NSNumber object whose attribute type is CIAttributeTypeCount and whose display name is Cube Dimension.
Default value: 2.00 Minimum: 2.00 Maximum: 128.00 Identity: 2.00

``` swift
var cubeDimension: NSNumber
```

### `cubeData`

An NSData object whose display name is Cube Data.

``` swift
var cubeData: Data?
```

### `colorSpace`

An CGColorSpaceRef object whose display name is ColorSpace.

``` swift
var colorSpace: CGColorSpace?
```

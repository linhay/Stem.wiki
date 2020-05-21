# CIFilter.ColorAdjustment.ToneCurve

Discussion
The input points are five x,y values that are interpolated using a spline curve. The curve is applied in a perceptual (gamma 2) version of the working space.

``` swift
public struct ToneCurve: CIFilterContainerProtocol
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

### `point0`

A CIVector object whose attribute type is CIAttributeTypeOffset.
Default value: \[0, 0\]

``` swift
var point0: CIVector
```

### `point1`

A CIVector object whose attribute type is CIAttributeTypeOffset.
Default value: \[0.25, 0.25\]

``` swift
var point1: CIVector
```

### `point2`

A CIVector object whose attribute type is CIAttributeTypeOffset.
Default value: \[0.5, 0.5\]

``` swift
var point2: CIVector
```

### `point3`

A CIVector object whose attribute type is CIAttributeTypeOffset.
Default value: \[0.75, 0.75\]

``` swift
var point3: CIVector
```

### `point4`

A CIVector object whose attribute type is CIAttributeTypeOffset.
Default value: \[1, 1\]

``` swift
var point4: CIVector
```

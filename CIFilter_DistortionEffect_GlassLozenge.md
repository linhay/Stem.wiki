# CIFilter.DistortionEffect.GlassLozenge

and later and in iOS 9 and later.

``` swift
public struct GlassLozenge: CIFilterContainerProtocol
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

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Point 1.
Default value: \[150 150\]

``` swift
var point0: CIVector
```

### `point1`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Point 2.
Default value: \[350 150\]

``` swift
var point1: CIVector
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 100.00

``` swift
var radius: NSNumber
```

### `refraction`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Refraction.
Default value: 1.70

``` swift
var refraction: NSNumber
```

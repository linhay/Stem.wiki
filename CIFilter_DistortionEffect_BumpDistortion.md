# CIFilter.DistortionEffect.BumpDistortion

Discussion
The bump can be concave or convex.

``` swift
public struct BumpDistortion: CIFilterContainerProtocol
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

### `scale`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Scale.
Default value: 0.50

``` swift
var scale: NSNumber
```

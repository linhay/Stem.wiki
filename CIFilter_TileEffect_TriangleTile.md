# CIFilter.TileEffect.TriangleTile

and later and in iOS 9 and later.

``` swift
public struct TriangleTile: CIFilterContainerProtocol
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

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 0.00

``` swift
var angle: NSNumber
```

### `width`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 100.00

``` swift
var width: NSNumber
```

# CIFilter.TileEffect.OpTile

and later and in iOS 9 and later.

``` swift
public struct OpTile: CIFilterContainerProtocol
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

### `scale`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Scale.
Default value: 2.80

``` swift
var scale: NSNumber
```

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 0.00

``` swift
var angle: NSNumber
```

### `width`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 65.00

``` swift
var width: NSNumber
```

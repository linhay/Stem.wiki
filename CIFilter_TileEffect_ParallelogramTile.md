# CIFilter.TileEffect.ParallelogramTile

and later and in iOS 9 and later.

``` swift
public struct ParallelogramTile: CIFilterContainerProtocol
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

### `acuteAngle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Acute Angle.
Default value: 1.57

``` swift
var acuteAngle: NSNumber
```

### `width`

The width, along with the inputCenter parameter, defines the portion of the image to tile. An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 100.00

``` swift
var width: NSNumber
```

# CIFilter.TileEffect.TriangleKaleidoscope

Available in OS X v10.11 and later and in iOS 6.0 and later.

``` swift
public struct TriangleKaleidoscope: CIFilterContainerProtocol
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

### `point`

A CIVector object whose attribute type is CIAttributeTypePosition.
Default value: \[150 150\]

``` swift
var point: CIVector
```

### `size`

A NSNumber object whose attribute type is CIAttributeTypeScalar.
Default value: 700.00

``` swift
var size: NSNumber
```

### `rotation`

An NSNumber object whose attribute type is CIAttributeTypeAngle.
Default value: –0.36

``` swift
var rotation: NSNumber
```

### `decay`

An NSNumber object whose attribute type is CIAttributeTypeScalar.
Default: 0.85

``` swift
var decay: NSNumber?
```

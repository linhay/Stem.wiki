# CIFilter.DistortionEffect.Droste

and later and in iOS 9 and later.

``` swift
public struct Droste: CIFilterContainerProtocol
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

### `insetPoint0`

A CIVector object whose attribute type is CIAttributeTypePosition.
Default value: \[200 200\]

``` swift
var insetPoint0: CIVector
```

### `insetPoint1`

A CIVector object whose attribute type is CIAttributeTypePosition.
Default value: \[400 400\]

``` swift
var insetPoint1: CIVector
```

### `strands`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 1

``` swift
var strands: NSNumber
```

### `periodicity`

An NSNumber object whose attribute type is CIAttributeTypeDistance.
Default value: 1

``` swift
var periodicity: NSNumber
```

### `rotation`

An NSNumber object whose attribute type is CIAttributeTypeDistance.
Default value: 0.00

``` swift
var rotation: NSNumber
```

### `zoom`

An NSNumber object whose attribute type is CIAttributeTypeScalar.
Default value: 1

``` swift
var zoom: NSNumber
```

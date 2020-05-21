# CIFilter.Transition.DisintegrateWithMaskTransition

``` swift
public struct DisintegrateWithMaskTransition: CIFilterContainerProtocol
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

### `targetImage`

A CIImage object whose display name is Target Image.

``` swift
var targetImage: CIImage?
```

### `maskImage`

A CIImage object whose display name is Mask Image.

``` swift
var maskImage: CIImage?
```

### `time`

An NSNumber object whose attribute type is CIAttributeTypeTime and whose display name is Time.
Default value: 0.00

``` swift
var time: NSNumber
```

### `shadowRadius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Shadow Radius.
Default value: 8.00

``` swift
var shadowRadius: NSNumber
```

### `shadowDensity`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Shadow Density.
Default value: 0.65

``` swift
var shadowDensity: NSNumber
```

### `shadowOffset`

A CIVector object whose attribute type is CIAttributeTypeOffset and whose display name is Shadow Offset.
Default value: \[0 -10\]

``` swift
var shadowOffset: CIVector
```

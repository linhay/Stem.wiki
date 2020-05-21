# CIFilter.ColorAdjustment.TemperatureAndTint

``` swift
public struct TemperatureAndTint: CIFilterContainerProtocol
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

### `neutral`

A CIVector object whose attribute type is CIAttributeTypeOffset and whose display name is Neutral.
Default value: \[6500, 0\]

``` swift
var neutral: CIVector
```

### `targetNeutral`

A CIVector object whose attribute type is CIAttributeTypeOffset and whose display name is TargetNeutral
Default value: \[6500, 0\]

``` swift
var targetNeutral: CIVector
```

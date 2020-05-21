# CIFilter.ColorEffect.Vignette

``` swift
public struct Vignette: CIFilterContainerProtocol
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

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 1.00

``` swift
var radius: NSNumber
```

### `intensity`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Intensity.
Default value: 0.0

``` swift
var intensity: NSNumber
```

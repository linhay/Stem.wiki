# CIFilter.ColorEffect.ColorMonochrome

``` swift
public struct ColorMonochrome: CIFilterContainerProtocol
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

### `color`

A CIColor object whose attribute type is CIAttributeTypeOpaqueColor and whose display name is Color.

``` swift
var color: CIColor?
```

### `intensity`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Intensity.
Default value: 1.00

``` swift
var intensity: NSNumber
```

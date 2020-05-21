# CIFilter.Blur.MaskedVariableBlur

Discussion
Shades of gray in the mask image vary the blur radius from zero (where the mask image is black) to the radius specified in the inputRadius parameter (where the mask image is white).

``` swift
public struct MaskedVariableBlur: CIFilterContainerProtocol
```

Available in OS X v10.10 and later.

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

### `mask`

A CIImage object whose display name is Mask.

``` swift
var mask: CIImage?
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 10.00 Minimum: 0.00 Maximum: 0.00 Slider minimum: 0.00 Slider maximum: 100.00 Identity: 0.00

``` swift
var radius: NSNumber
```

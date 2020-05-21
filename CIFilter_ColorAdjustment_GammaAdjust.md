# CIFilter.ColorAdjustment.GammaAdjust

Discussion
This filter is typically used to compensate for nonlinear effects of displays. Adjusting the gamma effectively changes the slope of the transition between black and white. It uses the following formula:
pow(s.rgb, vec3(power))
Note

``` swift
public struct GammaAdjust: CIFilterContainerProtocol
```

As with all color filters, this operation is performed in the working color space of the Core Image context (CIContext) executing the filter, using unpremultiplied pixel color values. If you see unexpected results, verify that your output and working color spaces are set up as intended.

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

### `power`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Power.
Default value: 0.75

``` swift
var power: NSNumber
```

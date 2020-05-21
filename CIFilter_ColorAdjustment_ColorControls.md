# CIFilter.ColorAdjustment.ColorControls

Discussion
To calculate saturation, this filter linearly interpolates between a grayscale image (saturation = 0.0) and the original image (saturation = 1.0). The filter supports extrapolation: For values large than 1.0, it increases saturation.
To calculate contrast, this filter uses the following formula:
(color.rgb - vec3(0.5)) \* contrast  +  vec3(0.5)
This filter calculates brightness by adding a bias value:
color.rgb + vec3(brightness)

``` swift
public struct ColorControls: CIFilterContainerProtocol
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

### `saturation`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Saturation.
Default value: 1.00

``` swift
var saturation: NSNumber
```

### `brightness`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Brightness.

``` swift
var brightness: NSNumber?
```

### `contrast`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Contrast.
Default value: 1.00

``` swift
var contrast: NSNumber
```

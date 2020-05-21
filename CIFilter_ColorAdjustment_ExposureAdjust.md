# CIFilter.ColorAdjustment.ExposureAdjust

Discussion
This filter multiplies the color values, as follows, to simulate exposure change by the specified F-stops:
s.rgb \* pow(2.0, ev)

``` swift
public struct ExposureAdjust: CIFilterContainerProtocol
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

### `eV`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is EV.
Default value: 0.50

``` swift
var eV: NSNumber
```

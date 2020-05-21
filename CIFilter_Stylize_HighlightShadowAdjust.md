# CIFilter.Stylize.HighlightShadowAdjust

``` swift
public struct HighlightShadowAdjust: CIFilterContainerProtocol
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

### `highlightAmount`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Highlight Amount.
Default value: 1.00

``` swift
var highlightAmount: NSNumber
```

### `shadowAmount`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Shadow Amount.

``` swift
var shadowAmount: NSNumber?
```

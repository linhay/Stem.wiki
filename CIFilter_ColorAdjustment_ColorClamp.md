# CIFilter.ColorAdjustment.ColorClamp

Discussion
At each pixel, color component values less than those in inputMinComponents will be increased to match those in inputMinComponents, and color component values greater than those in inputMaxComponents will be decreased to match those in inputMaxComponents.

``` swift
public struct ColorClamp: CIFilterContainerProtocol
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

### `minComponents`

RGBA values for the lower end of the range. A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is MinComponents.
Default value: \[0 0 0 0\] Identity: \[0 0 0 0\]

``` swift
var minComponents: CIVector
```

### `maxComponents`

RGBA values for the upper end of the range. A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is MaxComponents.
Default value: \[1 1 1 1\] Identity: \[1 1 1 1\]

``` swift
var maxComponents: CIVector
```

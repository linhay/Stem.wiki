# CIFilter.ColorEffect.ColorPosterize

Discussion
This filter flattens colors to achieve a look similar to that of a silk-screened poster.

``` swift
public struct ColorPosterize: CIFilterContainerProtocol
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

### `levels`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Levels.
Default value: 6.00

``` swift
var levels: NSNumber
```

# CIFilter.ColorEffect.MaskToAlpha

Discussion
The white values from the source image produce the inside of the mask; the black values become completely transparent.

``` swift
public struct MaskToAlpha: CIFilterContainerProtocol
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

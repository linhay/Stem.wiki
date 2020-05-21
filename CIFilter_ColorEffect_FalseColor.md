# CIFilter.ColorEffect.FalseColor

Discussion
False color is often used to process astronomical and other scientific data, such as ultraviolet and x-ray images.

``` swift
public struct FalseColor: CIFilterContainerProtocol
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

### `color0`

A CIColor object whose display name is Color 1.

``` swift
var color0: CIColor?
```

### `color1`

A CIColor object whose display name is Color 2.

``` swift
var color1: CIColor?
```

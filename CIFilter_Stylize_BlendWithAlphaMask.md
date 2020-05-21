# CIFilter.Stylize.BlendWithAlphaMask

Discussion
When a mask alpha value is 0.0, the result is the background. When the mask alpha value is 1.0, the result is the image.

``` swift
public struct BlendWithAlphaMask: CIFilterContainerProtocol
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

### `backgroundImage`

A CIImage object whose display name is Background Image.

``` swift
var backgroundImage: CIImage?
```

### `maskImage`

A CIImage object whose display name is Mask Image.

``` swift
var maskImage: CIImage?
```

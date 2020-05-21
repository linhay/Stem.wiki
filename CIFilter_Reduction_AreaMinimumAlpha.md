# CIFilter.Reduction.AreaMinimumAlpha

Discussion
If more than one pixel exists with the minimum alpha value, Core Image returns the vector that has the lowest x and y coordinate. Image component values should range from 0.0 to 1.0, inclusive.

``` swift
public struct AreaMinimumAlpha: CIFilterContainerProtocol
```

and later and in iOS 9 and later.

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

A CIImage object whose display name is Image. This is the image data you want to process.

``` swift
var image: CIImage?
```

### `extent`

The rectangular region of interest.

``` swift
var extent: Any?
```

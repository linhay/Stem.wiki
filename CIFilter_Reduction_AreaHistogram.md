# CIFilter.Reduction.AreaHistogram

``` swift
public struct AreaHistogram: CIFilterContainerProtocol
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

A CIImage object whose display name is Image. This is the image data you want to process.

``` swift
var image: CIImage?
```

### `extent`

The rectangular region of interest.

``` swift
var extent: Any?
```

### `count`

The number of “buckets” for the histogram.

``` swift
var count: Any?
```

### `scale`

A scaling factor. Core Image scales the histogram by dividing the scale by the area of the inputExtent rectangle.

``` swift
var scale: Any?
```

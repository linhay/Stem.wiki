# CIFilter.CompositeOperation.MultiplyCompositing

Discussion
This filter is typically used to add a spotlight or similar lighting effect to an image.  The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.

``` swift
public struct MultiplyCompositing: CIFilterContainerProtocol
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

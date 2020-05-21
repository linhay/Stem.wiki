# CIFilter.CompositeOperation.SourceAtopCompositing

Discussion
The composite shows the background image and only those portions of the source image that are over visible parts of the background.  The formula used to create this filter is described in  Thomas Porter and Tom Duff. 1984. Compositing Digital Images. Computer Graphics, 18 (3): 253-259.

``` swift
public struct SourceAtopCompositing: CIFilterContainerProtocol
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

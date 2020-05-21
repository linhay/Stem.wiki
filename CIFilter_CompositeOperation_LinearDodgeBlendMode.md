# CIFilter.CompositeOperation.LinearDodgeBlendMode

Discussion
The effect of this filter is similar to that of the CIColorDodgeBlendMode filter, but more pronounced.

``` swift
public struct LinearDodgeBlendMode: CIFilterContainerProtocol
```

Available in OS X v10.10 and later and in iOS 8.0 and later.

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

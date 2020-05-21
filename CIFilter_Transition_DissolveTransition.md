# CIFilter.Transition.DissolveTransition

``` swift
public struct DissolveTransition: CIFilterContainerProtocol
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

### `targetImage`

A CIImage object whose display name is Target Image.

``` swift
var targetImage: CIImage?
```

### `time`

An NSNumber object whose attribute type is CIAttributeTypeTime and whose display name is Time.
Default value: 0.00

``` swift
var time: NSNumber
```

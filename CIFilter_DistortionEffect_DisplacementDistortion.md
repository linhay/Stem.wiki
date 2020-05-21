# CIFilter.DistortionEffect.DisplacementDistortion

Discussion
The output image has a texture defined by the grayscale values.

``` swift
public struct DisplacementDistortion: CIFilterContainerProtocol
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

A CIImage object whose display name is Image.

``` swift
var image: CIImage?
```

### `displacementImage`

A CIImage object whose display name is Displacement Image.

``` swift
var displacementImage: CIImage?
```

### `scale`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Scale.
Default value: 50.00

``` swift
var scale: NSNumber
```

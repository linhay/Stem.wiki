# CIFilter.DistortionEffect.GlassDistortion

Discussion
The raised portions of the output image are the result of applying a texture map.

``` swift
public struct GlassDistortion: CIFilterContainerProtocol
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

### `texture`

A CIImage object whose display name is Texture.

``` swift
var texture: CIImage?
```

### `center`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\] Identity: (null)

``` swift
var center: CIVector
```

### `scale`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Scale.
Default value: 200.00

``` swift
var scale: NSNumber
```

# CIFilter.DistortionEffect.TorusLensDistortion

and later and in iOS 9 and later.

``` swift
public struct TorusLensDistortion: CIFilterContainerProtocol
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

### `center`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 160.00

``` swift
var radius: NSNumber
```

### `width`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 80.00

``` swift
var width: NSNumber
```

### `refraction`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Refraction.
Default value: 1.70

``` swift
var refraction: NSNumber
```

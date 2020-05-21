# CIFilter.DistortionEffect.LightTunnel

Available in OS X v10.11 and later and in iOS 6.0 and later.

``` swift
public struct LightTunnel: CIFilterContainerProtocol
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

A CIVector object whose attribute type is CIAttributeTypePosition.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `rotation`

An NSNumber object whose attribute type is CIAttributeTypeAngle.
Default value: 0.00

``` swift
var rotation: NSNumber
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeAngle.
Default value: 0.00

``` swift
var radius: NSNumber
```

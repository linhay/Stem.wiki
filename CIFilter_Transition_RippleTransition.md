# CIFilter.Transition.RippleTransition

and later and in iOS 9 and later.

``` swift
public struct RippleTransition: CIFilterContainerProtocol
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

### `shadingImage`

A CIImage object whose display name is Shading Image.

``` swift
var shadingImage: CIImage?
```

### `center`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `extent`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is Extent.
Default value: \[0 0 300 300\]

``` swift
var extent: CIVector
```

### `time`

An NSNumber object whose attribute type is CIAttributeTypeTime and whose display name is Time.
Default value: 0.00

``` swift
var time: NSNumber
```

### `width`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 100.00

``` swift
var width: NSNumber
```

### `scale`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Scale.
Default value: 50.00

``` swift
var scale: NSNumber
```

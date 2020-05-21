# CIFilter.Transition.PageCurlTransition

and later and in iOS 9 and later.

``` swift
public struct PageCurlTransition: CIFilterContainerProtocol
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

### `backsideImage`

A CIImage object whose display name is Backside Image.

``` swift
var backsideImage: CIImage?
```

### `shadingImage`

A CIImage object whose display name is Shading Image.

``` swift
var shadingImage: CIImage?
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

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 0.00

``` swift
var angle: NSNumber
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 100.00

``` swift
var radius: NSNumber
```

# CIFilter.Transition.PageCurlWithShadowTransition

and later and in iOS 9 and later.

``` swift
public struct PageCurlWithShadowTransition: CIFilterContainerProtocol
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

### `extent`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is Extent.
Default value: \[0 0 0 0\] Identity: (null)

``` swift
var extent: CIVector
```

### `time`

An NSNumber object whose attribute type is CIAttributeTypeTime and whose display name is Time.
Default value: 0.00 Minimum: 0.00 Maximum: 1.00 Slider minimum: 0.00 Slider maximum: 1.00 Identity: 0.00

``` swift
var time: NSNumber
```

### `angle`

An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Angle.
Default value: 0.00 Minimum: 0.00 Maximum: 0.00 Slider minimum: -3.14 Slider maximum: 3.14 Identity: 0.00

``` swift
var angle: NSNumber
```

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 100.00 Minimum: 0.01 Maximum: 0.00 Slider minimum: 0.01 Slider maximum: 400.00 Identity: 0.00

``` swift
var radius: NSNumber
```

### `shadowSize`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is ShadowSize.
Default value: 0.50 Minimum: 0.00 Maximum: 1.00 Slider minimum: 0.00 Slider maximum: 1.00 Identity: 0.00

``` swift
var shadowSize: NSNumber
```

### `shadowAmount`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is ShadowAmount.
Default value: 0.70 Minimum: 0.00 Maximum: 1.00 Slider minimum: 0.00 Slider maximum: 1.00 Identity: 0.00

``` swift
var shadowAmount: NSNumber
```

### `shadowExtent`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is ShadowExtent.
Default value: \[0 0 0 0\] Identity: (null)

``` swift
var shadowExtent: CIVector
```

# CIFilter.Transition.CopyMachineTransition

``` swift
public struct CopyMachineTransition: CIFilterContainerProtocol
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

### `extent`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is Extent.
Default value: \[0 0 300 300\]

``` swift
var extent: CIVector
```

### `color`

A CIColor object whose attribute type is CIAttributeTypeOpaqueColor and whose display name is Color.

``` swift
var color: CIColor?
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

### `width`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 200.00

``` swift
var width: NSNumber
```

### `opacity`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Opacity.
Default value: 1.30

``` swift
var opacity: NSNumber
```

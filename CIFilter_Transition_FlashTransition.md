# CIFilter.Transition.FlashTransition

Discussion
The flash originates from a point you specify. Small at first, it rapidly expands until the image frame is completely filled with the flash color. As the color fades, the target image begins to appear.

``` swift
public struct FlashTransition: CIFilterContainerProtocol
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

### `maxStriationRadius`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Maximum Striation Radius.
Default value: 2.58

``` swift
var maxStriationRadius: NSNumber
```

### `striationStrength`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Striation Strength.
Default value: 0.50

``` swift
var striationStrength: NSNumber
```

### `striationContrast`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Striation Contrast.
Default value: 1.38

``` swift
var striationContrast: NSNumber
```

### `fadeThreshold`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Fade Threshold.
Default value: 0.85

``` swift
var fadeThreshold: NSNumber
```

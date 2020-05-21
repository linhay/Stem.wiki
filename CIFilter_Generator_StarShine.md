# CIFilter.Generator.StarShine

Discussion
The output image is typically used as input to another filter.

``` swift
struct StarShine: CIFilterContainerProtocol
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

### `center`

The center of the flare. A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `color`

The color of the flare. A CIColor object whose display name is Color.

``` swift
var color: CIColor?
```

### `radius`

Controls the size of the flare. An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 50.00

``` swift
var radius: NSNumber
```

### `crossScale`

Controls the ratio of the cross flare size relative to the round central flare. An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Cross Scale.
Default value: 15.00

``` swift
var crossScale: NSNumber
```

### `crossAngle`

Controls the angle of the flare. An NSNumber object whose attribute type is CIAttributeTypeAngle and whose display name is Cross Angle.
Default value: 0.60

``` swift
var crossAngle: NSNumber
```

### `crossOpacity`

Controls the thickness of the cross flare. An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Cross Opacity.
Default value: -2.00

``` swift
var crossOpacity: NSNumber
```

### `crossWidth`

Has the same overall effect as the inputCrossOpacity parameter. An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Cross Width.
Default value: 2.50

``` swift
var crossWidth: NSNumber
```

### `epsilon`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Epsilon.
Default value: -2.00

``` swift
var epsilon: NSNumber
```

# CIFilter.Gradient.RadialGradient

Discussion
It is valid for one of the two circles to have a radius of 0.

``` swift
public struct RadialGradient: CIFilterContainerProtocol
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

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `radius0`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius 1.
Default value: 5.00

``` swift
var radius0: NSNumber
```

### `radius1`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius 2.
Default value: 100.00

``` swift
var radius1: NSNumber
```

### `color0`

A CIColor object whose display name is Color 1.

``` swift
var color0: CIColor?
```

### `color1`

A CIColor object whose display name is Color 2.

``` swift
var color1: CIColor?
```

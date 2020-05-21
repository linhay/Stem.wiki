# CIFilter.Generator.Checkerboard

Discussion
You can specify the checkerboard size and colors, and the sharpness of the pattern.

``` swift
struct Checkerboard: CIFilterContainerProtocol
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

### `width`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Width.
Default value: 80.00

``` swift
var width: NSNumber
```

### `sharpness`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Sharpness.
Default value: 1.00

``` swift
var sharpness: NSNumber
```

# CIFilter.Gradient.LinearGradient

``` swift
public struct LinearGradient: CIFilterContainerProtocol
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

### `point0`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Point 1.
Default value: \[0 0\]

``` swift
var point0: CIVector
```

### `point1`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Point 2.
Default value: \[200 200\]

``` swift
var point1: CIVector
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

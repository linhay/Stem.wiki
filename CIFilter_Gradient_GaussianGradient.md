# CIFilter.Gradient.GaussianGradient

``` swift
public struct GaussianGradient: CIFilterContainerProtocol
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
Default value: \[150 150\] Identity: (null)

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

### `radius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Radius.
Default value: 300.00

``` swift
var radius: NSNumber
```

# CIFilter.Generator.Sunbeams

Discussion
You typically use the output of the sunbeams filter as input to a composite filter.

``` swift
struct Sunbeams: CIFilterContainerProtocol
```

and later and in iOS 9 and later.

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

### `color`

A CIColor object whose display name is Color.

``` swift
var color: CIColor?
```

### `sunRadius`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Sun Radius.
Default value: 40.00

``` swift
var sunRadius: NSNumber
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

### `time`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Time.
Default value: 0.00

``` swift
var time: NSNumber
```

# CIFilter.Blur.ZoomBlur

and later and in iOS 9 and later.

``` swift
public struct ZoomBlur: CIFilterContainerProtocol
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

### `center`

A CIVector object whose attribute type is CIAttributeTypePosition and whose display name is Center.
Default value: \[150 150\]

``` swift
var center: CIVector
```

### `amount`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is Amount.
Default value: 20.00

``` swift
var amount: NSNumber
```

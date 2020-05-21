# CIFilter.Sharpen.SharpenLuminance

Discussion
It operates on the luminance of the image; the chrominance of the pixels remains unaffected.

``` swift
public struct SharpenLuminance: CIFilterContainerProtocol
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

### `sharpness`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is Sharpness.
Default value: 0.40

``` swift
var sharpness: NSNumber
```

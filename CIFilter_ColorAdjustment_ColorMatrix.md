# CIFilter.ColorAdjustment.ColorMatrix

Discussion
This filter performs a matrix multiplication, as follows, to transform the color vector:

``` swift
public struct ColorMatrix: CIFilterContainerProtocol
```

s.r = dot(s, redVector)
s.g = dot(s, greenVector)
s.b = dot(s, blueVector)
s.a = dot(s, alphaVector)
s = s + bias

Note

As with all color filters, this operation is performed in the working color space of the Core Image context (CIContext) executing the filter, using unpremultiplied pixel color values. If you see unexpected results, verify that your output and working color spaces are set up as intended.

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

### `rVector`

A CIVector object whose display name is Red Vector.
Default value: \[1 0 0 0\]

``` swift
var rVector: CIVector
```

### `gVector`

A CIVector object whose display name is Green Vector.
Default value: \[0 1 0 0\]

``` swift
var gVector: CIVector
```

### `bVector`

A CIVector object whose display name is Blue Vector.
Default value: \[0 0 1 0\]

``` swift
var bVector: CIVector
```

### `aVector`

A CIVector object whose display name is Alpha Vector.
Default value: \[0 0 0 1\]

``` swift
var aVector: CIVector
```

### `biasVector`

A CIVector object whose display name is Bias Vector.
Default value: \[0 0 0 0\]

``` swift
var biasVector: CIVector
```

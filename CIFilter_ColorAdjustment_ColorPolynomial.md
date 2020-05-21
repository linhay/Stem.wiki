# CIFilter.ColorAdjustment.ColorPolynomial

Discussion
For each pixel, the value of each color component is treated as the input to a cubic polynomial, whose coefficients are taken from the corresponding input coefficients parameter in ascending order. Equivalent to the following formula:

``` swift
public struct ColorPolynomial: CIFilterContainerProtocol
```

r = rCoeff\[0\] + rCoeff\[1\] \* r + rCoeff\[2\] \* r*r + rCoeff\[3\] \* r*r*r
g = gCoeff\[0\] + gCoeff\[1\] \* g + gCoeff\[2\] \* g*g + gCoeff\[3\] \* g*g*g
b = bCoeff\[0\] + bCoeff\[1\] \* b + bCoeff\[2\] \* b*b + bCoeff\[3\] \* b*b*b
a = aCoeff\[0\] + aCoeff\[1\] \* a + aCoeff\[2\] \* a*a + aCoeff\[3\] \* a*a*a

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

### `redCoefficients`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is RedCoefficients.
Default value: \[0 1 0 0\] Identity: \[0 1 0 0\]

``` swift
var redCoefficients: CIVector
```

### `greenCoefficients`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is GreenCoefficients.
Default value: \[0 1 0 0\] Identity: \[0 1 0 0\]

``` swift
var greenCoefficients: CIVector
```

### `blueCoefficients`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is BlueCoefficients.
Default value: \[0 1 0 0\] Identity: \[0 1 0 0\]

``` swift
var blueCoefficients: CIVector
```

### `alphaCoefficients`

A CIVector object whose attribute type is CIAttributeTypeRectangle and whose display name is AlphaCoefficients.
Default value: \[0 1 0 0\] Identity: \[0 1 0 0\]

``` swift
var alphaCoefficients: CIVector
```

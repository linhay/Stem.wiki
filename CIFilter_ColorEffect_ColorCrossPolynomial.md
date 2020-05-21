# CIFilter.ColorEffect.ColorCrossPolynomial

Discussion
Each component in an output pixel out is determined using the component values in the input pixel in according to a polynomial cross product with the input coefficients. That is, the red component of the output pixel is calculated using the inputRedCoefficients parameter (abbreviated rC below) using the following formula:

``` swift
public struct ColorCrossPolynomial: CIFilterContainerProtocol
```

out.r =        in.r \* rC\[0\] +        in.g \* rC\[1\] +        in.b \* rC\[2\]

Then, the formula is repeated to calculate the blue and green components of the output pixel using the blue and green coefficients, respectively.
This filter can be used for advanced color space and tone mapping conversions, such as imitating the color reproduction of vintage photography film.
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

A CIVector object whose display name is RedCoefficients.
Default value: \[1 0 0 0 0 0 0 0 0 0\] Identity: \[1 0 0 0 0 0 0 0 0 0\]

``` swift
var redCoefficients: CIVector
```

### `greenCoefficients`

A CIVector object whose display name is GreenCoefficients.
Default value: \[0 1 0 0 0 0 0 0 0 0\] Identity: \[0 1 0 0 0 0 0 0 0 0\]

``` swift
var greenCoefficients: CIVector
```

### `blueCoefficients`

A CIVector object whose display name is BlueCoefficients.
Default value: \[0 0 1 0 0 0 0 0 0 0\] Identity: \[0 0 1 0 0 0 0 0 0 0\]

``` swift
var blueCoefficients: CIVector
```

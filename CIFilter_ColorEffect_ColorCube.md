# CIFilter.ColorEffect.ColorCube

Discussion
This filter maps color values in the input image to new color values using a three-dimensional color lookup table (also called a CLUT or color cube). For each RGBA pixel in the input image, the filter uses the R, G, and B component values as indices to identify a location in the table; the RGBA value at that location becomes the RGBA value of the output pixel.
Use the inputCubeData parameter to provide data formatted for use as a color lookup table, and the inputCubeDimension parameter to specify the size of the table. This data should be an array of texel values in 32-bit floating-point RGBA linear premultiplied format. The inputCubeDimension parameter identifies the size of the cube by specifying the length of one side, so the size of the array should be inputCubeDimension cubed times the size of a single texel value. In the color table, the R component varies fastest, followed by G, then B. Listing 1 shows a basic pattern for creating color cube data.
Listing 1Creating a Color Table for the CIColorCube Filter

``` swift
public struct ColorCube: CIFilterContainerProtocol
```

// Allocate and opulate color cube table
const unsigned int size = 64;
float \*cubeData = (float \*)malloc(size \* size \* size \* sizeof(float) \* 4);
for (int b = 0; b \< size; b++) {
for (int g = 0; g \< size; r++) {
for (int r = 0; r \< size; r ++) {
cubeData\[b\]\[g\]\[r\]\[0\] = \<\# output R value \#\>;
cubeData\[b\]\[g\]\[r\]\[1\] = \<\# output G value \#\>;
cubeData\[b\]\[g\]\[r\]\[2\] = \<\# output B value \#\>;
cubeData\[b\]\[g\]\[r\]\[3\] = \<\# output A value \#\>;
}
}
}
// Put the table in a data object and create the filter
NSData \*data = \[NSData dataWithBytesNoCopy:cubeData
length:cubeDataSize
freeWhenDone:YES\];
CIFilter \*colorCube = \[CIFilter filterWithName:@"CIColorCube"
withInputParameters:@{
@"inputCubeDimension": @(size),
@"inputCubeData": data,
}\];

For another example of this filter in action, see Chroma Key Filter Recipe in Core Image Programming Guide.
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

The image to be transformed. (A CIImage object whose display name is Image.)

``` swift
var image: CIImage?
```

### `cubeDimension`

The length, in texels, of each side of the cube texture. (An NSNumber object whose attribute type is CIAttributeTypeCount and whose display name is Cube Dimension.)
Default value: 2.00

``` swift
var cubeDimension: NSNumber
```

### `cubeData`

The cube texture data to use as a color lookup table. (An NSData object whose display name is Cube Data.)

``` swift
var cubeData: Data?
```

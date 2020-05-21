# CIFilter.TileEffect.AffineTile

``` swift
public struct AffineTile: CIFilterContainerProtocol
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

### `transform`

On iOS, an NSValue object whose attribute type is CIAttributeTypeTransform. You must pass the transform as NSData using a statement similar to the following, where xform is an affine transform:

``` swift
var transform: NSValue?
```

``` 
      [myFilter setValue:[NSValue valueWithBytes:&xform
                                        objCType:@encode(CGAffineTransform)]
                  forKey:@"inputTransform"];
```

On OS X, an NSAffineTransform object whose attribute type is CIAttributeTypeTransform.

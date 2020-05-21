# CIFilter.Transition.AccordionFoldTransition

Available in OS X v10.10 and later and in iOS 8.0 and later.

``` swift
public struct AccordionFoldTransition: CIFilterContainerProtocol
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

### `targetImage`

A CIImage object whose display name is Target Image.

``` swift
var targetImage: CIImage?
```

### `bottomHeight`

An NSNumber object whose attribute type is CIAttributeTypeDistance and whose display name is BottomHeight.
Default value: 0.00 Minimum: 0.00 Maximum: 0.00 Slider minimum: 0.00 Slider maximum: 0.00 Identity: 0.00

``` swift
var bottomHeight: NSNumber
```

### `numberOfFolds`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is NumberOfFolds.
Default value: 3.00 Minimum: 1.00 Maximum: 50.00 Slider minimum: 1.00 Slider maximum: 10.00 Identity: 0.00

``` swift
var numberOfFolds: NSNumber
```

### `foldShadowAmount`

An NSNumber object whose attribute type is CIAttributeTypeScalar and whose display name is FoldShadowAmount.
Default value: 0.10 Minimum: 0.00 Maximum: 1.00 Slider minimum: 0.00 Slider maximum: 1.00 Identity: 0.00

``` swift
var foldShadowAmount: NSNumber
```

### `time`

An NSNumber object whose attribute type is CIAttributeTypeTime and whose display name is Time.
Default value: 0.00 Minimum: 0.00 Maximum: 1.00 Slider minimum: 0.00 Slider maximum: 1.00 Identity: 0.00

``` swift
var time: NSNumber
```

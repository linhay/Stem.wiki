# NSAttributedString.Attribute

富文本属性

``` swift
enum Attribute
```

## Initializers

### `init?(key:value:)`

``` swift
public init?(key: NSAttributedString.Key, value: Any)
```

## Enumeration Cases

### `font`

``` swift
case font(_: UIFont)
```

### `paragraphStyle`

``` swift
case paragraphStyle(_: NSParagraphStyle)
```

### `foregroundColor`

``` swift
case foregroundColor(_: UIColor)
```

### `backgroundColor`

``` swift
case backgroundColor(_: UIColor)
```

### `ligature`

``` swift
case ligature(_: AttributeLigatureType)
```

### `kern`

``` swift
case kern(_: CGFloat)
```

### `strikethroughStyle`

``` swift
case strikethroughStyle(_: NSUnderlineStyle)
```

### `strikethroughColor`

``` swift
case strikethroughColor(_: UIColor)
```

### `underlineColor`

``` swift
case underlineColor(_: UIColor)
```

### `underlineStyle`

``` swift
case underlineStyle(_: NSUnderlineStyle)
```

### `strokeColor`

``` swift
case strokeColor(_: UIColor)
```

### `strokeWidth`

``` swift
case strokeWidth(_: CGFloat)
```

### `shadow`

``` swift
case shadow(_: NSShadow)
```

### `verticalGlyphForm`

``` swift
case verticalGlyphForm(_: VerticalGlyphFormStyle)
```

### `textEffect`

``` swift
case textEffect(_: TextEffectStyle)
```

### `attachment`

``` swift
case attachment(_: NSTextAttachment)
```

### `link`

``` swift
case link(_: Any)
```

### `baselineOffset`

``` swift
case baselineOffset(_: CGFloat)
```

### `obliqueness`

``` swift
case obliqueness(_: CGFloat)
```

### `expansion`

``` swift
case expansion(_: CGFloat)
```

### `writingDirection`

``` swift
case writingDirection(_: [NSWritingDirection])
```

## Properties

### `rawValue`

``` swift
var rawValue: (key: NSAttributedString.Key, value: Any?)
```

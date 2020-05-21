# Regex

``` swift
public struct Regex
```

## Initializers

### `init(_:ignoreCase:)`

``` swift
public init(_ pattern: String, ignoreCase: Bool = true)
```

### `init(_:ignoreCase:)`

``` swift
public init(_ regexPattern: RegexPattern, ignoreCase: Bool = true)
```

## Properties

### `regex`

``` swift
let regex: NSRegularExpression
```

### `pattern`

``` swift
let pattern: String
```

## Methods

### `replace(input:with:)`

替换匹配文本

``` swift
public func replace(input: String, with: String) -> String
```

#### Parameters

  - pattern: - pattern: 匹配规则
  - input: - input: 输入字符串
  - with: - with: 替换文本

#### Returns

替换后文本

### `matches(input:)`

匹配

``` swift
public func matches(input: String) -> [NSTextCheckingResult]
```

#### Parameters

  - input: - input: 输入文本

#### Returns

匹配结果

### `stringList(input:)`

``` swift
func stringList(input: String) -> [String]
```

### `stringWithRanges(input:)`

返回一个字典  key: 匹配到的字串, Value: 匹配到的字串的Range数组

``` swift
public func stringWithRanges(input: String) -> [String: [NSRange]]
```

#### Parameters

  - input: - input: 输入字符串

#### Returns

返回一个字典  key: 匹配到的字串, Value: 匹配到的字串的Range数组

### `ranges(input:)`

匹配到的字串的Range数组

``` swift
public func ranges(input: String) -> [NSRange]
```

#### Parameters

  - input: - input: 输入字符串

#### Returns

Range数组

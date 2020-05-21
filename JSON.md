# JSON

``` swift
public struct JSON
```

## Inheritance

`Codable`, `Swift.Collection`, `Swift.CustomDebugStringConvertible`, `Swift.CustomStringConvertible`, `Swift.ExpressibleByArrayLiteral`, `Swift.ExpressibleByBooleanLiteral`, `Swift.ExpressibleByDictionaryLiteral`, `Swift.ExpressibleByFloatLiteral`, `Swift.ExpressibleByIntegerLiteral`, `Swift.ExpressibleByStringLiteral`, `Swift.RawRepresentable`

## Nested Type Aliases

### `Index`

``` swift
public typealias Index = JSONRawIndex
```

## Initializers

### `init(data:options:)`

Creates a JSON using the data.

``` swift
public init(data: Data, options opt: JSONSerialization.ReadingOptions = []) throws
```

#### Parameters

  - data: - data: The NSData used to convert to json.Top level object in data is an NSArray or NSDictionary
  - opt: - opt: The JSON serialization reading options. `[]` by default.

#### Returns

The created JSON

### `init(_:)`

Creates a JSON object

``` swift
public init(_ object: Any)
```

> Note: this does not parse a \`String\` into JSON, instead use \`init(parseJSON: String)\`

#### Parameters

  - object: - object: the object

#### Returns

the created JSON object

### `init(parseJSON:)`

Parses the JSON string into a JSON object

``` swift
public init(parseJSON jsonString: String)
```

#### Parameters

  - json: - json: the JSON string

#### Returns

the created JSON object

### `init(jsonObject:)`

Creates a JSON using the object.

``` swift
fileprivate init(jsonObject: Any)
```

#### Parameters

  - jsonObject: - jsonObject: The object must have the following properties: All objects are NSString/String, NSNumber/Int/Float/Double/Bool, NSArray/Array, NSDictionary/Dictionary, or NSNull; All dictionary keys are NSStrings/String; NSNumbers are not NaN or infinity.

#### Returns

The created JSON

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: StringLiteralType)
```

### `init(extendedGraphemeClusterLiteral:)`

``` swift
public init(extendedGraphemeClusterLiteral value: StringLiteralType)
```

### `init(unicodeScalarLiteral:)`

``` swift
public init(unicodeScalarLiteral value: StringLiteralType)
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: IntegerLiteralType)
```

### `init(booleanLiteral:)`

``` swift
public init(booleanLiteral value: BooleanLiteralType)
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: FloatLiteralType)
```

### `init(dictionaryLiteral:)`

``` swift
public init(dictionaryLiteral elements: (String, Any))
```

### `init(arrayLiteral:)`

``` swift
public init(arrayLiteral elements: Any)
```

### `init?(rawValue:)`

``` swift
public init?(rawValue: Any)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `rawArray`

Private object

``` swift
var rawArray: [Any]
```

### `rawDictionary`

``` swift
var rawDictionary: [String: Any]
```

### `rawString`

``` swift
var rawString: String
```

### `rawNumber`

``` swift
var rawNumber: NSNumber
```

### `rawNull`

``` swift
var rawNull: NSNull
```

### `rawBool`

``` swift
var rawBool: Bool
```

### `type`

JSON type, fileprivate setter

``` swift
var type: Type
```

### `error`

Error in JSON, fileprivate setter

``` swift
var error: SwiftyJSONError?
```

### `object`

Object in JSON

``` swift
var object: Any
```

### `nullJSON`

The static null JSON

``` swift
var nullJSON: JSON
```

### `null`

``` swift
var null: JSON
```

### `startIndex`

``` swift
var startIndex: Index
```

### `endIndex`

``` swift
var endIndex: Index
```

### `rawValue`

``` swift
var rawValue: Any
```

### `description`

``` swift
var description: String
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `array`

``` swift
var array: [JSON]?
```

### `arrayValue`

``` swift
var arrayValue: [JSON]
```

### `arrayObject`

``` swift
var arrayObject: [Any]?
```

### `dictionary`

``` swift
var dictionary: [String: JSON]?
```

### `dictionaryValue`

``` swift
var dictionaryValue: [String: JSON]
```

### `dictionaryObject`

``` swift
var dictionaryObject: [String: Any]?
```

### `bool`

``` swift
var bool: Bool?
```

### `boolValue`

``` swift
var boolValue: Bool
```

### `string`

``` swift
var string: String?
```

### `stringValue`

``` swift
var stringValue: String
```

### `number`

``` swift
var number: NSNumber?
```

### `numberValue`

``` swift
var numberValue: NSNumber
```

### `null`

``` swift
var null: NSNull?
```

### `url`

``` swift
var url: URL?
```

### `double`

``` swift
var double: Double?
```

### `doubleValue`

``` swift
var doubleValue: Double
```

### `float`

``` swift
var float: Float?
```

### `floatValue`

``` swift
var floatValue: Float
```

### `int`

``` swift
var int: Int?
```

### `intValue`

``` swift
var intValue: Int
```

### `uInt`

``` swift
var uInt: UInt?
```

### `uIntValue`

``` swift
var uIntValue: UInt
```

### `int8`

``` swift
var int8: Int8?
```

### `int8Value`

``` swift
var int8Value: Int8
```

### `uInt8`

``` swift
var uInt8: UInt8?
```

### `uInt8Value`

``` swift
var uInt8Value: UInt8
```

### `int16`

``` swift
var int16: Int16?
```

### `int16Value`

``` swift
var int16Value: Int16
```

### `uInt16`

``` swift
var uInt16: UInt16?
```

### `uInt16Value`

``` swift
var uInt16Value: UInt16
```

### `int32`

``` swift
var int32: Int32?
```

### `int32Value`

``` swift
var int32Value: Int32
```

### `uInt32`

``` swift
var uInt32: UInt32?
```

### `uInt32Value`

``` swift
var uInt32Value: UInt32
```

### `int64`

``` swift
var int64: Int64?
```

### `int64Value`

``` swift
var int64Value: Int64
```

### `uInt64`

``` swift
var uInt64: UInt64?
```

### `uInt64Value`

``` swift
var uInt64Value: UInt64
```

### `codableTypes`

``` swift
var codableTypes: [Codable.Type]
```

## Methods

### `merge(with:)`

Merges another JSON into this JSON, whereas primitive values which are not present in this JSON are getting added,
present values getting overwritten, array values getting appended and nested JSONs getting merged the same way.

``` swift
public mutating func merge(with other: JSON) throws
```

#### Parameters

  - other: - other: The JSON which gets merged into this JSON

### `merged(with:)`

Merges another JSON into this JSON and returns a new JSON, whereas primitive values which are not present in this JSON are getting added,
present values getting overwritten, array values getting appended and nested JSONS getting merged the same way.

``` swift
public func merged(with other: JSON) throws -> JSON
```

#### Parameters

  - other: - other: The JSON which gets merged into this JSON

#### Returns

New merged JSON

### `merge(with:typecheck:)`

Private woker function which does the actual merging
Typecheck is set to true for the first recursion level to prevent total override of the source JSON

``` swift
fileprivate mutating func merge(with other: JSON, typecheck: Bool) throws
```

### `index(after:)`

``` swift
public func index(after i: Index) -> Index
```

### `rawData(options:)`

``` swift
public func rawData(options opt: JSONSerialization.WritingOptions = JSONSerialization.WritingOptions(rawValue: 0)) throws -> Data
```

### `rawString(_:options:)`

``` swift
public func rawString(_ encoding: String.Encoding = .utf8, options opt: JSONSerialization.WritingOptions = .prettyPrinted) -> String?
```

### `rawString(_:)`

``` swift
public func rawString(_ options: [writingOptionsKeys: Any]) -> String?
```

### `_rawString(_:options:maxObjectDepth:)`

``` swift
fileprivate func _rawString(_ encoding: String.Encoding = .utf8, options: [writingOptionsKeys: Any], maxObjectDepth: Int = 10) throws -> String?
```

### `exists()`

``` swift
public func exists() -> Bool
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

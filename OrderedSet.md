# OrderedSet

https://github.com/Weebly/OrderedSet/blob/master/Sources/OrderedSet.swift

``` swift
public struct OrderedSet<T: Hashable>
```

## Inheritance

`CustomStringConvertible`

## Nested Type Aliases

### `Index`

``` swift
public typealias Index = Int
```

## Initializers

### `init()`

Inititalizes an empty ordered set.

``` swift
public init()
```

#### Returns

An empty ordered set.

### `init(sequence:)`

Initializes a new ordered set with the order and contents
of sequence.
If an object appears more than once in the sequence it will only appear
once in the ordered set, at the position of its first occurance.

``` swift
public init<S: Sequence>(sequence: S) where S.Iterator.Element == T
```

#### Parameters

  - sequence: - sequence: The sequence to initialize the ordered set with.

#### Returns

An initialized ordered set with the contents of sequence.

### `init(arrayLiteral:)`

``` swift
public init(arrayLiteral elements: T)
```

## Properties

### `contents`

``` swift
var contents
```

### `sequencedContents`

``` swift
var sequencedContents
```

### `last`

Returns the last object in the set, or `nil` if the set is empty.

``` swift
var last: T?
```

### `count`

``` swift
var count: Int
```

### `isEmpty`

``` swift
var isEmpty: Bool
```

### `first`

``` swift
var first: T?
```

### `startIndex`

``` swift
var startIndex: Int
```

### `endIndex`

``` swift
var endIndex: Int
```

### `description`

``` swift
var description: String
```

## Methods

### `index(of:)`

Locate the index of an object in the ordered set.
It is preferable to use this method over the global find() for performance reasons.

``` swift
public func index(of object: T) -> Index?
```

#### Parameters

  - object: - object: The object to find the index for.

#### Returns

The index of the object, or nil if the object is not in the ordered set.

### `append(_:)`

Appends an object to the end of the ordered set.

``` swift
public mutating func append(_ object: T)
```

#### Parameters

  - object: - object: The object to be appended.

### `append(contentsOf:)`

Appends a sequence of objects to the end of the ordered set.

``` swift
public mutating func append<S: Sequence>(contentsOf sequence: S) where S.Iterator.Element == T
```

#### Parameters

  - sequence: - sequence: The sequence of objects to be appended.

### `remove(_:)`

Removes an object from the ordered set.
If the object exists in the ordered set, it will be removed.
If it is not the last object in the ordered set, subsequent
objects will be shifted down one position.

``` swift
@discardableResult public mutating func remove(_ object: T) -> Index?
```

#### Parameters

  - object: - object: The object to be removed.

#### Returns

The former index position of the object.

### `remove(_:)`

Removes the given objects from the ordered set.

``` swift
@discardableResult public mutating func remove<S: Sequence>(_ objects: S) -> [Index]? where S.Iterator.Element == T
```

#### Parameters

  - objects: - objects: The objects to be removed.

#### Returns

A collection of the former index positions of the objects. An index position is not provided for objects that were not found.

### `removeObject(at:)`

Removes an object at a given index.
This method will cause a fatal error if you attempt to move an object to an index that is out of bounds.

``` swift
public mutating func removeObject(at index: Index)
```

#### Parameters

  - index: - index: The index of the object to be removed.

### `removeAllObjects()`

Removes all objects in the ordered set.

``` swift
public mutating func removeAllObjects()
```

### `swapObject(_:with:)`

Swaps two objects contained within the ordered set.
Both objects must exist within the set, or the swap will not occur.

``` swift
public mutating func swapObject(_ first: T, with second: T)
```

#### Parameters

  - first: - first: The first object to be swapped.
  - second: - second: The second object to be swapped.

### `intersects(_:)`

Tests if the ordered set contains any objects within a sequence.

``` swift
public func intersects<S: Sequence>(_ other: S) -> Bool where S.Iterator.Element == T
```

#### Parameters

  - other: - other: The sequence to look for the intersection in.

#### Returns

Returns true if the sequence and set contain any equal objects, otherwise false.

### `isSubset(of:)`

Tests if a the ordered set is a subset of another sequence.

``` swift
public func isSubset<S: Sequence>(of sequence: S) -> Bool where S.Iterator.Element == T
```

#### Parameters

  - sequence: - sequence: The sequence to check.

#### Returns

true if the sequence contains all objects contained in the receiver, otherwise false.

### `moveObject(_:toIndex:)`

Moves an object to a different index, shifting all objects in between the movement.
This method is a no-op if the object doesn't exist in the set or the index is the
same that the object is currently at.
This method will cause a fatal error if you attempt to move an object to an index that is out of bounds.

``` swift
public mutating func moveObject(_ object: T, toIndex index: Index)
```

#### Parameters

  - object: - object: The object to be moved
  - index: - index: The index that the object should be moved to.

### `moveObject(at:to:)`

Moves an object from one index to a different index, shifting all objects in between the movement.
This method is a no-op if the index is the same that the object is currently at.
This method will cause a fatal error if you attempt to move an object fro man index that is out of bounds
or to an index that is out of bounds.

``` swift
public mutating func moveObject(at index: Index, to toIndex: Index)
```

#### Parameters

  - index: - index: The index of the object to be moved.
  - toIndex: - toIndex: The index that the object should be moved to.

### `insert(_:at:)`

Inserts an object at a given index, shifting all objects above it up one.
This method will cause a fatal error if you attempt to insert the object out of bounds.
If the object already exists in the OrderedSet, this operation is a no-op.

``` swift
public mutating func insert(_ object: T, at index: Index)
```

#### Parameters

  - object: - object: The object to be inserted.
  - index: - index: The index to be inserted at.

### `insert(_:at:)`

Inserts objects at a given index, shifting all objects above it up one.
This method will cause a fatal error if you attempt to insert the objects out of bounds.
If an object in objects already exists in the OrderedSet it will not be added. Objects that occur twice
in the sequence will only be added once.

``` swift
public mutating func insert<S: Sequence>(_ objects: S, at index: Index) where S.Iterator.Element == T
```

#### Parameters

  - objects: - objects: The objects to be inserted.
  - index: - index: The index to be inserted at.

### `index(after:)`

``` swift
public func index(after index: Int) -> Int
```

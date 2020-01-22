# Document.Position

A position within a document.

```swift
public struct Position: Hashable
```


---

## Inheritance

`Hashable`, `Comparable`

---

## Properties

### line

The line number.

```swift
var line: Int
```

Line numbers start at 1 and increase monotonically.


### column

The line number.

```swift
var column: Int
```

Column numbers start at 1 and increase monotonically.


## Methods

### <(lhs:rhs:)

```swift
public static func <(lhs: Document.Position, rhs: Document.Position) -> Bool
```


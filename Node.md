# Node

A CommonMark node.

```swift
public class Node
```


---

## Inheritance

`CustomStringConvertible`, `Hashable`

---

## Properties

### range

The line and column range of the element in the document.

```swift
var range: ClosedRange<Document.Position>
```


### parent

The parent of the element, if any.

```swift
var parent: Node?
```


### description

```swift
var description: String
```


## Methods

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


# Node

A CommonMark node.

```swift
open class Node
```


---

## Inheritance

`CustomStringConvertible`, `Equatable`, `Hashable`

---

## Properties

### cmark_node_type

```swift
var cmark_node_type: cmark_node_type
```


### cmark_node

A pointer to the underlying `cmark_node` for the node.

```swift
let cmark_node: OpaquePointer
```


### managed

Whether the underlying `cmark_node` should be freed upon deallocation.

```swift
var managed: Bool = false
```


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

### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


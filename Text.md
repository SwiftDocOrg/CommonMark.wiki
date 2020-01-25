# Text

Textual content.

```swift
public final class Text: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.11 Textual content](https://spec.commonmark.org/0.29/#textual-content)
> 
> Any characters not given an interpretation by the above rules
> will be parsed as plain textual content.


---

## Inheritance

[`Node`](Node), `Equatable`, `CustomStringConvertible`, `Hashable`

---

## Initializers

### init(literal:)

```swift
public convenience init(literal: String? = nil)
```


### init(_:)

```swift
public convenience init(_ closure: () -> String)
```


## Properties

### cmark_node_type

```swift
var cmark_node_type: cmark_node_type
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


# Strong

A strong emphasis span.

```swift
public final class Strong: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.4 Emphasis and strong emphasis](https://spec.commonmark.org/0.29/#emphasis-and-strong-emphasis)


---

## Inheritance

[`Node`](Node), `Hashable`, `Equatable`, `CustomStringConvertible`

---

## Initializers

### init(text:)

```swift
public convenience init(text string: String)
```


### init(children:)

```swift
public convenience init(children: [Inline & Node] = [])
```


### init(_:)

```swift
public convenience init(_ closure: () -> String)
```


### init(_:)

```swift
public convenience init(_ builder: () -> InlineConvertible)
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

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


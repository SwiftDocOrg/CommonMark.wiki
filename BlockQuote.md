# BlockQuote

A block quote.

```swift
public final class BlockQuote: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [5.1 Block quotes](https://spec.commonmark.org/0.29/#block-quotes)
> 
> A block quote marker consists of 0-3 spaces of initial indent,
> plus (a) the character \> together with a following space,
> or (b) a single character \> not followed by a space.


---

## Inheritance

[`Node`](Node), `Hashable`, `Equatable`, `CustomStringConvertible`

---

## Initializers

### init(children:)

```swift
public convenience init(children: [Block & Node] = [])
```


### init(_:)

```swift
public convenience init(_ closure: () -> String)
```


### init(_:)

```swift
public convenience init(_ builder: () -> BlockConvertible)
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


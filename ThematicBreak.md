# ThematicBreak

A thematic break.

```swift
public final class ThematicBreak: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29/):

> ## [4.1 Thematic breaks](https://spec.commonmark.org/0.29/#thematic-breaks)
> 
> A line consisting of 0-3 spaces of indentation,
> followed by a sequence of three or more matching -, \_, or \* characters,
> each followed optionally by any number of spaces or tabs,
> forms a thematic break.


---

## Inheritance

[`Node`](Node), `Equatable`, `CustomStringConvertible`, `Hashable`

---

## Initializers

### init()

```swift
public convenience init()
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


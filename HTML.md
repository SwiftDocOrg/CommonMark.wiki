# HTML

Raw HTML.

```swift
public final class HTML: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.8 Raw HTML](https://spec.commonmark.org/0.29/#raw-html)
> 
> Text between `<` and `>` that looks like an HTML tag
> is parsed as a raw HTML tag
> and will be rendered in HTML without escaping.
> Tag and attribute names are not limited to current HTML tags,
> so custom tags (and even, say, DocBook tags) may be used.


---

## Inheritance

[`Node`](Node), `Hashable`, `CustomStringConvertible`, `Equatable`

---

## Initializers

### init(literal:)

```swift
public convenience init(literal: String?)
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

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


# Image

An image.

```swift
public final class Image: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.6 Images](https://spec.commonmark.org/0.29/#images)


---

## Inheritance

[`Node`](Node), `Hashable`, `CustomStringConvertible`, `Equatable`

---

## Initializers

### init(urlString:title:)

```swift
public convenience init(urlString: String, title: String? = nil)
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


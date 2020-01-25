# SoftLineBreak

A soft line break.

```swift
public final class SoftLineBreak: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.10 Soft line breaks](https://spec.commonmark.org/0.29/#soft-line-breaks)
> 
> A regular line break (not in a code span or HTML tag)
> that is not preceded by two or more spaces or a backslash
> is parsed as a softbreak.
> (A softbreak may be rendered in HTML
> either as a line ending or as a space.
> The result will be the same in browsers.)


---

## Inheritance

[`Node`](Node), `CustomStringConvertible`, `Equatable`, `Hashable`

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


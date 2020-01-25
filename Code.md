# Code

A code span.

```swift
public final class Code: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.3 Code spans](https://spec.commonmark.org/0.29/#code-spans)
> 
> A code span begins with a backtick string
> and ends with a backtick string of equal length.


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


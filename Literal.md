# Literal

An element with literal contents.

```swift
public protocol Literal: Node
```


---

## Inheritance

[`Node`](Node), `Equatable`, `CustomStringConvertible`, `Hashable`

---

## Required Initializers

### init(literal:)

```swift
init(literal: String?)
```


## Required Properties

### literal

The literal contents of the element.

```swift
var literal: String?
```


### description

```swift
var description: String
```


## Required Methods

### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


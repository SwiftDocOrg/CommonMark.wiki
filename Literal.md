# Literal

An element with literal contents.

```swift
public protocol Literal: Node
```


---

## Inheritance

[`Node`](Node), `Hashable`, `Equatable`, `CustomStringConvertible`

---

## Required Initializers

### init(literal:)

```swift
init(literal: String?)
```


## Required Properties

### description

```swift
var description: String
```


### literal

The literal contents of the element.

```swift
var literal: String?
```


## Required Methods

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


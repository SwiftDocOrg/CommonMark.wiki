# Literal

An element with literal contents.

```swift
public protocol Literal: Node
```


---

## Inheritance

[`Node`](Node), `CustomStringConvertible`, `Hashable`

---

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

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


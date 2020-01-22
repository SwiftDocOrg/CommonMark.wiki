# Block

A block structure element.

```swift
public protocol Block: Node
```


---

## Inheritance

[`Node`](Node), `CustomStringConvertible`, `Hashable`

---

## Conforming Types

[`ContainerBlock`](ContainerBlock), [`LeafBlock`](LeafBlock)

---

## Required Properties

### description

```swift
var description: String
```


### children

```swift
var children: [Node]
```


## Required Methods

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


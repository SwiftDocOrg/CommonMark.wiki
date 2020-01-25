# Linked

```swift
public protocol Linked: Node
```


---

## Inheritance

[`Node`](Node), `Equatable`, `CustomStringConvertible`, `Hashable`

---

## Required Properties

### description

```swift
var description: String
```


### urlString

```swift
var urlString: String?
```


### title

```swift
var title: String?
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


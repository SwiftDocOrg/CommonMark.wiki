# Linked

```swift
public protocol Linked: Node
```


---

## Inheritance

[`Node`](Node), `Hashable`, `Equatable`, `CustomStringConvertible`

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

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


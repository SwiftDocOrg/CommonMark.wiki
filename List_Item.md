# List.Item

```swift
public final class Item: Node
```


---

## Inheritance

[`Node`](Node), `Hashable`, `Equatable`, [`ListItemConvertible`](ListItemConvertible), `CustomStringConvertible`

---

## Initializers

### init(children:)

```swift
public convenience init(children: [Child] = [])
```


### init(_:)

```swift
public convenience init(_ closure: () -> String)
```


### init(_:)

```swift
public convenience init(_ builder: () -> BlockConvertible)
```


## Properties

### cmark_node_type

```swift
var cmark_node_type: cmark_node_type
```


### listItemValue

```swift
var listItemValue: [List.Item]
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


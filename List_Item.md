# List.Item

```swift
public final class Item: Node
```


---

## Inheritance

[`Node`](Node), [`ListItemConvertible`](ListItemConvertible), `CustomStringConvertible`, `Equatable`, `Hashable`

---

## Initializers

### init(children:)

```swift
public convenience init(children: [Inline & Node] = [])
```


### init(children:)

```swift
public convenience init(children: [Block & Node] = [])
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


### children

The list item's children.

```swift
var children: [Node]
```


## Methods

### prepend(child:)

Adds a node to the beginning of the list item's children.

```swift
@discardableResult public func prepend(child: Node) -> Bool
```

### Parameters

- child: The block to add.

### Returns
`true` if successful, otherwise `false`.


### append(child:)

Adds a node to the end of the list item's children.

```swift
@discardableResult public func append(child: Node) -> Bool
```

### Parameters

- child: The block to add.

### Returns
`true` if successful, otherwise `false`.


### insert(child:before:)

Inserts a node to the list item's children before a specified sibling.

```swift
@discardableResult public func insert(child: Node, before sibling: Node) -> Bool
```

### Parameters

- child: The block to add.
- sibling: The child before which the block is added

### Returns
`true` if successful, otherwise `false`.


### insert(child:after:)

Inserts a node to the list item's children after a specified sibling.

```swift
@discardableResult public func insert(child: Node, after sibling: Node) -> Bool
```

### Parameters

- child: The block to add.
- sibling: The child after which the block is added

### Returns
`true` if successful, otherwise `false`.


### remove(child:)

Removes a node from the list item's children.

```swift
@discardableResult public func remove(child: Node) -> Bool
```

### Parameters

- child: The block to remove.

### Returns
`true` if successful, otherwise `false`.


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


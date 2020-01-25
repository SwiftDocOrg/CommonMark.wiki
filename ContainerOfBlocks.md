# ContainerOfBlocks

```swift
public protocol ContainerOfBlocks: Node
```


---

## Inheritance

[`Node`](Node), `Hashable`, `Equatable`, `CustomStringConvertible`

---

## Required Properties

### children

The block's children.

```swift
var children: [Block & Node]
```


### description

```swift
var description: String
```


## Required Methods

### prepend(child:)

Adds a block to the beginning of the block's children.

```swift
@discardableResult public func prepend(child: Block & Node) -> Bool
```

### Parameters

- child: The block to add.

### Returns
`true` if successful, otherwise `false`.


### append(child:)

Adds a block to the end of the block's children.

```swift
@discardableResult public func append(child: Block & Node) -> Bool
```

### Parameters

- child: The block to add.

### Returns
`true` if successful, otherwise `false`.


### insert(child:before:)

Inserts a block to the block's children before a specified sibling.

```swift
@discardableResult public func insert(child: Block & Node, before sibling: Block & Node) -> Bool
```

### Parameters

- child: The block to add.
- sibling: The child before which the block is added

### Returns
`true` if successful, otherwise `false`.


### insert(child:after:)

Inserts a block to the block's children after a specified sibling.

```swift
@discardableResult public func insert(child: Block & Node, after sibling: Block & Node) -> Bool
```

### Parameters

- child: The block to add.
- sibling: The child after which the block is added

### Returns
`true` if successful, otherwise `false`.


### remove(child:)

Removes a block from the block's children.

```swift
@discardableResult public func remove(child: Block & Node) -> Bool
```

### Parameters

- child: The block to remove.

### Returns
`true` if successful, otherwise `false`.


### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


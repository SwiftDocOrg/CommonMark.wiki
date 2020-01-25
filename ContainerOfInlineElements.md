# ContainerOfInlineElements

```swift
public protocol ContainerOfInlineElements: Node
```


---

## Inheritance

[`Node`](Node), `CustomStringConvertible`, `Equatable`, `Hashable`

---

## Required Properties

### description

```swift
var description: String
```


### children

The block's children.

```swift
var children: [Inline & Node]
```


## Required Methods

### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


### prepend(child:)

Adds an inline element to the beginning of the block's children.

```swift
@discardableResult public func prepend(child: Inline & Node) -> Bool
```

### Parameters

- child: The inline element to add.

### Returns
`true` if successful, otherwise `false`.


### append(child:)

Adds an inline element to the end of the block's children.

```swift
@discardableResult public func append(child: Inline & Node) -> Bool
```

### Parameters

- child: The inline element to add.

### Returns
`true` if successful, otherwise `false`.


### insert(child:before:)

Inserts an inline element to the block's children before a specified sibling.

```swift
@discardableResult public func insert(child: Inline & Node, before sibling: Inline & Node) -> Bool
```

### Parameters

- child: The inline element to add.
- sibling: The child before which the inline element is added

### Returns
`true` if successful, otherwise `false`.


### insert(child:after:)

Inserts an inline element to the block's children after a specified sibling.

```swift
@discardableResult public func insert(child: Inline & Node, after sibling: Inline & Node) -> Bool
```

### Parameters

- child: The inline element to add.
- sibling: The child after which the inline element is added

### Returns
`true` if successful, otherwise `false`.


### remove(child:)

Removes an inline element from the block's children.

```swift
@discardableResult public func remove(child: Inline & Node) -> Bool
```

### Parameters

- child: The inline element to remove.

### Returns
`true` if successful, otherwise `false`.


### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


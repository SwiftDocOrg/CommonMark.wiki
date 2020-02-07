# Node

A CommonMark node.

``` swift
open class Node
```

## Initializers

## init()

``` swift
convenience init()
```

## init(\_:)

Creates a node from a `cmark_node` pointer.

``` swift
init(_ cmark_node: OpaquePointer)
```

## init(nonrecursively:)

``` swift
convenience init(nonrecursively: Void)
```

## Properties

## cmark\_node

A pointer to the underlying `cmark_node` for the node.

``` swift
let cmark_node: OpaquePointer
```

## managed

Whether the underlying `cmark_node` should be freed upon deallocation.

``` swift
var managed: Bool = false
```

## range

The line and column range of the element in the document.

``` swift
var range: ClosedRange<Document.Position>
```

## description

``` swift
var description: String
```

## parent

The parent of the element, if any.

``` swift
var parent: Node?
```

## cmark\_node\_type

``` swift
var cmark_node_type: cmark_node_type
```

## Methods

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```

## create(for:)

Creates and returns the `Node` subclass corresponding to
the type of a `cmark_node` pointer.

``` swift
static func create(for cmark_node: OpaquePointer!) -> Node?
```

### Returns

An instance of a `Node` subclass.

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```

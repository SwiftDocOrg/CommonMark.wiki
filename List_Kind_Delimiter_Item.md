# List.Kind.Delimiter.Item

``` swift
public final class Item: Node
```

## Inheritance

[`Node`](Node)

## Initializers

## init(delimiter:children:)

``` swift
public convenience init(delimiter: Delimiter = .none, children: [List.Item] = [])
```

## init(children:)

``` swift
public convenience init(children: [Block & Node] = [])
```

## init(children:)

``` swift
public convenience init(children: [Inline & Node] = [])
```

## Properties

## kind

``` swift
var kind: Kind
```

## cmark\_node\_type

``` swift
var cmark_node_type: cmark_node_type
```

## loose

Whether the list is loose.

``` swift
var loose: Bool
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> A list is loose if any of its constituent list items
> are separated by blank lines,
> or if any of its constituent list items
> directly contain two block-level elements with a blank line between them.
> Otherwise a list is tight.

## delimiter

``` swift
var delimiter: Delimiter
```

## cmark\_node\_type

``` swift
var cmark_node_type: cmark_node_type
```

## tight

Whether the list is tight.

``` swift
var tight: Bool
```

> Seealso: `loose`

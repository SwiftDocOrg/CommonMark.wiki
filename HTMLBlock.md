# HTMLBlock

An HTML block.

``` swift
public final class HTMLBlock: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [4.6 HTML blocks](https://spec.commonmark.org/0.29/#html-blocks)
> 
> An HTML block is a group of lines that is treated as raw HTML
> (and will not be escaped in HTML output).

## Inheritance

[`Node`](Node)

## Initializers

### `init(literal:)`

``` swift
public convenience init(literal: String? = nil)
```

### `init(literal:children:)`

``` swift
public convenience init(literal: String, children: [Inline & Node] = [])
```

### `init(_:)`

``` swift
public convenience init(_ closure: () -> String)
```

### `init(_:_:)`

``` swift
public convenience init(_ literal: String, _ builder: () -> InlineConvertible)
```

## Properties

### `cmark_node_type`

``` swift
var cmark_node_type: cmark_node_type
```

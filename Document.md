# Document

A CommonMark document.

``` swift
public final class Document: Node
```

## Inheritance

[`Node`](Node)

## Initializers

### `init(_:options:)`

Creates a document from a CommonMark string.

``` swift
public convenience init(_ commonmark: String, options: ParsingOptions = []) throws
```

#### Parameters

  - commonmark: A CommonMark string.

#### Throws

  - `Document.Error.invalid`
    if a document couldn't be constructed with the provided source.

### `init(children:)`

``` swift
public convenience init(children: [Block & Node] = [])
```

### `init(_:)`

``` swift
public convenience init(_ builder: () -> BlockConvertible)
```

## Properties

### `cmark_node_type`

``` swift
var cmark_node_type: cmark_node_type
```

## Methods

### `render(format:options:width:)`

Render a document into a given format with the specified options.

``` swift
public func render(format: RenderingFormat, options: RenderingOptions = [], width: Int = 0) -> String
```

#### Parameters

  - format: The rendering format
  - options: The rendering options
  - width: The column width used to wrap lines for rendered output (`.commonmark`, `.man`, and `.latex` formats only). Must be a positive number. Pass `0` to prevent line wrapping.

#### Returns

The rendered text.

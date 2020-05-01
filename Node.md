# Node

A CommonMark node.

``` swift
public class Node: Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, `Equatable`, `Hashable`

## Initializers

### `init(from:)`

``` swift
public required convenience init(from decoder: Decoder) throws
```

## Properties

### `range`

The line and column range of the element in the document.

``` swift
var range: ClosedRange<Document.Position>
```

### `parent`

The parent of the element, if any.

``` swift
var parent: Node?
```

### `description`

``` swift
var description: String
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

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```

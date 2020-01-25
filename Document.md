# Document

A CommonMark document.

```swift
public final class Document: Node
```


---

## Inheritance

[`Node`](Node), `CustomStringConvertible`, `Equatable`, `CustomReflectable`, `Hashable`

---

## Nested Types

- [`Document.ParsingOptions`](Document_ParsingOptions)
- [`Document.Position`](Document_Position)
- [`Document.Error`](Document_Error)
- [`Document.RenderingFormat`](Document_RenderingFormat)
- [`Document.RenderingOptions`](Document_RenderingOptions)

---

## Initializers

### init(_:options:)

Creates a document from a CommonMark string.

```swift
public convenience init(_ commonmark: String, options: ParsingOptions = []) throws
```

  - Parameter commonmark: A CommonMark string.

### Parameters
  - `Document.Error.invalid`
    if a document couldn't be constructed with the provided source.



### init(children:)

```swift
public convenience init(children: [Block & Node] = [])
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


### description

```swift
var description: String
```


### customMirror

```swift
var customMirror: Mirror
```


## Methods

### render(format:options:width:)

Render a document into a given format with the specified options.

```swift
public func render(format: RenderingFormat, options: RenderingOptions = [], width: Int = 0) -> String
```

### Parameters

- format: The rendering format
- options: The rendering options
- width: The column width used to wrap lines for rendered output (`.commonmark`, `.man`, and `.latex` formats only). Must be a positive number. Pass `0` to prevent line wrapping.

### Returns
The rendered text.


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


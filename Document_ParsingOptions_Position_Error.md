# Document.ParsingOptions.Position.Error

An error when creating a document.

``` swift
public enum Error
```

## Inheritance

`Swift.Error`

## Nested Types

[`Document.ParsingOptions.Position.Error.RenderingFormat`](Document_ParsingOptions_Position_Error_RenderingFormat)

## Enumeration Cases

## invalid

A document couldn't be constructed with the provided source.

``` swift
case invalid
```

## Initializers

## init(children:)

``` swift
public convenience init(children: [Block & Node] = [])
```

## init(\_:options:)

Creates a document from a CommonMark string.

``` swift
public convenience init(_ commonmark: String, options: ParsingOptions = []) throws
```

  - Parameter commonmark: A CommonMark string.

### Throws

  - `Document.Error.invalid`
    if a document couldn't be constructed with the provided source.

## Properties

## cmark\_node\_type

``` swift
var cmark_node_type: cmark_node_type
```

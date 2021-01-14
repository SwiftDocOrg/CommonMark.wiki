# Document

A CommonMark document.

``` swift
public final class Document: Node
```

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable)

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

## Methods

### `accept(visitor:)`

``` swift
public func accept<T: Visitor>(visitor: T)
```

# Paragraph

A paragraph.

``` swift
public final class Paragraph: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29/#thematic-breaks):

> ## [4.8 Paragraphs](https://spec.commonmark.org/0.29/#paragraphs)
> 
> A sequence of non-blank lines
> that cannot be interpreted as other kinds of blocks
> forms a paragraph.
> The contents of the paragraph are the result of
> parsing the paragraph’s raw content as inlines.
> The paragraph’s raw content is formed by
> concatenating the lines and removing initial and final whitespace.

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable), [`InlineConvertible`](./InlineConvertible)

## Initializers

### `init(text:replacingNewLinesWithBreaks:)`

``` swift
public convenience init(text string: String, replacingNewLinesWithBreaks: Bool = true)
```

### `init(children:)`

``` swift
public convenience init(children: [Inline & Node] = [])
```

### `init(_:)`

``` swift
public convenience init(_ builder: () -> InlineConvertible)
```

### `init(_:)`

``` swift
public convenience init(_ closure: () -> String)
```

## Properties

### `inlineValue`

``` swift
var inlineValue: [Inline & Node]
```

## Methods

### `accept(visitor:)`

``` swift
public func accept<T: Visitor>(visitor: T)
```

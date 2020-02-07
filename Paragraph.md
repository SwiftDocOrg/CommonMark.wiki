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

[`Node`](Node)

## Initializers

## init(\_:)

``` swift
public convenience init(_ builder: () -> InlineConvertible)
```

## init(text:replacingNewLinesWithBreaks:)

``` swift
public convenience init(text string: String, replacingNewLinesWithBreaks: Bool = true)
```

## init(\_:)

``` swift
public convenience init(_ closure: () -> String)
```

## init(children:)

``` swift
public convenience init(children: [Inline & Node] = [])
```

## Properties

## cmark\_node\_type

``` swift
var cmark_node_type: cmark_node_type
```

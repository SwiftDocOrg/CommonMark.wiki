# ThematicBreak

A thematic break.

``` swift
public final class ThematicBreak: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29/):

> ## [4.1 Thematic breaks](https://spec.commonmark.org/0.29/#thematic-breaks)
> 
> A line consisting of 0-3 spaces of indentation,
> followed by a sequence of three or more matching -, \_, or \* characters,
> each followed optionally by any number of spaces or tabs,
> forms a thematic break.

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable)

## Initializers

### `init()`

``` swift
public convenience init()
```

## Methods

### `accept(visitor:)`

``` swift
public func accept<T: Visitor>(visitor: T)
```

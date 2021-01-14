# Text

Textual content.

``` swift
public final class Text: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.11 Textual content](https://spec.commonmark.org/0.29/#textual-content)
> 
> Any characters not given an interpretation by the above rules
> will be parsed as plain textual content.

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable)

## Initializers

### `init(literal:)`

``` swift
public convenience init(literal: String? = nil)
```

### `init(_:)`

``` swift
public convenience init(_ closure: () -> String)
```

## Methods

### `accept(visitor:)`

``` swift
public func accept<T: Visitor>(visitor: T)
```

# BlockQuote

A block quote.

``` swift
public final class BlockQuote: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [5.1 Block quotes](https://spec.commonmark.org/0.29/#block-quotes)
> 
> A block quote marker consists of 0-3 spaces of initial indent,
> plus (a) the character \> together with a following space,
> or (b) a single character \> not followed by a space.

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable)

## Initializers

### `init(children:)`

``` swift
public convenience init(children: [Block & Node] = [])
```

### `init(_:)`

``` swift
public convenience init(_ closure: () -> String)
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

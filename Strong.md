# Strong

A strong emphasis span.

``` swift
public final class Strong: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.4 Emphasis and strong emphasis](https://spec.commonmark.org/0.29/#emphasis-and-strong-emphasis)

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable)

## Initializers

### `init(text:)`

``` swift
public convenience init(text string: String)
```

### `init(children:)`

``` swift
public convenience init(children: [Inline & Node] = [])
```

### `init(_:)`

``` swift
public convenience init(_ closure: () -> String)
```

### `init(_:)`

``` swift
public convenience init(_ builder: () -> InlineConvertible)
```

## Methods

### `accept(visitor:)`

``` swift
public func accept<T: Visitor>(visitor: T)
```

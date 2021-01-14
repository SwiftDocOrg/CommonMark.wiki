# Code

A code span.

``` swift
public final class Code: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.3 Code spans](https://spec.commonmark.org/0.29/#code-spans)
> 
> A code span begins with a backtick string
> and ends with a backtick string of equal length.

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

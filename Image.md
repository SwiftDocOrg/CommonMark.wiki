# Image

An image.

``` swift
public final class Image: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.6 Images](https://spec.commonmark.org/0.29/#images)

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable)

## Initializers

### `init(urlString:title:)`

``` swift
public convenience init(urlString: String, title: String? = nil)
```

## Methods

### `accept(visitor:)`

``` swift
public func accept<T: Visitor>(visitor: T)
```

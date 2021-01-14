# Link

A link.

``` swift
public final class Link: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.5 Links](https://spec.commonmark.org/0.29/#links)
> 
> A link contains link text (the visible text),
> a link destination (the URI that is the link destination),
> and optionally a link title.

> ## [4.7 Link reference definitions](https://spec.commonmark.org/0.29/#link-reference-definitions)

> ## [6.7 Autolinks](https://spec.commonmark.org/0.29/#autolinks)

## Inheritance

[`Node`](./Node), [`Visitable`](./Visitable)

## Initializers

### `init(urlString:title:text:)`

``` swift
public convenience init(urlString: String, title: String? = nil, text string: String)
```

### `init(urlString:title:children:)`

``` swift
public convenience init(urlString: String?, title: String?, children: [Inline & Node] = [])
```

### `init(urlString:title:_:)`

``` swift
public convenience init(urlString: String?, title: String?, _ builder: () -> InlineConvertible)
```

## Methods

### `accept(visitor:)`

``` swift
public func accept<T: Visitor>(visitor: T)
```

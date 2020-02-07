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

[`Node`](Node)

## Initializers

## init(urlString:title:children:)

``` swift
public convenience init(urlString: String?, title: String?, children: [Inline & Node] = [])
```

## init(urlString:title:text:)

``` swift
public convenience init(urlString: String, title: String? = nil, text string: String)
```

## init(urlString:title:\_:)

``` swift
public convenience init(urlString: String?, title: String?, _ builder: () -> InlineConvertible)
```

## Properties

## cmark\_node\_type

``` swift
var cmark_node_type: cmark_node_type
```

## title

``` swift
var title: String?
```

## urlString

``` swift
var urlString: String?
```

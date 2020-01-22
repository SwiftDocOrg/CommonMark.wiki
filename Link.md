# Link

A link.

```swift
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


---

## Inheritance

[`Node`](Node), `CustomStringConvertible`, `Hashable`

---

## Properties

### urlString

```swift
var urlString: String?
```


### title

```swift
var title: String?
```


### description

```swift
var description: String
```


## Methods

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


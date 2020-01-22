# HTMLBlock

An HTML block.

```swift
public final class HTMLBlock: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [4.6 HTML blocks](https://spec.commonmark.org/0.29/#html-blocks)
> 
> An HTML block is a group of lines that is treated as raw HTML
> (and will not be escaped in HTML output).


---

## Inheritance

[`Node`](Node), `CustomStringConvertible`, `Hashable`

---

## Properties

### description

```swift
var description: String
```


## Methods

### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```


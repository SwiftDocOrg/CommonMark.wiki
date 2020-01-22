# Text

Textual content.

```swift
public final class Text: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [6.11 Textual content](https://spec.commonmark.org/0.29/#textual-content)
> 
> Any characters not given an interpretation by the above rules
> will be parsed as plain textual content.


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


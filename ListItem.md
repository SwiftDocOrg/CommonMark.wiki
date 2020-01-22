# ListItem

A bullet list.

```swift
public final class ListItem: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [5.3 Lists](https://spec.commonmark.org/0.29/#lists)
> 
> A list is a sequence of one or more list items of the same type.
> The list items may be separated by any number of blank lines.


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


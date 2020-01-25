# CodeBlock

A code block.

```swift
public final class CodeBlock: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [4.4 Indented code blocks](https://spec.commonmark.org/0.29/#indented-code-blocks)
> 
> An indented code block is composed of
> one or more indented chunks separated by blank lines.
> An indented chunk is a sequence of non-blank lines,
> each indented four or more spaces.
> The contents of the code block are the literal contents of the lines,
> including trailing line endings,
> minus four spaces of indentation.
> An indented code block has no info string.

> ## [4.5 Fenced code blocks](https://spec.commonmark.org/0.29/#fenced-code-blocks)
> 
> A code fence is a sequence of
> at least three consecutive backtick characters (\`) or tildes (~).
> (Tildes and backticks cannot be mixed.)
> A fenced code block begins with a code fence,
> indented no more than three spaces.


---

## Inheritance

[`Node`](Node), `Hashable`, `Equatable`, `CustomStringConvertible`

---

## Initializers

### init(literal:)

```swift
public convenience init(literal: String? = nil)
```


### init(literal:fenceInfo:)

```swift
public convenience init(literal: String, fenceInfo: String? = nil)
```


### init(_:)

```swift
public convenience init(_ closure: () -> String)
```


### init(_:_:)

```swift
public convenience init(_ fenceInfo: String, _ builder: () -> String)
```


## Properties

### cmark_node_type

```swift
var cmark_node_type: cmark_node_type
```


### fenceInfo

```swift
var fenceInfo: String?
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


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Node, rhs: Node) -> Bool
```


# Document.RenderingOptions

Options for rendering a CommonMark document.

```swift
public struct RenderingOptions: OptionSet
```


---

## Inheritance

`OptionSet`

---

## Initializers

### init(rawValue:)

```swift
public init(rawValue: Int32 = CMARK_OPT_DEFAULT)
```


## Properties

### rawValue

```swift
var rawValue: Int32
```


### unsafe

Render raw HTML and "unsafe" links.

```swift
let unsafe = RenderingOptions(rawValue: CMARK_OPT_UNSAFE)
```

A link is considered to be "unsafe"
if its scheme is `javascript:`, `vbscript:`, or `file:`,
or if its scheme is `data:`
and the MIME type of the encoded data isn't one of the following:

By default,
raw HTML is replaced by a placeholder HTML comment.
Unsafe links are replaced by empty strings.

> **Important**: This option has an effect only when rendering HTML.


### noBreaks

Render softbreak elements as spaces.

```swift
let noBreaks = RenderingOptions(rawValue: CMARK_OPT_NOBREAKS)
```

> **Important**: This option has no effect when rendering XML.


### hardBreaks

Render softbreak elements as hard line breaks.

```swift
let hardBreaks = RenderingOptions(rawValue: CMARK_OPT_HARDBREAKS)
```

> **Important**: This option has no effect when rendering XML.


### includeSourcePosition

Include a `data-sourcepos` attribute on all block elements
to map the rendered output to the source input.

```swift
let includeSourcePosition = RenderingOptions(rawValue: CMARK_OPT_SOURCEPOS)
```

> **Important**: This option has an effect only when rendering HTML or XML.


# Node.RenderingOptions

Options for rendering a CommonMark document.

``` swift
public struct RenderingOptions: OptionSet
```

## Inheritance

`OptionSet`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int32 = CMARK_OPT_DEFAULT)
```

## Properties

### `rawValue`

``` swift
var rawValue: Int32
```

### `unsafe`

Render raw HTML and "unsafe" links.

``` swift
let unsafe
```

A link is considered to be "unsafe"
if its scheme is `javascript:`, `vbscript:`, or `file:`,
or if its scheme is `data:`
and the MIME type of the encoded data isn't one of the following:

  - `image/png`

  - `image/gif`

  - `image/jpeg`

  - `image/webp`

By default,
raw HTML is replaced by a placeholder HTML comment.
Unsafe links are replaced by empty strings.

> 

### `noBreaks`

Render softbreak elements as spaces.

``` swift
let noBreaks
```

> 

### `hardBreaks`

Render softbreak elements as hard line breaks.

``` swift
let hardBreaks
```

> 

### `includeSourcePosition`

Include a `data-sourcepos` attribute on all block elements
to map the rendered output to the source input.

``` swift
let includeSourcePosition
```

> 

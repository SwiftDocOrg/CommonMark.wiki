# Document.ParsingOptions

Options for parsing CommonMark text.

``` swift
public struct ParsingOptions: OptionSet
```

## Inheritance

`OptionSet`

## Nested Types

[`Document.ParsingOptions.Position`](Document_ParsingOptions_Position)

## Initializers

## init(rawValue:)

``` swift
public init(rawValue: Int32 = CMARK_OPT_DEFAULT)
```

## Properties

## rawValue

``` swift
var rawValue: Int32
```

## smart

Convert ASCII punctuation characters
to "smart" typographic punctuation characters.

``` swift
let smart = RenderingOptions(rawValue: CMARK_OPT_SMART)
```

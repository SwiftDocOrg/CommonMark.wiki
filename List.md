# List

An ordered list.

``` swift
public final class List: Node
```

From the [CommonMark Spec](https://spec.commonmark.org/0.29):

> ## [5.3 Lists](https://spec.commonmark.org/0.29/#lists)
> 
> A list is a sequence of one or more list items of the same type.
> The list items may be separated by any number of blank lines.

> ## [5.2 List items](https://spec.commonmark.org/0.29/#list-items)
> 
> A list marker is a bullet list marker or an ordered list marker.
> 
> An ordered list marker is a sequence of 1–9 arabic digits (0-9),
> followed by either a . character or a ) character.
> (The reason for the length limit is that
> with 10 digits we start seeing integer overflows in some browsers.)

## Inheritance

[`Node`](Node)

## Nested Types

[`List.Kind`](List_Kind)

## Initializers

## init(of:delimiter:tight:\_:)

``` swift
public convenience init<Values>(of values: Values, delimiter: Delimiter = .none, tight: Bool = true, _ closure: (Values.Element) -> String) where Values: Sequence
```

## init(delimiter:tight:\_:)

``` swift
public convenience init(delimiter: Delimiter = .none, tight: Bool = true, _ builder: () -> ListItemConvertible)
```

## init(\_:)

``` swift
public convenience init(_ closure: () -> String)
```

## init(of:delimiter:tight:\_:)

``` swift
public convenience init<Values>(of values: Values, delimiter: Delimiter = .none, tight: Bool = true, _ builder: (Values.Element) -> ListItemConvertible) where Values: Sequence
```

## init(\_:)

``` swift
public convenience init(_ builder: () -> BlockConvertible)
```

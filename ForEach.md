# ForEach

``` swift
public struct ForEach
```

## Initializers

## init(in:\_:)

``` swift
public init<Values>(in values: Values, _ builder: (Values.Element) -> BlockConvertible) where Values: Sequence
```

## Properties

## listItemValue

``` swift
var listItemValue: [List.Item]
```

## blockValue

``` swift
var blockValue: [Block & Node]
```

## children

``` swift
var children: [BlockConvertible] = []
```

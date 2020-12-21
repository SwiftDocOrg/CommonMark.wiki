# ForEach

``` swift
public struct ForEach
```

## Inheritance

[`BlockConvertible`](./BlockConvertible), [`ListItemConvertible`](./ListItemConvertible)

## Initializers

### `init(in:_:)`

``` swift
public init<Values>(in values: Values, _ builder: (Values.Element) -> BlockConvertible) where Values: Sequence
```

## Properties

### `blockValue`

``` swift
var blockValue: [Block & Node]
```

### `listItemValue`

``` swift
var listItemValue: [List.Item]
```

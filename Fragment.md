# Fragment

``` swift
public struct Fragment
```

## Inheritance

[`BlockConvertible`](./BlockConvertible), [`ListItemConvertible`](./ListItemConvertible)

## Initializers

### `init(_:)`

``` swift
public init(_ builder: () -> String)
```

### `init(_:)`

``` swift
public init(_ builder: () -> BlockConvertible)
```

## Properties

### `children`

``` swift
var children: [Block & Node] = []
```

### `blockValue`

``` swift
var blockValue: [Block & Node]
```

### `listItemValue`

``` swift
var listItemValue: [List.Item]
```

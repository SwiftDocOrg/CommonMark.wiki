# Fragment

``` swift
public struct Fragment
```

## Initializers

## init(children:)

``` swift
init(children: [Block & Node])
```

## init(\_:)

``` swift
public init(_ builder: () -> String)
```

## init(\_:)

``` swift
public init(_ builder: () -> BlockConvertible)
```

## Properties

## blockValue

``` swift
var blockValue: [Block & Node]
```

## listItemValue

``` swift
var listItemValue: [List.Item]
```

## children

``` swift
var children: [Block & Node] = []
```

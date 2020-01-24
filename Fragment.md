# Fragment

```swift
public struct Fragment: Block
```


---

## Inheritance

[`Block`](Block), [`ListItemConvertible`](ListItemConvertible), [`BlockConvertible`](BlockConvertible)

---

## Initializers

### init(_:)

```swift
public init(_ builder: () -> String)
```


## Properties

### listItemValue

```swift
var listItemValue: [List.Item]
```


### blockValue

```swift
var blockValue: [Block & Node]
```


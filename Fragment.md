# Fragment

```swift
public struct Fragment: Block
```


---

## Inheritance

[`Block`](Block), [`BlockConvertible`](BlockConvertible), [`ListItemConvertible`](ListItemConvertible)

---

## Initializers

### init(_:)

```swift
public init(_ builder: () -> String)
```


## Properties

### blockValue

```swift
var blockValue: [Block & Node]
```


### listItemValue

```swift
var listItemValue: [List.Item]
```


# CommonMarkBuilder

``` swift
@_functionBuilder public struct CommonMarkBuilder
```

## Methods

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ children: InlineConvertible) -> InlineConvertible
```

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ children: BlockConvertible) -> BlockConvertible
```

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ children: ListItemConvertible) -> ListItemConvertible
```

### `buildIf(_:)`

``` swift
public static func buildIf(_ child: InlineConvertible?) -> InlineConvertible
```

### `buildIf(_:)`

``` swift
public static func buildIf(_ child: BlockConvertible?) -> BlockConvertible
```

### `buildIf(_:)`

``` swift
public static func buildIf(_ child: ListItemConvertible?) -> ListItemConvertible
```

### `buildEither(first:)`

``` swift
public static func buildEither(first: InlineConvertible) -> InlineConvertible
```

### `buildEither(second:)`

``` swift
public static func buildEither(second: InlineConvertible) -> InlineConvertible
```

### `buildEither(first:)`

``` swift
public static func buildEither(first: BlockConvertible) -> BlockConvertible
```

### `buildEither(second:)`

``` swift
public static func buildEither(second: BlockConvertible) -> BlockConvertible
```

### `buildEither(first:)`

``` swift
public static func buildEither(first: ListItemConvertible) -> ListItemConvertible
```

### `buildEither(second:)`

``` swift
public static func buildEither(second: ListItemConvertible) -> ListItemConvertible
```

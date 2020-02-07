# version

## version

The version of CommonMark used by this package.

``` swift
let version: Version = (
    major: Int((cmark_version() & 0xFF0000) >> 16),
    minor: Int((cmark_version() & 0xFF00) >> 8),
    patch: Int((cmark_version() & 0xFF))
)
```

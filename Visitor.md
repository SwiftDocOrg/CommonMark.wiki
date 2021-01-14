# Visitor

Visitor for walking a visitable structure.

``` swift
public protocol Visitor
```

Override the appropriate `func visit(…:)`'s return value
to customize the behavior (e.g. skip a given element's children),
with sub-types overriding their super-type's behavior.

The default implementation of `func visit(…:)`returns `.inherit`,
resulting in a deep walk over the entire document.

## Sub-type inheritance

``` plain
Node
├── Block
│   ├── ContainerBlock
│   │   ├── BlockQuote
│   │   ├── List
│   │   └── List.Item
│   │
│   └── LeafBlock
│       ├── CodeBlock
│       ├── HTMLBlock
│       ├── Heading
│       ├── Paragraph
│       └── ThematicBreak
│
└── Inline
    ├── Code
    ├── Emphasis
    ├── HardLineBreak
    ├── Image
    ├── Link
    ├── RawHTML
    ├── SoftLineBreak
    ├── Strong
    └── Text
```

## Order of Visitation

The order of object-wise visitations is: super-type before sub-type.

## Order of Post-Visitation

The order of object-wise visitations is: sub-type before super-type.

## Requirements

### walk(\_:​)

Walks a visitable structure.

``` swift
func walk<T: Visitable>(_ visitable: T)
```

#### Parameters

  - visitable: The structure to walk.

### visit(document:​)

``` swift
func visit(document: Document) -> VisitorContinueKind
```

### visitPost(document:​)

``` swift
func visitPost(document: Document)
```

### visit(node:​)

``` swift
func visit(node: Node) -> VisitorContinueKind
```

### visitPost(node:​)

``` swift
func visitPost(node: Node)
```

### visit(block:​)

``` swift
func visit(block: Block) -> VisitorContinueKind
```

### visitPost(block:​)

``` swift
func visitPost(block: Block)
```

### visit(containerBlock:​)

``` swift
func visit(containerBlock: ContainerBlock) -> VisitorContinueKind
```

### visitPost(containerBlock:​)

``` swift
func visitPost(containerBlock: ContainerBlock)
```

### visit(blockQuote:​)

``` swift
func visit(blockQuote: BlockQuote) -> VisitorContinueKind
```

### visitPost(blockQuote:​)

``` swift
func visitPost(blockQuote: BlockQuote)
```

### visit(list:​)

``` swift
func visit(list: List) -> VisitorContinueKind
```

### visitPost(list:​)

``` swift
func visitPost(list: List)
```

### visit(listItem:​)

``` swift
func visit(listItem: List.Item) -> VisitorContinueKind
```

### visitPost(listItem:​)

``` swift
func visitPost(listItem: List.Item)
```

### visit(leafBlock:​)

A block that can only contain inline elements.

``` swift
func visit(leafBlock: LeafBlock) -> VisitorContinueKind
```

### visitPost(leafBlock:​)

``` swift
func visitPost(leafBlock: LeafBlock)
```

### visit(heading:​)

``` swift
func visit(heading: Heading) -> VisitorContinueKind
```

### visitPost(heading:​)

``` swift
func visitPost(heading: Heading)
```

### visit(paragraph:​)

``` swift
func visit(paragraph: Paragraph) -> VisitorContinueKind
```

### visitPost(paragraph:​)

``` swift
func visitPost(paragraph: Paragraph)
```

### visit(htmlBlock:​)

``` swift
func visit(htmlBlock: HTMLBlock) -> VisitorContinueKind
```

### visitPost(htmlBlock:​)

``` swift
func visitPost(htmlBlock: HTMLBlock)
```

### visit(codeBlock:​)

``` swift
func visit(codeBlock: CodeBlock) -> VisitorContinueKind
```

### visitPost(codeBlock:​)

``` swift
func visitPost(codeBlock: CodeBlock)
```

### visit(thematicBreak:​)

``` swift
func visit(thematicBreak: ThematicBreak) -> VisitorContinueKind
```

### visitPost(thematicBreak:​)

``` swift
func visitPost(thematicBreak: ThematicBreak)
```

### visit(inline:​)

``` swift
func visit(inline: Inline) -> VisitorContinueKind
```

### visitPost(inline:​)

``` swift
func visitPost(inline: Inline)
```

### visit(text:​)

``` swift
func visit(text: Text) -> VisitorContinueKind
```

### visitPost(text:​)

``` swift
func visitPost(text: Text)
```

### visit(strong:​)

``` swift
func visit(strong: Strong) -> VisitorContinueKind
```

### visitPost(strong:​)

``` swift
func visitPost(strong: Strong)
```

### visit(emphasis:​)

``` swift
func visit(emphasis: Emphasis) -> VisitorContinueKind
```

### visitPost(emphasis:​)

``` swift
func visitPost(emphasis: Emphasis)
```

### visit(link:​)

``` swift
func visit(link: Link) -> VisitorContinueKind
```

### visitPost(link:​)

``` swift
func visitPost(link: Link)
```

### visit(image:​)

``` swift
func visit(image: Image) -> VisitorContinueKind
```

### visitPost(image:​)

``` swift
func visitPost(image: Image)
```

### visit(code:​)

``` swift
func visit(code: Code) -> VisitorContinueKind
```

### visitPost(code:​)

``` swift
func visitPost(code: Code)
```

### visit(rawHTML:​)

``` swift
func visit(rawHTML: RawHTML) -> VisitorContinueKind
```

### visitPost(rawHTML:​)

``` swift
func visitPost(rawHTML: RawHTML)
```

### visit(softLineBreak:​)

``` swift
func visit(softLineBreak: SoftLineBreak) -> VisitorContinueKind
```

### visitPost(softLineBreak:​)

``` swift
func visitPost(softLineBreak: SoftLineBreak)
```

### visit(hardLineBreak:​)

``` swift
func visit(hardLineBreak: HardLineBreak) -> VisitorContinueKind
```

### visitPost(hardLineBreak:​)

``` swift
func visitPost(hardLineBreak: HardLineBreak)
```

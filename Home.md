# Types

  - [BlockQuote](./BlockQuote):
    A block quote.
  - [CodeBlock](./CodeBlock):
    A code block.
  - [HTMLBlock](./HTMLBlock):
    An HTML block.
  - [Heading](./Heading):
    A heading.
  - [List](./List):
    An ordered list.
  - [List.Kind](./List_Kind)
  - [List.Delimiter](./List_Delimiter)
  - [List.Item](./List_Item)
  - [Paragraph](./Paragraph):
    A paragraph.
  - [ThematicBreak](./ThematicBreak):
    A thematic break.
  - [Document](./Document):
    A CommonMark document.
  - [Document.ParsingOptions](./Document_ParsingOptions):
    Options for parsing CommonMark text.
  - [Document.Position](./Document_Position):
    A position within a document.
  - [Document.Error](./Document_Error):
    An error when creating a document.
  - [Code](./Code):
    A code span.
  - [Emphasis](./Emphasis):
    An emphasis span.
  - [HardLineBreak](./HardLineBreak):
    A hard line break.
  - [Image](./Image):
    An image.
  - [Link](./Link):
    A link.
  - [RawHTML](./RawHTML):
    Raw HTML.
  - [SoftLineBreak](./SoftLineBreak):
    A soft line break.
  - [Strong](./Strong):
    A strong emphasis span.
  - [Text](./Text):
    Textual content.
  - [Node](./Node):
    A CommonMark node.
  - [Node.RenderingFormat](./Node_RenderingFormat):
    Formats for rendering a document.
  - [Node.RenderingOptions](./Node_RenderingOptions):
    Options for rendering a CommonMark document.
  - [VisitorContinueKind](./VisitorContinueKind)
  - [CommonMarkBuilder](./CommonMarkBuilder)
  - [ForEach](./ForEach)
  - [Fragment](./Fragment)
  - [Section](./Section)
  - [StringBuilder](./StringBuilder)

# Protocols

  - [Block](./Block):
    A block structure element.
  - [ContainerBlock](./ContainerBlock):
    A block that can contain other blocks.
  - [LeafBlock](./LeafBlock):
    A block that can only contain inline elements.
  - [ContainerOfBlocks](./ContainerOfBlocks)
  - [ContainerOfInlineElements](./ContainerOfInlineElements)
  - [Inline](./Inline):
    An inline content element.
  - [LineBreak](./LineBreak):
    A line break element.
  - [Linked](./Linked)
  - [Literal](./Literal):
    An element with literal contents.
  - [Visitable](./Visitable)
  - [Visitor](./Visitor):
    Visitor for walking a visitable structure.
  - [BlockConvertible](./BlockConvertible)
  - [InlineConvertible](./InlineConvertible)
  - [ListItemConvertible](./ListItemConvertible)

# Global Typealiases

  - [Version](./Version):
    A version number.

# Global Variables

  - [version](./version):
    The version of CommonMark used by this package.

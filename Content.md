This section addresses how content (within a cell) is implemented, generally, you will mainly be dealing with plaintext content (TextContent) when loading data from a file or otherwise, so generally you shouldn't need to worry about implementing different content types. However, if you are manually adding data to a table, you will need to decide what content type to use.

## How content types function:
The interface `ITableContent` is a generic interface for defining a single content type (such as images or text). Implementations of `ITableContent` are their own unique content type which is impossible/harder to represent with just plaintext.

Content is stored per `TableCell` in `TableCell.Content` which of the interface type `ITableContent`. Content types, such as `TextContent` implement this interface, each implementation of `ITableContent` has its own unique way of storing and drawing data relevant to that type.

## The available content types (as of V1.0.8):
- TextContent - For plaintext data.
- ImageContent - For image data, the image will be inserted inside the cell.
- DateContent - For `DateTime` content, provides convenient access for things such as formats/cultures. 

Additionally, each content type will have its own unique properties and methods to customize that content, E.g. TextContent contains properties for the font and text colour and ImageContent contains methods for resizing/scaling the image.

All text content types are also grouped together under an additional interface, `ITextContent` as every content type which writes text will have common properties such as text colour and font.

Keep in mind that you will have to cast the content when it is of the interface type `ITableContent` to its implementation type (E.g. `TextContent`) to access these custom properties/methods as `ITableContent` only defines methods for drawing the content onto a image (used when exporting a table).
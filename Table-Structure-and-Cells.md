This section explains how table data is stored with this library which will help to understand other sections.

## Cells:
A table is made up of cells objects, these are of the type `TableCell` and are used to store the data about that cell (such as the content within the cell). For example, the size of a cell (the size of the rendered rectangle) is dictated by the `CellSize` property and the background colour is dictated by the `BG` property.

Even more importantly is the `TablePosition` property of custom type `Vector2I` (Integer Vector2), which is the position of the cell within the table, the `X` of the property represents which column the cell is in and the `Y` of the property represents what row the cell is on.

See the section below this one (Table Structure) to understand how tables are stored.

## Table Structure
Tables, or `TableGenerator.Cells` are implemented as a one-dimensional list storing `TableCell` objects. The structure of the table itself is not stored within the `TableGenerator` object, but instead is stored by the cell objects in `TableGenerator.Cells` with the `TableCell.TablePosition` property.
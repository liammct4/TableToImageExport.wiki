This library provides a convienent method for accessing cells on a certain row or column.

You can get all of the cells on a certain row or column by using their respective methods `GetRow(int rowNumber)` and `GetColumn(int columnNumber)` in a `TableGenerator` object, these return a `TableRow` and `TableColumn` object. (Also referred to as `ITableCollection`). A `ITableCollection` refers to a collection of cells from a table which are filtered according to a set of rules (such as their position).

With a `TableRow` or `TableColumn` object, all of the cells within that row/column (according to `TableRow.RowNumber` or `TableColumn.ColumnNumber`) are stored in the collection `Cells`. E.g. A `TableColumn` object with a `ColumnNumber` of 4 will have all items in `TableColumn.Cells` in column 4.

Additionally, each `ITableCollection` implements the `IEnumerable` interface which will allows iteration through every cell in the collection. It is also important to bear in mind that the cells retrieved by a `ITableCollection` will be ordered according to the opposite axis. (E.g. The cell at index 2 in a `TableColumn` will be on the 2nd row and vice versa).

## Table Structure:
The `Cells` property of an `ITableCollection` cannot be modified as it is a read-only list, this is because you should ideally be using the `Cells` property of the parent `TableGenerator`. This does NOT mean that you cannot modify the individual cell properties of each cell in a collection, it only means that you cannot add or remove cells directly from an `ITableCollection` object.

Each `TableRow` and `TableColumn` object will also update itself anytime the main table has been changed. Each `TableRow` and `TableColumn` object will always have its cells up to date as they are linked to their parent table.

## Universal Properties:
One of the things which `TableRow` and `TableColumn` provide is the ability and convenience in modifying universal properties across every cell. Say in the common scenario where you want to change the background colour and font weight of the header of a table (the first row), you can use the following code:

```C#
TableGenerator generator = new TableGenerator();
generator.Load(someCSVFilePath);

// Rescale each column to fit the data.
generator.ExpandColumnsToContent();

// Get the header row.
TableRow header = generator.GetRow(rowNumber: 0);

// Set the header background.
header.RowBG = new Argb32(247, 236, 34); // Yellow.

// Set each cell to font.
header.RowFont = new Font(SystemFonts.Get("Times New Roman"), 15, FontStyle.Bold);
```

Each cell in the first row should have its colour set to yellow and the font set to bold. You can verify with this code below:
```C#
// Get the cell in row 0 and column 0.
TableCell topLeftCell = generator[0, 0];
Argb32 cellBG = (Argb32)topLeftCell.BG;

Console.WriteLine($"The colour of the top left cell is:\n"
		+ $"  R: {cellBG.R}\n"
		+ $"  G: {cellBG.G}\n"
		+ $"  B: {cellBG.B}");

// Outputs:
//   The colour of the top left cell is:
//     R: 247
//     G: 236
//     B: 34
```

Using `TableRow` and `TableColumn` collections is really powerful as it provides you with an easy way to modify tables without a bunch of boilerplate code to retrieve/modify cells.
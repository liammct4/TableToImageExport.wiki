Refer to other pages in this section if needed.

I have created the file **ExampleFile.csv**, this file will be used as sample data for this guide, which looks like:
```
Employee ID, Name, Address, Phone Number
F2153, Peter Church, 81 Chester Road, 0161 496 0559
F8133, Janet Mcdonald, 21 Oxford St, 0161 496 0194
F9340, Jennifer Dodson, 75 West Lane, 0161 496 0474
F1948, Douglas Hunt, 13 Consett Rd, 0161 496 0266
F2695, Emily Gray, 74 Hudson St, 0161 496 0945 
F4975, Nathan Johnson, 36 Wrexham Rd, 0161 496 0566
```

## Creating a table

To start, add the namespace references to the top of a file:
```C#
using TableToImageExport;
using TableToImageExport.TableStructure;
using TableToImageExport.DataStructures;
using TableToImageExport.TableContent;
using TableToImageExport.TableContent.ContentStructure;
```

Tables are created by creating a new `TableGenerator` type object. This class contains many options for manipulating data within the table and provides access to the `ExportToTable()` method used to create images.

However to start off, create a new TableGenerator object and call it `generator`:
```C#
TableGenerator generator = new TableGenerator()
```
You may have noticed that there are also 2 overloaded constructors. These allow you to load data as soon as the table is created. These accept the path to a CSV file and CSV data directly, for more information, see ()[Loading Data].

## Loading a file
I will use the CSV file at the top of this page to demonstrate, I have placed it on my desktop and have used this code to load it into the table:
```C#
// Path to the desktop, the resulting image will also be exported here.
string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
string filePath = Path.Combine(desktopPath, "ExampleFile.csv");

// Load the csv data from the path.
generator.Load(filePath);
```

The data will now be loaded into the table where you can now add additional data or stylize the table.

## Exporting
However, for now, since the table is ready for exporting, call the `ExportTable()` method which will return a bitmap object. From there you can save the image to a file, I'll just save it to the desktop and call it "ExampleFile.png":

```C#
string imagePath = Path.Combine(desktopPath, "ExampleFile.png");
Image bitmap = generator.ExportTableToImage();

// Save to the desktop.
bitmap.Save(imagePath);
```

### Output:
![1](https://user-images.githubusercontent.com/87785573/178171871-fdbb45f6-3064-4e1a-88b7-3cb1abb4ee8c.png)

As you can see, the table has been exported successfully with the csv data loaded, however you may have noticed that the text has been cut off in some columns due to the varying text size. Fortunately this can be fixed quite easily in the next section.

## Styling
### Prerequisites:
Refer to the [Content](https://github.com/liammct4/TableToImageExport/wiki/Content), [Table Structure and Cells](https://github.com/liammct4/TableToImageExport/wiki/Table-Collections-(Rows-and-Columns)) and [Rows and Columns](https://github.com/liammct4/TableToImageExport/wiki/Table-Collections-(Rows-and-Columns)) page's to fully grasp the concepts in this section.

By default, the tables generated may be inadequate for your needs and will need adjusting. This library however, allows you to customize the appearance of every part of the table.

But firstly, to fix the issues with text being cut off, the method method `ExpandColumnsToContent()` is available which will as the name suggests, expand each column so that the cell content fits. So modifying the code:

```C#
TableGenerator generator = new();
string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
string filePath = Path.Combine(desktopPath, "ExampleFile.csv");

// Load the csv data from the path.
generator.Load(filePath);

// Add 20 pixels of extra space.
generator.ExpandColumnsToContent(overflow: 20);

string imagePath = Path.Combine(desktopPath, "ExampleFile.png");
Image bitmap = generator.ExportTableToImage();

// Save to the desktop.
bitmap.Save(imagePath);
```

#### Output:
![2](https://user-images.githubusercontent.com/87785573/178171886-210e8364-261e-4dd2-95e0-4614d6e97fb2.png)

The table has been fixed! You can also do this for rows as well, with the `ExpandRowsToContent()` method, this is mostly useful when dealing with multi lined text and image content (More on that later!).

### Default Settings:
By default, this library comes with a set of default settings for each customizable setting (such as font, background colour etc...), these are static fields which belong to their respective classes/implementations. Default settings (such as cell background colour) are applied when the cell/object is created, so by modifying the setting before creating/loading data, you can ensure that all cells conform to those settings.

The settings can be found as static members of `TableCell` (for generic cell properties: background, content alignment and size) and also as static members of different content types (E.g. `ITextContent`, `DateContent`). By changing the default text font (In `ITextContent`) from Times New Roman to Segoe UI, all new cells created will have their font set to Segoe UI.

Modifying the code above:
```C#
TableGenerator generator = new();
string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
string filePath = Path.Combine(desktopPath, "ExampleFile.csv");

// Make sure to change the default font BEFORE loading data as this will not affect already created cells.
ITextContent.DefaultFont = new Font(SystemFonts.Get("Segoe UI"), 15);

// Load the csv data from the path.
generator.Load(filePath);

// Add 20 pixels of extra space.
generator.ExpandColumnsToContent(overflow: 20);

string imagePath = Path.Combine(desktopPath, "ExampleFile.png");
Bitmap bitmap = generator.ExportTableToImage();

// Save to the desktop.
bitmap.Save(imagePath);
```

#### Output:
![ExampleFile](https://user-images.githubusercontent.com/87785573/179815326-8157623c-37c8-418e-a982-b05ed7e05d3d.png)

### Additional Styling Options:
#### Global Table Styling:
This library also provides additional styling methods and options for generated tables. For example, so far, each table has had rounded corners with black borders, these are available as properties of `TableGenerator`, see the list below:
- `CornerRadius` determines the radius of the exported table corners. Set to 0 to have no corners.
- `BorderColour` determines the colour of the borders between each cell.
More options may be added to this list in future updates.

##### Example:
```C#
Stream tableDataStream = ...
TableGenerator generator = new TableGenerator()
{
  CornerRadius = 0,
  BorderColour = new Argb32(200, 230, 190)
};

generator.Load(tableDataStream);
```

#### Method Styling:
A `TableGenerator` currently supports these styling methods:
- `FillMissingGaps()` will make sure that every space within the table has been filled, the gaps will be filled with empty cells which are returned by this method.
- `AddStripeRibbonsToRows(Color primary, Color secondary, int rowStartAt)` will add the classic ribbon striping commonly seen with many tables according to the primary and secondary colours, the `rowStartAt` argument will determine which row the pattern starts at (if for example you want to avoid headers, set this to 1).
- `ExpandColumnsToContent(int overflow, int minimumWidth)` expands each column to fit the content of every cell in that column ensuring the content will not be cut off. Useful for longer text and images.
- `ExpandRowsToContent(int overflow, int minimumHeight)` expands each row to fit the content of every cell in that row ensuring the content will not be cut off. Useful for multi lined text and images.

More styling methods may be added in future updates.

##### Example:
```C#
// Ensure the content isn't cut off, give 25 pixels of extra margin aswell.
generator.ExpandColumnsToContent(25)

// With no arguments specified, the stripes will be light blue and white, however, I want a red, yellow, red stripe pattern.
Color primary = new Argb32(255, 0, 0);
Color secondary = new Argb32(255, 255, 0);

// Avoid the headers so set the pattern to start 1 below.
generator.AddStripeRibbonsToRows(primary, secondary, 1);
```

#### Universal Property Styling:
**NOTE:** See the [Rows and Columns](https://github.com/liammct4/TableToImageExport/wiki/Table-Collections-(Rows-and-Columns)) page for this section.

Using the universal properties (explained on the (Rows and Columns)[] Page), you can stylize a specfic row or column. For example, to make the first column a light gray instead of white and to make the content bold, this code can be used:
```C#
/* ID Column (the first column). */
TableColumn firstIDColumn = generator.GetColumn(0);

// Set the background to a light blue/gray.
firstIDColumn.ColumnBG = new Argb32(225, 232, 225);

// Make the column bold.
firstIDColumn.ColumnFont = new Font(SystemFonts.Get("Segoe UI"), 15, FontStyle.Bold);

/* Header row */
TableRow headerRow = generator.GetRow(0);

// Set the background to a dark blue.
headerRow.RowBG = new Argb32(200, 230, 200);

// Make the row bold.
headerRow.Font = new Font(SystemFonts.Get("Segoe UI"), 17, FontStyle.Bold);
```

#### Combining all of this together:
```C#
Stream tableDataStream = ...
TableGenerator generator = new TableGenerator()
{
  CornerRadius = 0,
  BorderColour = new Argb32(200, 230, 190)
};

generator.Load(tableDataStream);

// Ensure the content isn't cut off, give 25 pixels of extra margin aswell.
generator.ExpandColumnsToContent(25)

// With no arguments specified, the stripes will be light blue and white, however, I want a red, yellow, red stripe pattern.
Color primary = new Argb32(255, 0, 0);
Color secondary = new Argb32(255, 255, 0);

// Avoid the headers so set the pattern to start 1 below.
generator.AddStripeRibbonsToRows(primary, secondary, 1);

/* ID Column (the first column). */
TableColumn firstIDColumn = generator.GetColumn(0);

// Set the background to a light blue/gray.
firstIDColumn.ColumnBG = new Argb32(225, 225, 232);

// Make the column bold.
firstIDColumn.ColumnFont = new Font(SystemFonts.Get("Segoe UI"), 15, FontStyle.Bold);

/* Header row */
TableRow headerRow = generator.GetRow(0);

// Set the background to a dark blue.
headerRow.RowBG = new Argb32(200, 200, 230);

// Make the row bold.
headerRow.Font = new Font(SystemFonts.Get("Segoe UI"), 17, FontStyle.Bold);
```

## Finishing Off:
To finish off, I will take the table generated and apply styling, you can see the full code below which I used to generate this:
```C#
TableGenerator generator = new()
{
  CornerRadius = 0,
  BorderColour = new Argb32(167, 167, 180)
};
string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
string filePath = Path.Combine(desktopPath, "ExampleFile.csv");

// Make sure to change the default font BEFORE loading data as this will not affect already created cells.
ITextContent.DefaultFont = new Font(SystemFonts.Get("Segoe UI"), 15);

// Load the csv data from the path.
generator.Load(filePath); 

// Apply styling.
generator.AddStripeRibbonsToRows();

using (TableColumn firstColumn = generator.GetColumn(0))
{
  firstColumn.ColumnBG = new Argb32(240, 235, 245);
  firstColumn.ColumnFont = new Font(SystemFonts.Get("Segoe UI"), 15, FontStyle.Bold);
}

using (TableRow header = generator.GetRow(0))
{
  header.RowBG = new Argb32(235, 230, 240);
  header.RowFont = new Font(SystemFonts.Get("Segoe UI"), 17, FontStyle.Bold);
}

generator.ExpandColumnsToContent(overflow: 20);

// Export.
string imagePath = Path.Combine(desktopPath, "ExampleFile.png");
Bitmap bitmap = generator.ExportTableToImage();

// Save to the desktop.
bitmap.Save(imagePath);
```

### Final Export:
![ExampleFile](https://user-images.githubusercontent.com/87785573/179827781-3d691012-0e47-4734-8cac-3b713a82aa25.png)


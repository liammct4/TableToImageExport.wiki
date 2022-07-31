Now, there are three main ways to load data into a table, these are:

## Loading CSV/TSV data:
This option is most likely what you will be using to load data, calling the method `Load(string filename, DataFormats format)` will load data from a CSV/TSV file at the location provided. You can choose which format the file is in from CSV (Comma Separated Values) and TSV (Tab Separated Values) with the `format` argument, when no format is specified, the file will be interpreted as a CSV file.

You can also use the overloaded method `Load(Stream csvStream, DataFormats format)` which will load data from a stream containing CSV/TSV data directly again specified from the format argument mentioned before.

These methods can also be used directly when creating the table as overloaded constructors: `TableGenerator(string filename, DataFormats format)`, `TableGenerator(Stream csvStream, DataFormats format)`.

## Load data using reflection:
This library also supports adding data by using reflection, meaning that if you have an object type (class, struct, record etc) like below:
```C#
public record Order(ItemID ID, string ItemName, int Amount, DateTime OrderPlaced, DateTime OrderArrival);
```
And with data of that type:
```C#
List<Order> orders = new List<Order>()
{
	new Order(new ItemID("A4221"), "Light Fixtures", 36, new DateTime(2022, 2, 9), new DateTime(2022, 6, 17)),
	new Order(new ItemID("K6350"), "Industrial Shelves", 12, new DateTime(2021, 11, 2), new DateTime(2021, 12, 10)),
	new Order(new ItemID("E4374"), "Benches", 21, new DateTime(2022, 9, 26), new DateTime(2023, 1, 8)),
	new Order(new ItemID("K6519"), "Studio Lights", 7, new DateTime(2022, 6, 30), new DateTime(2022, 8, 20))
};

```

You can use the method below to create a table where the data of each object gets placed in its own row.
```C#
public void LoadFromObjects<T>(ICollection<T> objects, string order, Vector2I startAt)
```
Keep in mind that this method will use reflection to load data so if you have a large dataset with alot of objects and properties, you may run into performance issues.

### Order Format:
The "order" argument is responsible for dictating what each row will look like, type the name of each property which you want (E.g. "ItemName") and separate it by dots like so: `PropertyOne.PropertyTwo.PropertyThree`. For example:

For example, suppose with the given record example and data above, I want to make a table of each Order where every row diplays the id, name and amount for an order, to do this, I would use the code below:
```C#
TableGenerator generator = new TableGenerator()
{
	CornerRadius = 0
};

generator.LoadFromObjects(objects: orders, order: "ID.ItemName.Amount", startAt: new Vector2I(0));

// Not relevant to the code above, only so cell text doesn't overflow.
generator.ExpandColumnsToContent(10);
```

#### Output:
![ordertable](https://user-images.githubusercontent.com/87785573/178128504-4069ab64-0ec2-4ae5-be9a-de95a70fbe88.png)

### Remarks:
Keep in mind that the property value added is retrieved by using the .ToString() on each property, so objects of any type will have .ToString() called on them, consider this when loading data which has custom objects as you should probably override the .ToString() method on each object. For example:

In the example above, (In the record Order), the class `ItemID` is used to store the item id for an order, the class implementation is below:

```C#
public class ItemID
{
	public string ID
	{
		get => _id;
		set
		{
			if (value is null)
			{
				throw new ArgumentNullException(nameof(ID), "The ID cannot be null.");
			}

			// The rules for an id are:
			//   - An ID must be 5 characters long.
			//   - An ID must start with a letter from A, E, K.
			//   - An ID must have four digits at the end.
			if (value.Length != 5)
			{
				throw new FormatException($"An ID must have exactly 5 characters. The ID provided, {value}, contains {value.Length} characters.");
			}

			if (!(value.StartsWith("A") || value.StartsWith("E") || value.StartsWith("K")))
			{
				throw new FormatException("An ID must start with A, E or K.");
			}

			string endNumbers = value[1..];

			if (!int.TryParse(endNumbers, out int _))
			{
				throw new FormatException("An ID must end with 4 digits.");
			}

			_id = value;
		}

	}
	private string _id;

	public ItemID(string id)
	{
		ID = id;
	}

	public static ItemID GenerateRandomID()
	{
		string ID = string.Empty;

		Random random = new Random();
		string[] prefixes = new string[] { "A", "E", "K" };

		ID += prefixes[random.Next(0, 4)];

		for (int i = 0; i < 3; i++)
		{
			ID += random.Next(0, 10).ToString();
		}

		ItemID newID = new(ID);

		return newID;
	}

	// Generally recommended to override the .ToString() method to give useful output.
	public override string ToString() => _id;

	public static bool operator ==(ItemID a, ItemID b) => a.ID == b.ID;
	public static bool operator !=(ItemID a, ItemID b) => a.ID != b.ID;
}
```

The method `.ToString()` has been overrided to directly display the string ID instead of the default .ToString() method which looks something like this: `ConsoleApp.ItemId`.

## Manually adding data:
You can also manually add data by interacting with the `Cells` property, the `Cells` property is a list of every cell within the table. It is important to remember that the structure of the table is dictated by each cell's `TablePosition` property.

When adding adding data manually through `Cells.Add()`, you should consider that every Add/Remove/Modification call will refresh every TableColumn and TableRow object. This can be bad for performance depending on how much data you are dealing with. Consider instead using the `AddInBulkCells(IEnumerable<TableCell> cells)` method to load cells in bulk.

Create cells by using the `TableGenerator.CreateNewCell` method, each cell can only be linked to one table, mixing cells into multiple tables will result in a `TableMismatchException`. These methods can be seen below:
```C#
public TableCell CreateNewCell(Vector2I position, ITableContent content = null);
```
```C#
public TableCell CreateNewCell(Vector2I tablePosition, ITableContent data, Size cellSize, ItemAlignment? contentAlignment = null, Color? BG = null);
```

You cannot directly create a new cell by its constructor (`new TableCell()`), only use these methods provided as the cell has to be linked to a table.
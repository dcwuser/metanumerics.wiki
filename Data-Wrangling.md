Meta.Numerics data wrangling APIs are in the Meta.Numerics.Data namespace. Our basic approach should be familiar to users of data frames in R and Python. Like those systems, our framework is based on column-oriented data stores and supports reading and writing data to and from a variety of different formats. Unlike those systems, our framework is compatible with .NET static typing, uses read-only views to minimize data copying, and supports nulls using the BCL's Nullable structure.

### How do I read in data from a CSV file?
Use FrameTable's static FromCsv method:
```c#
using System.IO;
using Meta.Numerics.Data;

    FrameTable table = FrameTable.FromCsv("file.csv");
    Console.WriteLine($"Read in table with {table.Columns.Count} columns and {table.Rows.Count} rows.");
    Console.WriteLine($"The names and types of the columns are as follows:");
    foreach (FrameColumn column in table.Columns) {
        Console.WriteLine($"  {column.Name} of type {column.StorageType}");
    }
```

### Can I read in JSON data?
Yes! We didn't want to write our own JSON parser (others have done that job), nor did we want Meta.Numerics
to depend on any particular JSON parsing package (that causes endless versioning issues). Fortunately, all
common JSON parsing frameworks can deserialize JSON into Dictionary<string, object> objects. Use FrameTable's
static FromDictionaries to create a FrameTable from any collection of these, or its AddRow method
to add one of them as a row to an existing FrameTable.

### How do I construct a data table programatically?
Use the ColumnDefinition type to define the schema, then fill out the table using the AddRow method.

Okay, now you have 

### How do I select a subset of the columns in my view?
Use the Select method to specify the columns you want:
```c#
    // This loads a table with a lot of columns.
    FrameTable table = FrameTable.FromCsv("test.csv");

    // This selects just a few of them?
    FrameView selected = table.Select("Id", "Height", "Weight", "Age");
```

### How do I filter out rows with nulls?

### How do I filter rows based on more complex criteria?

### How do I sort rows?

Okay, now you loaded in your data and wrangled into to get the the subset you want, in the form you want.
How do you actually do statistics on it? Older versions of Meta.Numerics required you to get your data into
purpose-built data collection types, such as Sample and TimeSeries, in order to invoke our statistical analysis
function. That had the advantage of making clear which functions were appropriate to 

```c#
   DataView view;
   PolynomialRegressionResult regression = Bivariate.PolynomialRegression(view["Weight"].As<double>(), view["Height"].As<double>());
```

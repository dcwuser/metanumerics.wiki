Meta.Numerics data wrangling APIs are in the Meta.Numerics.Data namespace. Our basic approach should be familiar to users of data frames in R and Python. Like those systems, our framework is based on column-oriented data stores and supports reading and writing data to and from a variety of different formats. Unlike those systems, our framework is compatible with .NET static typing, uses read-only views to minimize data copying, and supports nulls using the BCL's Nullable structure.

### How do I read in data from a CSV file?
Use FrameTable's static FromCsv method:
```c#
using System.IO;
using Meta.Numerics.Data;

// Using any spreadsheet application or text editor, create a file
// named test.csv in the working directory with the following content:
// Id, Name, Sex, Birthdate, Height, Weight, Result
// 1, John, M, 1970-01-02, 190.0, 75.0, True
// 2, Mary, F, 1980-02-03, 155.0, 40.0, True
// 3, Luke, M, 1990-03-04, 180.0, 60.0, False
TextReader reader = File.OpenText("test.csv");
FrameTable table = FrameTable.FromCsv(reader);
Console.WriteLine($"Imported CSV file with {table.Rows.Count} rows.");
Console.WriteLine("The names and types of the columns are:");
foreach (FrameColumn column in table.Columns) {
    Console.WriteLine($"  {column.Name} of type {column.StorageType}");
}
```
Notice that the name of each column was read from the first row and the type of each column
was inferred from the format of its text.

### What if my CSV is at a web endpoint?
That's only a little bit more complicated. Here is some code that fetches the well-known Titanic data set
into a frame table.
```c#
using System.IO;
using System.Net;
using Meta.Numerics.Data;

WebRequest request = WebRequest.Create("https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv");
WebResponse response = request.GetResponse();
TextReader reader = new StreamReader(response.GetResponseStream());
FrameTable table = FrameTable.FromCsv(reader);
```
Note that this CSV is significantly larger and more complicated than in our previous example, and successfully
parsing it indicates that Meta.Numerics can successfully deal with escaped commas, missing values, and other
issues.

### Why do I have to handle the file-reading a web-requesting?
I wish we could provide overloads that handled this for you, but these APIs are not part of .NET Standard 1.1.

### What about JSON data?
Use a JSON deserializer to produce a collection of dictionaries, then use FrameTable's FromDictionaries method. Here
is an example that gets some JSON data from the web, deserializes it using the popular Newtonsoft.Json library,
and creates a frame table from the output, all in just a few lines of code.
```c#
using System.Collections.Generic;
using System.Net;
using Newtonsoft.Json;
using Meta.Numerics.Data;

WebClient client = new WebClient();
string input = client.DownloadString("https://jsonplaceholder.typicode.com/posts");
List<Dictionary<string,object>> output = JsonConvert.DeserializeObject<List<Dictionary<string,object>>>(input);
FrameTable table = FrameTable.FromDictionaries(output);
```

### Why do I have to go get a JSON parser?
We didn't want to write our own JSON parser (others have done that job better than we could),
nor did we want Meta.Numerics to depend on any particular JSON parsing package
(that causes endless versioning issues).

### What about nulls?
Edit your CSV to leave one (or more) of the cells empty. When Meta.Numerics reads it, the type of that
column will become Nullable&lt;T&gt; instead of T and the value of that cell will be null. So Meta.Numerics.Data
handles nulls gracefully for all types of data and integrates seamlessly with the .NET Framework's
Nullable system.

### How do I construct a data table programmatically?
Use the AddColumn and AddRow methods to define a schema and add rows. Here is a programmatic reconstruction
of our first example (with a few null entries added for illustration):
```c#
            // Define the schema.
            FrameTable table = new FrameTable();
            table.AddColumn<int>("Id");
            table.AddColumn<string>("Name");
            table.AddColumn<string>("Sex");
            table.AddColumn<DateTime>("Birthdate");
            table.AddColumn<double?>("Weight");
            table.AddColumn<double?>("Height");
            table.AddColumn<bool>("Result");
            
            // Add rows using as arrays of objects.
            table.AddRow(1, "John", "M", DateTime.Parse("1970-01-02"), 190.0, 75.0, true);
            table.AddRow(2, "Mary", "F", DateTime.Parse("1980-02-03"), 155.0, null, true);

            // Add a row using a dictionary. This is verbose, but very clear.
            table.AddRow(new Dictionary<string,object>(){
                {"Id", 3},
                {"Name", "Luke"},
                {"Sex", "M"},
                {"Birthdate", DateTime.Parse("1990-03-04")},
                {"Height", null},
                {"Weight", 60.0},
                {"Result", false}
            });
```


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

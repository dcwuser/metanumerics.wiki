Once you have data in a FrameTable, Meta.Numerics allows you to filter, transform, re-shape, and otherwise manipulate it. This tutorial explains how.

### How do I select a subset of the columns in my view?
Use the Select method to specify the columns you want:
```c#
// See the "Importing Data" tutorial for how to create a frame table.
FrameView selected = table.Select("Height", "Weight", "Result");
```
You can also use the Discard method if you prefer to specify which columns to throw away instead of which to keep.

### How do I add computed columns?
Suppose you want to do some analysis using BMI as a predictor. BMI is defined as weight divided by height squared.
This code shows how to add it as a computed column.
```c#
table.AddComputedColumn("Bmi", r => (double) r["Height"] / MoreMath.Sqr((double) r["Weight"]));
Console.WriteLine($"Bmi of first subject is {table["Bmi"][0]}.");
```
Note that the value of a computed column is re-computed each time it is accessed. So if you later change
the value Height for some row, the value of Bmi will change, too. 

### How do I filter out rows with nulls?
If some of your columns are nullable (either because they contain reference-types such as strings or because
they contain Nullable&lt;T&gt; types), you can easily create a view that contains only the rows with non-null
values. To get a view without any null values, use:
```c#
FrameView filtered = table.WhereNotNull();
```
To get a view without the rows in which a particular column has a null value, but in which null values in other
columns may still be present, just give the same method the name of the column:
```c#
FrameView filtered = table.WhereNotNull("Weight");
```
In fact, the method can take any number of column names, and will eliminate rows with nulls in any of them:
```c#
FrameView filtered = table.WhereNotNull("Weight", "Height");
```
Once you have filtered out nulls from a column of type Nullable&lt;T&gt;, you can present it as a
collection of T to any API that wants one. For example:
```c#
double meanWeight = table.WhereNotNull("Weight").Columns["Weight"].As<double>().Mean();
```

### How do I filter rows based on more complex criteria?
The Where method allows you to filter rows based on any criteria at all. If your filter depends only on the
value of one column, you can use the column-specific overload:
```c#
FrameView men = table.Where<string>("Sex", s => s == "M");
```
If your filter criteria depend on the value of more than one column, you can use the row-processing overload:
```c#
FrameView shortMen = table.Where(r => ((string) r["Sex"]) == "M" && ((double) r["Height"] < 175.0));
```

### How do I sort rows?
Easy! If you want to sort by a column and the type of that column is IComparable (or Nullable of an IComparable
type), just tell OrderBy the column to sort by:
```c#
Frameview sorted = table.OrderBy("Height");
```
You can order in reverse by specifying SortOrder.Descending:
```c#
Frameview sorted = table.OrderBy("Height", SortOrder.Descending);
```
If the column type is not IComparable, or you want to specify a custom comparer, just use the the overload that
takes a Comparison delegate:
```c#
FrameView sorted = table.OrderBy<double>("Height", (v1, v2) => v1.CompareTo(v2)); 
```
Finally, if you want to make comparisons based on more than one column value, use the row-processing overload.
Here's an example that puts women before men, then shorter before taller:
```c#
FrameView sorted = table.OrderBy((r1, r2) => {
    int first = ((string) r1["Sex"]).CompareTo((string ) r2["Sex"]);
    int second = ((double) r1["Height"]).CompareTo((double) r2["Height"]);
    return first != 0 ? first : second;
});
```
Note that, if a column is nullable, and specify some sort of customer comparer, your custom comparer will need
to handle null values, unless you have already filtered the view to remove the null-valued rows.

### Don't all these transformations take up a lot of memory?
No! Of course, the original FrameTable with R rows and C columns takes up memory of order R * C. But when you
create a new FrameView by filtering, sorting, or otherwise manipulating that 2-dimensional data array,
Meta.Numerics does not create a new copy of the data requiring another R * C chunk of memory. Instead, each
new view requires only C pointers to the view's columns and R pointers to the rows of the original table, i.e.
memory of order R + C.

### Why do I have to keep specifying types?
You will notice that in a lot of our examples, you had to tell the method invoked the kind of data it will use.
For example, when you specify a filter for the "Height" column, you must tell it that your filter delegate
accepts a double. Or when you get the value of the "Height" column from a FrameRow, it comes out as an object
and you have to cast it to a double. Doesn't the machine know that the "Height" column contains doubles?
It must know, since it tells you that if you ask for table.Columns["Height"].StorageType!

The answer is that Meta.Numerics knows this, but the compiler doesn't know it. Since .NET is statically
typed, the compiler needs to know types at compile-type. For homogeneous collections of a type know at
compile-time, .NET can deal with this using generics -- the compiler know that every element extracted from
a List&lt;double&gt; is a double. But FrameTables are heterogenous collections (every column can have a different
type) of types not necessarily known at compile-time (the columns might be formed by reading from a CSV which
wasn't even written when the code compiled). So, at the point at which data is pulled out of a frame, you will
need to specify its type using either a type parameter or a cast. After that, you will get all the goodness that
comes from the compiler knowing that type in your code, but you have to take that first step.

### How do I find distinct values?
We didn't need to add our own method for this because .NET already provides one:
```c#
using System.Linq;

List<string> sexes = table["Sex"].As<string>().Distinct().ToList();
```

### How do I compute aggregate quantities for groups?

### What's missing?
Union and Join are two biggies.

Okay, now you loaded in your data and wrangled into to get the the subset you want, in the form you want.
How do you actually do statistics on it? Older versions of Meta.Numerics required you to get your data into
purpose-built data collection types, such as Sample and TimeSeries, in order to invoke our statistical analysis
function. That had the advantage of making clear which functions were appropriate to 

```c#
   DataView view;
   PolynomialRegressionResult regression = Bivariate.PolynomialRegression(view["Weight"].As<double>(), view["Height"].As<double>());
```
Once you have data in a FrameTable, Meta.Numerics allows you to filter, transform, re-shape, and otherwise manipulate it. This tutorial explains how.

### How do I select a subset of the columns in my view?
Use the Select method to specify the columns you want:
```c#
// See the "Importing Data" tutorial for how to create a frame table.
FrameView selected = table.Select("Id", "Height", "Weight", "Result");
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

### How do I filter rows based on more complex criteria?

### How do I sort rows?

### Don't all these transformations take up a memory?
No!

### Why do I have to do all this casting?

### How do I find distinct values?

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
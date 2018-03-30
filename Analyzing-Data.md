Once you have imported data and organized it into FrameViews you want to analyze,
you can easily extract individual columns as IReadOnlyLists that can be handed to
the column-oriented statistical analysis methods in the Meta.Numerics.Statistics namespace.

The basic column-extraction APIs are shown here:
```c#
using Meta.Numerics.Data;

// Get the column with (zero-based) index 6.
FrameColumn column6 = table.Columns[6];
// Get the column named "Height".
FrameColumn heightsColumn = table.Columns["Height"];
// Even easier way to get the column named "Height".
FrameColumn alsoHeightsColumn = table["Height"];
```
You can get column properties such as Count and StorageType from a FrameColumn object. You can also get individual
column values, but only as objects. To get a column as an IReadOnlyList of a given type, use the As method:
```c#
// Get heights as list of doubles
IReadOnlyList<double> heights = table["Height"].As<double>();
```
This basic pattern for extracting a column as a list of values of a particular type will be used over and over
again in these examples. It is the key to passing Meta.Numerics.Data's data into Meta.Numerics.Statistics'
statistical analysis methods.

Note that the type parameter of the As method need not be the same as the underlying storage type of the column.
As long as the values can be converted to the target type, it will all work out. You can, for example,
read an int column as doubles in order to hand it to the Mean API that expects doubles. And you can, for example,
read a bool? column as bool, as long as you have filtered to a view that doesn't contain any null values.


### How do I analyze a column of data as a sample?
Here is code that produces summary statistics for height:
```c#
using Meta.Numerics.Data;
using Meta.Numerics.Statistics;

SampleSummary summary = new SampleSummary(table["Height"].As<double>());
Console.WriteLine($"Count = {summary.Count}");
Console.WriteLine($"Mean = {summary.Mean}");
Console.WriteLine($"Standard Deviation = {summary.StandardDeviation}");
Console.WriteLine($"Skew = {summary.Skewness}");
Console.WriteLine($"Estimated population mean = {summary.PopulationMean}");
Console.WriteLine($"Estimated population standard deviation = {summary.PopulationStandardDeviation}");
```

### How do I analyze columns of data as distinct samples?
Let's see if the height differences between men and women are statistically significant by performing a t-test:
```c#
IReadOnlyList<double> maleHeights =
    table.Where<string>("Sex", s => s == "M").Columns["Height"].As<double>();
IReadOnlyList<double> femaleHeights =
    table.Where<string>("Sex", s => s == "F").Columns["Height"].As<double>();
TestResult test = Univariate.StudentTTest(maleHeights, femaleHeights);
Console.WriteLine($"t = {test.Statistic}, P = {test.Probability}");
```

### How do I analyze two columns of data as a bivariate sample?
Let's see how well we can predict weight as a linear function of height:
```c#
LinearRegressionResult fit =
    table["Height"].As<double>().LinearRegression(table["Weight"].As<double>());
Console.WriteLine($"Best fit linear model is weight = ({fit.Slope}) * height + ({fit.Intercept}).");
Console.WriteLine($"Model explains {fit.RSquared * 100.0}% of variation.");
```
Notice that we have used LinearRegression as an extension method on the output values. This allows the
code to visually reflect the mathematical relationship implied by the model: _outputs_ ~ _function_ of _inputs_.

### How do I produce cross-tabs?
Here is some code that produces a contingency table summarizing the test results for male and female subjects:
```c#
ContingencyTable<string, bool> contingency =
    Bivariate.Crosstabs(table["Sex"].As<string>(), table["Result"].As<bool>());
Console.WriteLine($"Male incidence: {contingency.ProbabilityOfColumnConditionalOnRow(true, "M")}");
```

### How do I analyze multiple columns of data as a multivariate sample?

```c#
Here is some code to produce a linear model that uses both height and weight
to try to predict our boolean test result:
MultiLinearLogisticRegressionResult logistic = 
    table["Result"].As<bool>().MultiLinearLogisticRegression(
        table["Height"].As<double>(), table["Weight"].As<double>()
    );
foreach(Parameter parameter in logistic.Parameters) {
    Console.WriteLine($"{parameter.Name} = {parameter.Estimate}");
}
```
Note again the use of an extension methods makes the code visually mirror the mathematical formulation
of our model as _output_ ~ _function_ of _inputs_. Note also that the parameter names are auto-magically
constructed from the column names, which makes it easy to see which parameter is the coefficient of which
column.

multivariate regression, means clustering

### How do I analyze a column of data as a time series?
series covariances

### But my statistics API doesn't accept my column's storage type.
The type parameter of the As method need not be the same as the underlying storage type of the column.
As long as the values can be converted to the target type, it will all work out. You can, for example,
read an int column as doubles in order to hand it to the Mean API that expects doubles. And you can, for example,
read a bool? column as bool, as long as you have filtered to a view that doesn't contain any null values.

### What else can I do?
There is so much! Look at the statistics tutorials to see even more kinds of statistical analysis you can do.

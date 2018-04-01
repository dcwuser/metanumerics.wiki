Start with some _bi-variate_ data; that is, for each measurement you have an x-value and a y-value. For example:
```c#
using System.Collection.Generics;

List<double> x = new List<double>() {-1.1, 2.2, 1.4, 0.5, 3.7};
List<double> y = new List<double>() {-2.9, 3.5, 0.9, 0.1, 6.8}; 
```

You want the line that best predicts y from x.
This is called simple linear regression, and Meta.Numerics can do it for you. Here is some sample code:
```c#
using Meta.Numerics;
using Meta.Numerics.Statistics;

LinearRegressionFitResult result = y.LinearRegression(x);
Console.WriteLine($"y = ({result.Intercept}) + ({result.Slope}) x");
```

### How good a fit is my line?
The most common measurement is r-squared, which is the fraction of the variance that is eliminated by the fit.
```c#
Console.WriteLine($"Fit explains {result.RSquared * 100.0}% of the variance");
```

### Can I get an ANOVA table for the fit?
Yes!
```c#
OneWayAnovaResult anova = result.Anova;
Console.WriteLine("Fit        dof = {0} SS = {1}", anova.Factor.DegreesOfFreedom, anova.Factor.SumOfSquares);
Console.WriteLine("Residual   dof = {0} SS = {1}", anova.Residual.DegreesOfFreedom, anova.Residual.SumOfSquares);
Console.WriteLine("Total      dof = {0} SS = {1}", anova.Total.DegreesOfFreedom, anova.Total.SumOfSquares);
```
Why, by the way, do you want an ANOVA table? Statistics programs print them out, and some people appear to feel duty-bound to copy them. But have you ever used anything besides the P-value of the corresponding F-test to draw some conclusion?

### Can I get confidence intervals on the slope and intercept?
Yes! Here is some sample code:

        // Print a 95% confidence interval on the slope
        Console.WriteLine(result.Slope.ConfidenceInterval(0.95));


### Can I get the co-variances between the fit parameters?
Yes! You can get the full fit parameter co-variance matrix, and the best fit parameters as a parameter space
vector. Here is some sample code:

    using Meta.Numerics.Matrices;

        ColumnVector b = result.Parameters;
        SymmetricMatrix C = result.CovarianceMatrix;

For a simple linear fit, the 0th index corresponds to the intercept and the 1st index corresponds to the slope.

### Can I get residuals?
Yes!
```
List<double> residuals = result.Residuals.ToList();
```

### Can I get a predicted value for a new x?
Yes!
```c#
double x1 = -2.0;
UncertainValue y1 = result.Predict(x1);
```

### Can I do more complicated regressions?
Yes! On bi-variate data, you can also do polynomial regression, non-linear regression to an arbitrary, parameterized function, and linear logistic regression. If you have multi-variate data, you can do multi-variate linear regression and multi-variate linear logistic regression. If you have error bars on your y-data you can use the UncertainSample class to fit to constants, lines, polynomials, linear combinations of arbitrary functions, and arbitrary, parameterized functions.

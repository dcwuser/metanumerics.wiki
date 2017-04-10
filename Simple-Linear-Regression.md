You have some _bi-variate_ data; that is, for each measurement you have an x-value and a y-value. You want to know the line that best predicts y from x. This is called simple linear regression, and Meta.Numerics can do it for you. Here is some sample code:

    using Meta.Numerics;
    using Meta.Numerics.Statistics;

       // sample is a BivariateSample that you have populated with data
       LinearRegressionFitResult result = sample.LinearRegression();

       // Print the best-fit slope and intercept, with error bars
       Console.WriteLine(result.Intercept);
       Console.WriteLine(result.Slope);

### Can I get values for r and F, and their corresponding probabilities?
Yes! Here is some sample code:

       // Print the r statistic quantifying the strength of the correlation,
       // and the probability of getting such a strong correlation by chance
       Console.WriteLine("r = {0}, P = {1}", result.R.Statistic, result.R.Probability);

       // Print the F statistic quantifying the degree to which the variance
       // is explained by the fit, and the corresponding probability.
       Console.WriteLine("F = {0}, P = {1}", result.F.Statistic, result.F.Probability);

Note that r and F test the same null hypothesis, so the two probabilities will be the same.

### Can I get an ANOVA table for the fit?
Yes! Here is some sample code:

       // Print out an ANOVA table showing the data behind the F-test.
       OneWayAnovaResult anova = result.Anova;
       Console.WriteLine("Regression dof = {0} SS = {1}", anova.Factor.DegreesOfFreedom, anova.Factor.SumOfSquares);
       Console.WriteLine("Residual   dof = {0} SS = {1}", anova.Residual.DegreesOfFreedom, anova.Residual,SumOfSquares);
       Console.WriteLine("Total      dof = {0} SS = {1}", anova.Total.DegreesOfFreedom, anova.Total.SumOfSquares);

Why, by the way, do you want an ANOVA table? Statistics programs print them out, and people appear to feel duty-bound to copy them. But have you ever used anything besides the P-value of the corresponding F-test to draw some conclusion?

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
Yes! Here is some sample code:

        BivariateSample residuals = result.Residuals();

### Can I get a predicted value for a new x?
Yes! Here is some sample code:

        // Get a predicted y, with error bar, for a new x
        UncertainValue y = result.Predict(x);

### Can I do more complicated regressions?
Yes! On bi-variate data, you can also do polynomial regression, non-linear regression to an arbitrary, parameterized function, and linear logistic regression. If you have multi-variate data, you can do multi-variate linear regression and multi-variate linear logistic regression. If you have error bars on your y-data you can use the UncertainSample class to fit to constants, lines, polynomials, linear combinations of arbitrary functions, and arbitrary, parameterized functions.

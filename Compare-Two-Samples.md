Here's a common statistical question: are two samples compatible? You've measured some quantity (height, income, lifespan) for two groups (male/female, treated/untreated) and you want to know: Is the measured quantity really different for the two groups? Or are whatever differences you see explainable by random fluctuations? Meta.Numerics can perform the statistical test you need.

### Student's t-Test
The t-test looks for a shift in the mean between the two samples.

    using System;
    using Meta.Numerics.Statistics;

        TestResult student = Sample.StudentTTest(a, b);
        Console.WriteLine("t = {0}, P = {1} ({2})", student.Statistic, student.Probability, student.Type);

The P-value is the chance that the observed means differ by as much as they do if the two samples actually are drawn from the same population.

### Mann-Whitney Test
The Mann-Whitney test looks for a shift in median between the two samples.

    using System;
    using Meta.Numerics.Statistics;

        TestResult mannWhitney = Sample.MannWhitneyTest(a, b);
        Console.WriteLine("U = {0}, P = {1} ({2})", mannWhitney.Statistic, mannWhitney.Probability, mannWhitney.Type);

The P-value is the chance that the observed medians differ by as much as they do if the samples actually are drawn from the same population.

### Komgororov-Smirnov Test
The Kolmogorov-Smirnov (KS) test looks for any change in the shape of the distribution of values between the two samples.

    using System;
    using Meta.Numerics.Statistics;

        TestResult kolmogorov = Sample.KolmogorovSmirnovTest(a, b);
        Console.WriteLine("D = {0}, P = {1} ({2})", kolmogorov.Statistic, kolmogorov.Probability, kolmogorov.Type);

The P-value is the chance that the D-statistic measuring the difference between the two distributions has a value as large as it does if the samples are actually drawn from the same population.

### Are Null Distributions Exact?
Yes, when it matters. Meta.Numerics has machinery to calculate exact distributions of the Mann-Whitney and Kolmogorov-Smirnov under the null hypothesis, for any sample size. Unfortunately, the time and storage requirements to calculate those distributions increases rapidly with sample size. Fortunately, asymptotic approximations that can quick and easy to calculate are available for large sample sizes. For small sample sizes, we use the exact machinery. For large sample sizes, we use the asymptotic approximations. The pick the crossover point so that P-values anywhere near conventional critical values will off by less than 10^{-4}.
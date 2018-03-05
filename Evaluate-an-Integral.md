Here is some code to numerically evaluate a simple, one-dimensional integral:

```c#
    using System;
    using Meta.Numerics;
    using Meta.Numerics.Analysis;

        // This is the area of the upper half-circle, so the value should be pi/2.
        IntegrationResult i = FunctionMath.Integrate(
            x => Math.Sqrt(1.0 - x * x),
            Interval.FromEndpoints(-1.0, 1.0)
        );
        Console.WriteLine(
            "Got value {0} with uncertainty {1} after {2} evaluations.",
            i.Estimate.Value, i.Estimate.Uncertainty, i.EvaluationCount
        );
```

### Can I do multi-dimensional integrals?
Yes! Here is some code to evaluate one of the famous [Watson integrals](http://mathworld.wolfram.com/WatsonsTripleIntegrals.html):
```c#
        Interval zeroToPi = Interval.FromEndpoints(0.0, Math.PI);
        IntegrationResult watson = MultiFunctionMath.Integrate(
            x => 1.0 / (1.0 - Math.Cos(x[0]) * Math.Cos(x[1]) * Math.Cos(x[2])),
            new Interval[] { zeroToPi, zeroToPi, zeroToPi }
         );
```
To do multidimensional integrals: use the MultiFunctionMath class instead of the FunctionMath class, provide a function that accepts an IReadOnlyList<double> instead of just one double, and provide an IReadOnlyList<Interval> instead of a single Interval to define the integration limits. The default precision targets for multi-dimensional integrals are lower than for one-dimensional integrals, and the default evaluation count limits are higher, but you can adjust them to your liking using IntegrationSettings.

### How can I change the target precision?



### Can you handle singular integrals?
Yes! Assuming, of course, that the singularity still integrates to a finite value. Soft singularities like logs
are no problem:
```c#
        // The value of this integral is the Catalan constant.
        IntegrationResult soft = FunctionMath.Integrate(
            x => -Math.Log(x) / (1.0 + x * x),
            Interval.FromEndpoints(0.0, 1.0)
        );
```
Harder singularities (closer to the 1/x limit of integrate-ability) can be integrated as long as precision
requirements aren't too high:
```c#
        // We can also handle harder singularities, if precision requirements
        // aren't too high. The value of this integral is 4.
        IntegrationResult hard = FunctionMath.Integrate(
            x => Math.Pow(x, -3.0 / 4.0),
            Interval.FromEndpoints(0.0, 1.0),
            new IntegrationSettings() { RelativePrecision = 1.0E-8 }
        );
```
### Can you handle integrals over infinite ranges?
Yes! Just specify Double.PositiveInfinity (and/or Double.NegativeInfinity) as an integration limit.
```c#
        // The value of this integral is sqrt(pi)
        IntegrationResult infinite = FunctionMath.Integrate(
            x => Math.Exp(-x* x),
            Interval.FromEndpoints(Double.NegativeInfinity, Double.PositiveInfinity)
        );
```
### Can you monitor the progress of an integral?

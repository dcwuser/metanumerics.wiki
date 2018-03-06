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
Use the overloads that accept IntegrationSettings parameters and pass them a settings object that
specifies your desired precision. Here is our half-circle integral evaluated to just 0.1% accuracy, which
will require many fewer function evaluations:
```c#
        IntegrationResult i = FunctionMath.Integrate(
            x => Math.Sqrt(1.0 - x * x),
            Interval.FromEndpoints(-1.0, 1.0),
            new IntegrationSettings() { RelativePrecision = 1.0E-3 }
        );
```
You can specify the target precision either in absolute terms by setting the AbsolutePrecision property
(e.g. AbsolutePrecision = 0.01 indicates that the uncertainty should be 0.01 or less) or in relative terms
by settings the RelativePrecision property (e.g. RelativePrecision = 0.01 indicates that the uncertainty should
be less than 1%).

If both AbsolutePrecision and RelativePrecision are specified, evaluation will terminate as soon as one is
satisfied. You can use this behavior to require a purely absolute or purely relative termination criteria by
setting the other property value to 0.0, so that it will never be satisfied.

You can also change the maximum allowed number of evaluations by setting the EvaluationBudget property. If the
required precision is not achieved after this number of function evaluations, the method will throw a NonconvergenceException.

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
Harder singularities (power laws close to the 1/x limit of integrate-ability) can be integrated as long as precision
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
Yes! In the IntegrationSettings object, set the Listener property to an Action<IntegrationResult> delgate (a function that
accepts one IntegrationResult argument and returns no values). Your listener will be called periodically as 
the integral is evaluated, allowing you to monitor the number of evaluations and precision achieved before
the termination criteria are met. Here is our original example integral with a monitor
```c#
        IntegrationResult i = FunctionMath.Integrate(
            x => Math.Sqrt(1.0 - x * x),
            Interval.FromEndpoints(-1.0, 1.0),
            new IntegrationSettings() { Listener = r => {
                Console.WriteLine($"After {r.EvaluationCount} evaluations, estimate is {r.Estimate}.");
            }}
        );
```

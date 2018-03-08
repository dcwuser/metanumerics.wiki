Finding a maximum or minimum is an extremely common practical scenario. Here's some code that finds the
the minimum in one period of the sine function:
```c#
using Meta.Numerics;
using Meta.Numerics.Analysis;

Extremum min = FunctionMath.FindMinimum(x => Math.Sin(x), Interval.FromEndpoints(0.0, 6.2));
Console.WriteLine($"Found minimum of {min.Value} at {min.Location} after {min.EvaluationCount} evaulations.");
```
To find the maximum instead use FunctionMath.FindMaximum.

### Why is the location only accurate half of full precision?
FuntionMath returned the minimum location as x = 4.7123889732405093, but 3/2 pi = 4.71238898038469, so you only
got 8 digits of precision. Isn't Meta.Numerics supposed to achieve nearly full (16-digit) precision?

It is, but for minimum-finding it runs up against a fundamental limit of floating-point. A typical minimum
is approximately quadratic, so near the minimum &delta;y ~ (&delta;x)^2. To detect that we have moved off
the minimum, we need &delta;y ~ &epsilon;, where &epsilon; is the floating point precision (about 1.0E-16).
But that implies &delta;x ~ &radic;&epsilon; (about 1.0E-8). So, for typical minima, no algorithm using
standard floating point arithmetic is going to do better than about half of full precision.

### What about multi-dimensional minima?

In real practical scenarios, you often want to find the minimum of a function that depends on several (or several dozen)
variables. Fortunately, Meta.Numerics can do that, too. Here is some code that finds the minimum of the well-known
[Rosenbrock](https://en.wikipedia.org/wiki/Rosenbrock_function) test function:
```c#
MultiExtremum rosenbrock = MultiFunctionMath.FindLocalMinimum(
    x => MoreMath.Sqr(2.0 - x[0]) + 100.0 * MoreMath.Sqr(x[1] - x[0] * x[0]),
    new double[] { 0.0, 0.0}
);
ColumnVector z = rosenbrock.Location;
Console.WriteLine($"Found minimum of {rosenbrock.Value} at [{z[0]},{z[1]}] after {rosenbrock.EvaluationCount} evaluations.");
```

### What if I don't know a good starting point?


### How do I adjust termination criteria?

### How do I monitor progress toward the minimum?

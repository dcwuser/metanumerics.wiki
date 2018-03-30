Finding a maximum or minimum is an extremely common practical scenario. Here's some code that finds the
the minimum in the first period of the sine function:
```c#
using Meta.Numerics;
using Meta.Numerics.Analysis;

Extremum min = FunctionMath.FindMinimum(x => Math.Sin(x), Interval.FromEndpoints(0.0, 6.2));
Console.WriteLine($"Found minimum of {min.Value} at {min.Location} after {min.EvaluationCount} eva;uations.");
```
To find the maximum instead of the minimum use FunctionMath.FindMaximum.

### Why is the location only accurate half of full precision?
FuntionMath returned the minimum location as x = 4.7123889732405093, but 3/2 pi = 4.71238898038469, so you only
got 8 digits of precision. Isn't Meta.Numerics supposed to achieve nearly full (16-digit) precision?

It is, but for minimum-finding it runs up against a fundamental limitation of floating-point. A typical minimum
is approximately quadratic, so near the minimum &delta;y ~ (&delta;x)^2. To detect that we have moved off
the minimum, we need &delta;y ~ &epsilon;, where &epsilon; is the floating point precision (about 1.0E-16).
But that implies &delta;x ~ &radic;&epsilon; (about 1.0E-8). So, for typical minima, no algorithm using
standard floating point arithmetic is going to do better than about half of full precision.

### What about multi-dimensional minima?
In real-world practical scenarios, you often want to find the minimum of a function that depends on several
(or several dozen) variables. Fortunately, Meta.Numerics can do that, too.
Here is some code that finds the minimum of the well-known
[Rosenbrock](https://en.wikipedia.org/wiki/Rosenbrock_function) test function:
```c#
using Meta.Numerics.Analysis;
using Meta.Numerics.Matrices;

MultiExtremum rosenbrock = MultiFunctionMath.FindLocalMinimum(
    x => MoreMath.Sqr(2.0 - x[0]) + 100.0 * MoreMath.Sqr(x[1] - x[0] * x[0]),
    new ColumnVector(0.0, 0.0)
);
ColumnVector z = rosenbrock.Location;
Console.WriteLine($"Found minimum of {rosenbrock.Value} at ({z[0]}, {z[1]}) after {rosenbrock.EvaluationCount} evaluations.");
```
Notice that you are required to supply a starting point for the multi-dimensional search. 

### What if I don't know a good starting point?
The textbook answer is that you should always find a good starting point, but real life doesn't give you textbook problems.

Meta.Numerics' answer is that you need to at least tell us the _region_  over which you are willing to search.
Then you can call the FindGlobalMinimum function, which accepts such a search region and then does a very different
sort of searching. Whereas the local FindLocalMinimum function models the behavior of your function near the
current best-guess and then uses the minimum of that model as the next best-guess, FindGlobalMinimum maintains
a collection of pretty-good minima within the search region, then perturbs and hybridizes those minima to try to
improve its collection. This is a good way to get reasonably close to a good _global_ minimum, even in a space that
may have many _local_ minima that could trap the FindLocalMinimum algorithm.
 
When the FindGlobalMinimum is not very good it is precisely locating the minimum. Fortunately, that's exactly what
FindLocalMinimum is good at, so if you need a precise global minimum, why not combine them? Use FindGlobalMinimum
to get close to the global minimum, then use that point as a starting point for FindLocalMinimum.

### How do I adjust termination criteria?

### How do I monitor progress toward the minimum?

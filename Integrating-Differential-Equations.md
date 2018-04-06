### How do I integrate a simple differential equation?
Here is code to numerically integrate the differential equation y' = - x y:
```c#
Func<double, double, double> rhs = (x, y) => - x * y;
OdeResult sln = FunctionMath.IntegrateOde(rhs, 0.0, 1.0, 2.0);
Console.WriteLine($"numeric y({sln.X}) = {sln.Y} required {sln.EvaluationCount} evaluations.");
Console.WriteLine($"analytic y({sln.X}) = {Math.Exp(-MoreMath.Sqr(sln.X) / 2.0)}");
```
It's easy to derive an analytic solution to this equation, so we show the analytic result for comparison.

### How do I integrate coupled differential equations?
Let's solve the Lotka-Volterra equations, which model interdependent populations of predators and prey:
```c#
double A = 0.1;
double B = 0.02;
double C = 0.4;
double D = 0.02;
Func<double, IReadOnlyList<double>, IReadOnlyList<double>> lkRhs = (t, y) => {
    return(new double[] {
        A * y[0] - B * y[0] * y[1], D * y[0] * y[1] - C * y[1]
    });
};
MultiOdeSettings lkSettings = new MultiOdeSettings() {
    Listener = r =>  {Console.WriteLine($"t={r.X} rabbits={r.Y[0]}, foxes={r.Y[1]}"); }
};
MultiFunctionMath.IntegrateOde(lkRhs, 0.0, new double[] {20.0, 10.0}, 50.0, lkSettings);
```
Notice that we are using a listener to print out values at intermediate times.

### What about higher order equations?
The traditional way to handle a higher order differential equation is to convert it to a set of coupled
first order differential equations. Consider the second order wave equation y'' = -y. Define y0 = y and y1 = y'.
The original second order wave equation is then equivalent to the set of coupled first order equations
y0' = y1, y1' = - y0. Here's some code that solves it to find sin(500):
```c#
MultiOdeSettings settings1 = new MultiOdeSettings() { EvaluationBudget = 100000 };
MultiOdeResult result1 = MultiFunctionMath.IntegrateOde(rhs1, 0.0, new double[] { 0.0, 1.0}, 500.0, settings1);
double s1 = MoreMath.Sqr(result1.Y[0]) + MoreMath.Sqr(result1.Y[1]);
Console.WriteLine($"y({result1.X}) = {result1.Y[0]}, (y)^2 + (y')^2 = {s1}, {result1.EvaluationCount} evaluations");
```
Notice that we have computed sin^2 + cos^2, which should always be 1, as a check on our result.

### What if my equation is conservative?
Conservative differential equations are differential equations of the form y'' = f(x, y), where the
right-hand-side does not have any explicit dependence on y'. 

### What about boundary value problems?
There isn't a black-box API for solving boundary-value problems, but you can still use some of the Meta.Numerics
machinery to accomplish the task. Suppose, for example, you are looking for solutions to the standing wave that
satisfies the wave equation y'' = -y and satisfy y(0) = 0 and y(10) = 0. You can use the ODE integration functions
together with the root-finding functions to solve the problem. Just define a function that maps the initial
condition y'(0) to the final value y(10) using the ODE machinery, then use the root-finding machinery to
find the value of y'(0) that makes y(10) = 0. Here's the code:
```

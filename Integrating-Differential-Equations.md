### How do I integrate a differential equation?

### How do I integrate coupled differential equations?

### What's a conservative differential equation?

### How do I get intermediate results?
Use the settings object to attach a listener that will be called for each step the solver takes. Here is code
that reports intermediate results while integrating the wave equation.
```c#
Func<double, double, double> rhs = (x, y) => -y;

OdeEvaluationSettings settings= new OdeEvaluationSettings() {
    Listener = r => {
        Console.WriteLine($"y({r.X}) = {r.Y} after {r.EvaluationCount} evaluations.");
    }
};

OdeResult result = FunctionMath.IntegrateConservativeOde(rhs, 0.0, 0.0, 1.0, x1, settings);            
```

### What about boundary value problems?
There isn't a black-box API for solving boundary-value problems, but you can still use some of the Meta.Numerics
machinery to accomplish the task. Suppose, for example, you are looking for solutions to the standing wave that
satisfies the wave equation y'' = -y and satisfy y(0) = 0 and y(10) = 0. You can use the ODE integration functions
together with the root-finding functions to solve the problem. Just define a function that maps the initial
condition y'(0) to the final value y(10) using the ODE machinery, then use the root-finding machinery to
find the value of y'(0) that makes y(10) = 0. Here's the code:
```

[LU Decomposition](https://en.wikipedia.org/wiki/LU_decomposition) is a tool for solving linear systems. Given a square matrix A, it finds matrices L and U such that A = L U, where L is lower-left triangular and U is upper-right triangular.

With an LU decomposition in hand, it's easy to solve Ax = b; just write it as L(Ux) = b. Use back-substitution to solve Ly = b and then use back-substitution again to solve Ux=y. Solving a linear system in this way is both faster and much more stable than finding A<sup>-1</sup> and then multiplying out A<sup>-1</sup>b. LU decomposition is the fastest known technique for solving a linear system.

For the examples that follow, we will use the matrix initialized by the following code:
```c#
using Meta.Numerics.Matrices;

SquareMatrix A = new SquareMatrix(new double[,] {
    { 1, -2, 3 },
    { 2, -5, 12 },
    { 0, 2, -10 }
});
```
We will also use the PrintMatrix method defined earlier.

### How do I LU Decompose a matrix?
Easy:
```c#
LUDecomposition lud = A.LUDecomposition();
```

### How do I solve Ax = b?
Also easy:
```c#
ColumnVector x = lud.Solve(b);
PrintMatrix("x", x);
```
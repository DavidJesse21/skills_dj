# R Numerical Stability & Performance Guidelines

This reference contains tips and tricks for improving numerical stability and performance in R.
Greater focus on stability than performance.

## General Principles

Numerical computations should be done using vectors, matrices, and arrays.
Lists and data.frames should be avoided or only be used intermediately when the gain in code clarity/simplicity outweighs the performance losses.

## Rules

- Use `log1p(x)` instead of `log(1 + x)`
- Use `expm1(x)` instead of `exp(x) - 1`
- Use base R log functions instead of `log(f(x))`
  - `lbeta(a, b)` instead of `log(beta(a, b))`
  - `lgamma(x)` instead of `log(gamma(x))`
  - `lchoose(n, k)` instead of `log(choose(n, k))`
  - `lfactorial(x)` instead of `log(factorial(x))`
- Use base R special matrix operations
  - `rowSums(x)`, `colSums(x)`, `rowMeans(x)`, `colMeans(x)`
  - `crossprod(x, y)` instead of `t(x) %*% y`
  - `tcrossprod(x, y)` instead of `x %*% t(y)`
- `matrixStats` R package
  - Provides further high-performing `row*()` and `col*()` functions for matrices
  - Use `logSumExp()` instead of `log(sum(exp(lx)))` (`lx = log(x)`)
- Large sparse matrices: Use `Matrix` package

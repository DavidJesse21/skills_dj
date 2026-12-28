# Writing R Code using the `box` Package

The `box` package provides an alternative way to (1) import and use functions from third-party packages and (2) write and use custom functions.
Except for R package development, it must always be used.

## General Principles

- Do not use `library(pkg)` or `pkg::fun()` to load R packages or call functions
  - Exception: Development packages like `renv` or `box` itself
  - Exception: Files merely intended for (additional) dependency tracking (e.g. called `deps.R`)
- Load functions/packages via `box::use()`
  - Prefer loading explicit functions: `box::use(MASS[glm.nb])`
  - Importing a package (potentially creating an alias) is also fine: `box::use(fs)` or `box::use(bt = batchtools)`
  - Importing all functions should be avoided but may be more convenient for major packages, e.g., `box::use(data.table[...])` or `box::use(ggplot2[...])`

## Import Organization

- Always include a line break in `box::use()`, even if only one package/module is imported
- Use separate `box::use()` blocks for importing R package functions and custom `box` modules

```r
options(box.path = "R")

box::use(
  data.table[...],
  ggplot2[...],
  MASS[glm.nb]
)

box::use(
  simfuns/scenarios[make_scenarios] # R/simfuns/scenarios.R
)
```

- Organize imports by their roles and optionally include comments when many modules are imported

```r
box::use(
  # Data wrangling
  data.table[...],
  # Plotting
  ggplot2[...],
  patchwork[wrap_plots],
  # Statistics
  MASS[glm.nb]
)
```

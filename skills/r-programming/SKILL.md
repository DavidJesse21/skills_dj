---
name: r-programming
description: >
  A personal/opinionated skill for (scientific) R programming.
  Use when dealing with any task related to the R programming language.
metadata:
  author: David Jesse
license: MIT
---

# R Programming

Personal conventions and best practices for programming in R.

## Project Management

- Always use git for version control
- R projects
  - Always use `renv` for R package management
  - Always use `box` for importing functions/packages and writing custom modules
- R package development
  - Use of `renv` and `box` is generally not meaningful

## Coding Style

- Mostly follow the [tidyverse style guide](https://style.tidyverse.org/) with some exceptions listed below
- Always use `=` for assignment, never `<-`
- When using the pipe, always use the base R one (`|>`)
- Generally, an explicit `return()` statement should be used in functions
  - Exception for small helper functions that are only a couple of lines long
- Use hanging-indent when writing functions, i.e.
```r
# Good
long_function_name = function(a = "a long argument",
                              b = "another argument",
                              c = "another long argument") {
  # As usual code is indented by two spaces.
}
```
- Do not use extra spaces, i.e.
```r
# Good
list(
  total = a + b + c,
  mean = (a + b + c) / n
)

# Bad
list(
  total = a + b + c,
  mean  = (a + b + c) / n
)
```
- Function names should be meaningful and expressive, but there is also a preference for conciseness

## R Packages Stack

### Core Packages

These packages are used almost day-to-day for any task.

- `Base R`: Use base R functions for simple and low-level tasks whenever sufficient to avoid unnecessary dependencies
  - Example: `lapply()` and related functions work just fine; no need to load external packages like `purrr`
  - Exception: Replacement functions from other core packages like `data.table` (`fifelse()` instead of `ifelse()`)
- `data.table`: Used for efficient data wrangling with concise syntax
- `box`: Used for writing and loading custom R functions and explicit import of third-party packages and functions

### Specialized Packages

These packages are used in more specific contexts.

- `ggplot2`: For data visualization tasks
- `withr`: For temporarily modifying the global state; often used inside functions
  - Common examples: `with_seed(...)` / `local_seed(...)`, `with_options(...)` / `local_options(...)`
- `fs`: For any task related to handling paths, files, and directories
- `batchtools`: For running simulation studies or similar compute-intensive tasks on high-performance computing clusters
- `checkmate`: Function arguments check

### Developer Packages

These packages are used for project/package management and development.

- `renv`: R package dependency management
- `roxygen2`: For function documentation (R packages and `box` modules)
- `tinytest` or `testthat`: Unit testing
  - Preference for `tinytest` because of fewer dependencies but sometimes `testthat` may be more convenient

## Specific Tasks

The table below lists tasks for which additional references are available that should be loaded when dealing with the respective task.
The references do not necessarily contain comprehensive information about the tools used for the task but rather detailed additional information on how to use them for specific problems.

| Task | Load |
| --- | --- |
| Writing R code with `box` | [box](./references/r-box.md) |
| Data wrangling and programming with `data.table` | [data.table](./references/r-data-table.md) |
| Visualization with `ggplot2` | [ggplot2](./references/ggplot2.md) |
| Documenting R code (functions etc.) | [documentation](./references/documentation.md) |
| Implementing numerical calculations | [numerics](./references/r-numerics.md) |

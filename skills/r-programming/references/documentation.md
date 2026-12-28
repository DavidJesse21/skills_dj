# R Code Documentation

Document R objects (functions, classes, data sets, ...) using `roxygen2`.

## General Instructions

When asked to document an R function or other object, include at least the following tags:
- `@title`: One-line description of the function/object;
   No need to use the actual `@title` tag, simply use the first line of the documentation block
- `@param`: Documentation of function arguments
- `@returns`: Documentation of return value
- `@export`: Unless for internal purposes only, always include the export tag

The following tags are optional:
- `@description`: A more detailed description of the function/object; may be skipped for simple functions
- `@details`: If there is a need for further elaboration of the overall function or specific aspects thereof
- `@references`: Potential references to academic papers or other sources relevant for the function/code


## Documentation Standards and Styles

The `@param` and `@returns` tags must follow a certain structure/style.

**`@param`**
```r
#' @param <name> (<type or class>)\cr
#'   <description>
```

**`@returns`**
```r
#' @returns (<type or class>)\cr
#'   <description>
```

- `<name>`: the function argument that is documented
- `<type or class>`: the argument's type or class attribute
  - e.g. `numeric()` for a numeric vector of arbitrary length
  - e.g. `character(1)` for a string
  - e.g. `data.table` for an object of class `data.table`
- `<description>`: verbal description/explanation of the argument ot output


## Example

```r
#' Estimate and format the runtime of a job
#'
#' @description
#' Given a value/estimate of the runtime of a function for a single repetition, 
#' this function estimates the total runtime for `num_jobs` repetitions and outputs 
#' the estimate in a human-readable and interpretable format. 
#'
#' @param secs_per_job (`numeric(1)`)\cr
#'   The (assumed/estimated) runtime for a single job in seconds
#' @param num_jobs (`numeric(1)`)\cr
#'   The number of replications of the job.
#' @param mult (`numeric(1)`)\cr
#'   A number that the runtime will be multiplied with for more conservative estimates.
#' @param parallel (`list()` or `NULL`)\cr
#'   Either `NULL` to estimate the sequential runtime or a named list with the elements:\cr
#'   * `num_cores` (`numeric(1)`): The number of available cores
#'   * `prop` (`numeric(1)`): The proportion of parallelizable jobs
#' 
#' @details
#' For the estimation of the runtime using parallel processes Amdahl's law is used.
#' (https://en.wikipedia.org/wiki/Amdahl%27s_law)
#'   
#' @export
estimate_runtime = function(secs_per_job,
                            num_jobs = 1000L,
                            mult = 1,
                            parallel = NULL) {
  total = secs_per_job * num_jobs * mult
  
  if (is.null(parallel)) {
    hours = floor(total / 3600)
    minutes = floor((total %% 3600) / 60)
    seconds = ceiling(total %% 60)
    fmt = sprintf("%02d:%02d:%02d", hours, minutes, seconds)
    return(fmt)
  } else {
    speedup = 1 / ((1 - parallel$prop) + (parallel$prop / parallel$num_cores))
    total = total / speedup
    hours = floor(total / 3600)
    minutes = floor((total %% 3600) / 60)
    seconds = ceiling(total %% 60)
    fmt = sprintf("%02d:%02d:%02d", hours, minutes, seconds)
    return(fmt)
  }
}
```

## Optional Reference Files

Check the user's request and the object to be documented against the table below.
Only fetch a file if it matches the context:

| Context | Read this file |
| --- | --- |
| Documenting R6 classes | [rd-R6.Rmd](rd-R6.Rmd) |
| Reuse or share documentation between multiple (related) R functions | [reuse.Rmd](reuse.Rmd) |
| Raw Rd syntax needed | [writing_r_extensions.html](writing_r_extensions.html) |
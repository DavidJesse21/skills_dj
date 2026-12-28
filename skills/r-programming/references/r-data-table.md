# Data Wrangling with `data.table`

## By-reference Functions

By default, use "by-reference" functions, i.e., functions that modify the object in-place rather than creating a copy.

- `:=`: Operator for computing new columns
```r
# 1. LHS := RHS form
dt[i, LHS := RHS, by = ...]
dt[i, c("LHS1", "LHS2") := list(RHS1, RHS2), by = ...]

# 2a. Functional form with `:=`
dt[i, `:=`(LHS1 = RHS1,
           LHS2 = RHS2,
           ...), by = ...]
```
- `set(x, i = NULL, j, value)`: Low-overhead loop-able version of `:=`
- `setDT()`: Convert to `data.table` by reference (`data.frame` or `list`)
- `setcolorder()`: Column ordering
- `setorder()`: Row ordering
- `setnafill()`: Fill missing values using constant value, last observation carried forward or next observation carried backward

Deviations from using these functions should be considered when the original object should be retained.
A common example is when working with a function input.
Here, an alternative may also be to create a copy of the original object using `data.table::copy()`.

## Combining, Joining & Splitting

**Combining rows**
- `rbindlist()`: Combines rows of list of `data.table`s
  - Especially useful in combination with `lapply()` returning list of `data.table`s

**Combining columns**
- `cbindlist()`: Combines columns of list of `data.table`s with equal number of rows
- Less commonly used; new columns usually computed on `data.table` directly or added via merging/joining

**Joining/Merging `data.table`s**
- Always use `merge()` (or `mergelist()`) function for joining/merging `data.table`s
  - Always explicitly set `by` or `by.x` and `by.y` argument(s)
- Never use `x[i, on, nomatch]` syntax; find it harder to reason about

**Splitting a `data.table`**
- `split(dt, by)`: Split `data.table` into chunks in a list
  - `by`: Character vector of column names by which to split

## Reshaping

### Wide-to-long

```r
## S3 method for class 'data.table'
melt(data, id.vars, measure.vars,
    variable.name = "variable", value.name = "value",
    ..., na.rm = FALSE, variable.factor = TRUE,
    value.factor = FALSE,
    verbose = getOption("datatable.verbose"))
```

- `id.vars`: "ID" variables, i.e., columns that are retained as row/observation identifiers
- `measure.vars`: Measurement variables, i.e., columns that are converted from wide to long
- `variable.name`: Name of new variable column
- `value.name`: Name of new value column
- `variable.factor` and `value.factor`: Whether to convert these columns to factors

### Long-to-wide

**Formula syntax**

```r
dcast(dt, LHS ~ RHS, value.var = "col", fun.aggregate = ...)
```

- `LHS` (left-hand side): Variables that stay as row identifiers
- `RHS` (right-hand side): Variables whose unique values become new columns
- `value.var`: Column whose values fill the inside of the grid (if omitted, dcast guesses using the last column).

**Example**

```r
box::use(data.table[...])

sales = data.table(
  store = c("A", "A", "B", "B"),
  quarter = c("Q1", "Q2", "Q1", "Q2"),
  revenue = c(100, 150, 200, 250)
)

dcast(sales, store ~ quarter, value.var = "revenue")
# store  Q1  Q2
# 1:     A 100 150
# 2:     B 200 250
```

**Formula Building Blocks**

| Pattern | Behavior | Example |
| :--- | :--- | :--- |
| `a + b ~ c` | Combine `a` and `b` as row IDs; spread `c` into columns. | `store + year ~ quarter` |
| `a ~ b + c` | Keep `a` as row ID; create columns for each `b_c` combination. | `store ~ year + quarter` |
| `... ~ c` | Use all other columns (except `c` and `value.var`) as row IDs. | `... ~ quarter` |
| `. ~ c` | Collapse all rows into a single summary row; requires `fun.aggregate`. | `. ~ quarter, fun.aggregate = sum` |
| `a ~ .` | Aggregate by `a` without spreading into new columns. | `store ~ ., fun.aggregate = sum` |

## Chaining Operations

**Traditional `data.table` chaining**

```r
# "Horitontal" chaining
dt[ ... ][ ... ][ ... ]

# "Vertical" chaining
dt[ ...
   ][ ...
     ][ ...
       ]
```

This is (likely) the most efficient way of doing chained operations.
Use this approach for "small" (concise syntax) operations that fit on one line ("horizontal" chaining).
"Vertical" chaining should be avoided because it is hard to read.

**Pipe operator chaining**

```r
dt[ ... ] |>
  _[ ... ] |>
  _[ ... ]
```

This is likely less efficient than traditional (vertical) chaining but remains easier to read and is thus preferred.

## List Columns

**Creating list columns from scratch**

```r
dt = data.table(
  id = 1:3,
  vals = list(c(1, 2, 3), c(4, 5), c(10, 20, 30, 40))
)
```

**Computing list columns**

- Using `lapply()`: Most useful when computing on one input column

```r
dt = data.table(id = 1:3, a = c(10, 20, 30), b = c(1, 2, 3))
# Generate a sequence 1:a for each row
dt[, seq_a := lapply(a, seq_len)]
```

- Using `Map()`: Most useful when computing on 2+ input columns

```r
dt = data.table(id = 1:3, a = c(10, 20, 30), b = c(1, 2, 3))
# Generate a sequence from 'b' to 'a' for each row
dt[, seq_col := Map(`:`, b, a)]
```

- Many other options for computing list columns available

**Computing _on_ list columns**

- `vapply()` most common approach

```r
dt = data.table(
  id = 1:3,
  vals = list(c(1, 2, 3), c(4, 5), c(10, 20, 30, 40))
)

# Using vapply for scalar numeric summaries
dt[, `:=`(
  mean_val = vapply(vals, mean, numeric(1)),
  max_val = vapply(vals, max, numeric(1))
)]
```

## Other Useful Functions

- `CJ()` (cross join): Fast `data.table` alternative to `expand.grid()`
- `fread()` and `fwrite()`: `data.table` functions for reading from and writing to files (e.g. csv-files)
- `fifelse()`: Faster version of `ifelse()`
- `fcase()`: Extension/nested version of `fifelse()` to handle more than one condition
- `frank()`: Faster version of `rank()`
- `frev()`: Faster version of `rev()`
- `first()` / `last()`: Similar to `head()` and `tail()`
- `%chin%`: Faster version of `%in%` for character vectors
- `%notin%`: Utility for `!(x %in% y)`

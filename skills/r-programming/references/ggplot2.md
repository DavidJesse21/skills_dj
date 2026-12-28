# Visualization with `ggplot2`

This reference contains specialized instructions and information for using `ggplot2` for data visualization.

## Themes

Use the following theme as a starting point.
Only apply this when no theme is explicitly set already or the set theme is bare minimum, e.g., `theme_bw()` and nothing else.

```r
my_theme = theme_bw(base_size = 14) +
  theme(
    axis.title.x = element_text(margin = margin(t = 8, unit = "pt")),
    axis.title.y = element_text(margin = margin(r = 8, unit = "pt")),
    axis.text = element_text(size = 14),
    strip.text = element_text(size = 14),
    legend.text = element_text(size = 14),
    legend.title = element_text(size = 16)
  )
```

Before applying this theme, check if:
- Third-party package themes are used, e.g., `bayesplot`
- A theme is loaded and applied via a custom function, e.g., loaded from a `box` module

## Color Palettes

Color palettes can be "hard-coded" or loaded from other packages or custom `box` modules.

**Discrete Palettes**\
Discrete palettes are used for distinguishing categories.
The default is the Okabe & Ito color palette:

```r
#' Okabe & Ito color palette
#' 
#' @param which (`numeric()` or `character()`)\cr
#'   A vector of integer IDs or of names for subsetting the color palette.
#' @param unname (`logical(1)`)\cr
#'   Whether to unname the resulting vector.
#' 
#' @export
pal_oi = function(which = NULL, unname = TRUE) {
  li_pal_oi = c(
    orange = "#E69F00",
    light_blue = "#56B4E9",
    green = "#009E73",
    yellow = "#F0E442",
    blue = "#0072B2",
    red = "#D55E00",
    purple = "#CC79A7",
    grey = "#999999",
    black = "#000000",
    dark_yellow = "#F5C710"
  )
  
  out = if (is.null(which)) li_pal_oi else li_pal_oi[which]
  out = if (unname) unname(out) else out
  
  return(out)
}
```

Prefer to skip yellow.
Only use other/additional colors if there are more categories.

**Continuous Palettes**\
There is no strict preference for continuous color palettes.
An alternative option can also be to use the `alpha` aesthetic in combination with `scale_alpha()` and a fixed color value.

## Facetting

Functions `facet_wrap()` and `facet_grid()` can be used for facetting, i.e., creating smaller subplots in different panels split by categories.
`facet_wrap()` is usually used when facetting by a single variable.
`facet_grid()` is used when facetting by more than one (usually two) variables and each variable should get its own "dimension" (row or column).
Follow these simple rules:

- `facet_wrap()`: Always set `nrow` or `ncol` argument explicitly for controlling the layout
- Facetting variable(s) should be converted to `factor`s with explicit `levels` to control order of facets; may be ignored for truly numerical variables
  - Can also be done "on the fly" within the ggplot call, i.e., no need to alter the data.frame before

**Facet labels**\
Facet labels can be customized via the `labeller` argument. Example:
```r
# ...
  facet_grid(
    rows = vars(mean_fun),
    cols = vars(n_hist),
    labeller = labeller(
      mean_fun = as_labeller(c(lin = "Linear", linlog = "Linear-Log", quad = "Quadratic")),
      n_hist = as_labeller(
        \(x) paste0("N[hist] == ", x),
        default = label_parsed
      )
    )
  ) +
# ...
```
- Options
  - (1) Named character vector: used as a lookup table
  - (2) Function that takes and returns a character vector
- R math syntax can be used but requires to set `default = label_parsed` in `as_labeller()`

**Additional plot elements**\
One may wish to add additional elements to the plot like reference lines or text segments that should be specific to each facet.
It is then important to supply this information as a data.frame and explicitly specify the aesthetics in the geom. Example:

```r
# ...
  # Reference lines for nominal level and power for two-sample t-test
  geom_hline(
    aes(yintercept = yintercept),
    data = data.table(
      b_trt = c(0, 0, 3.5, 4.5),
      yintercept = c(0.018, 0.032, 0.4, 0.6)
    ),
    linetype = "dashed",
    alpha = 0.5
  ) +
# ...
```

If one facet should be excluded, supply `NA` values:

```r
# ...
  # Reference lines for nominal level and power for two-sample t-test
  geom_hline(
    aes(yintercept = yintercept),
    data = data.table(
      b_trt = c(0, 0, 3.5, NA_real_),
      yintercept = c(0.018, 0.032, 0.4, NA_real_)
    ),
    linetype = "dashed",
    alpha = 0.5
  ) +
# ...
```

## Axes 

Always customize axes (including titles) via `scale_x_` / `scale_y_` functions.
Some common actions:

- Set axis title via `name` argument
- Explicitly set `breaks` arument
- Customize `labels`; e.g., using `scales::label_percent(suffix = NULL)` for percentages
- Set `expand` argument for controlling within-plot whitespace padding
  - E.g., `expand = c(0, 0)` removes any padding


## Legends

Main handling of legends is done via `scale_` functions, e.g., `scale_color_discrete()` or `scale_fill_discrete()` (depending on which aesthetics are used).
The following three arguments are usually set within these functions:

- `name`: Legend title
- `labels`: Legend labels
- `palette`: Colors (see section "Color Palettes")

When using multiple aesthetics (e.g. `color` and `fill`) make sure the inputs match.
Additional customization is usually done via the `theme()` function and arguments starting with `legend`. Example:

```r
# ...
  theme(
    legend.position = "inside",
    legend.position.inside = c(1, 1),
    legend.justification = c(1.15, 1.15),
    legend.background = element_rect(fill = alpha("white", 0.0), colour = NA),
    legend.key.spacing.y = unit(5, "pt")
  )
```

To further modify the legend, one can use `guides()` and `guide_legend()` functions.
Most commonly, the argument `override.aes` is used to overwrite/customize the appearance of legend symbols. Example:

```r
# ...
  guides(
    color = guide_legend(override.aes = list(size = 3.5))
  )
```

**Excluding geoms from the legend**\
When one geom should be excluded from the legend, simply set `show.legend = FALSE` within this geom.
A common example is a geom to visualize uncertainty.

## Additional Packages

- `scales`: Useful functions for customizing axes labels and breaks
- `patchwork`: Combine multiple ggplots
  - Main function: `wrap_plots()`
- `bayesplot`: Plotting posterior draws (Analysis, diagnostics, etc.)

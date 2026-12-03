# Display a flextable on the current graphics device

Draws the flextable as a grob so that it is shown the same way as
plots - in the plot window, and as a figure in knitr/rmarkdown
documents. This also works when called inside loops or nested functions,
where auto-printing does not happen.

## Usage

``` r
showFlextable(ft)
```

## Arguments

- ft:

  A flextable object.

## Value

`NULL`, invisibly.

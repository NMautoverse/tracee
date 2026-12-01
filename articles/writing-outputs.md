# Writing Outputs with ggwrite, ftwrite, and lwrite

## Learning objectives

By the end of this vignette you will be able to:

- Use
  [`ggwrite()`](https://nmautoverse.github.io/tracee/reference/ggwrite.md)
  to save `ggplot` objects (single plots or lists of plots) to PNG
  and/or PDF files.
- Use
  [`ftwrite()`](https://nmautoverse.github.io/tracee/reference/ftwrite.md)
  to save `flextable` objects to PNG, HTML, DOCX, PPTX, or RDS files.
- Use
  [`lwrite()`](https://nmautoverse.github.io/tracee/reference/lwrite.md)
  to save a *list of mixed objects* (plots, tables, etc.) in one call,
  dispatching each element to the appropriate writer function.
- Add a **stamp** to plots and tables showing which script produced
  them, when, and for which model - and customize its content and look.
- Control output behavior globally using a flag variable
  (e.g. `writeOutput`), so the same script can be used interactively
  (viewing results on screen) and in batch mode (saving all outputs to
  disk).
- Organize output files using `path.format`/`subdir`, so outputs are
  written into a structured directory tree rather than a single flat
  folder.

``` r

library(tracee)
library(ggplot2)
library(flextable)

## Flip this to TRUE to actually write files to disk when running this
## vignette interactively.
writeOutput <- FALSE

## Arguments used throughout this vignette to "stamp" outputs - see the
## Stamping section below.
script <- "writing-outputs.Rmd"
time   <- "2024-01-15 10:00"
model  <- "run001"

## All files written by this vignette go into the "output" folder.

data(ChickWeight)
p1 <- ggplot(ChickWeight, aes(Time, weight, group = Chick, colour = factor(Diet))) +
  geom_line() +
  labs(colour = "Diet")
p2 <- ggplot(ChickWeight, aes(Time, weight)) +
  geom_point(alpha = 0.3)

ft1 <- flextable(head(ChickWeight, 10))
ft2 <- flextable(as.data.frame(ChickWeight[1:2, 1:2]))
```

## 1. `ggwrite()`: saving (and viewing) plots

[`ggwrite()`](https://nmautoverse.github.io/tracee/reference/ggwrite.md)
writes a single plot, or a list of plots, to one or more files. If
`save = FALSE` the plot is only displayed (useful during interactive
development); if `save = TRUE`, it is written to disk. Throughout this
vignette, `save` is controlled by the `writeOutput` flag. Shown outputs
are stamped exactly as when they are saved, so what you see is what is
written. Passing `script` (see section 4) adds the stamp.

``` r

ggwrite(p1, script = script, file = "output/chickweight_lines1.png", save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ggwrite-single-1.png)

### Multiple formats and canvas sizes at once

``` r

## Two file formats from one call
ggwrite(p1, script = script, file = "output/chickweight_lines4.png",
        formats = c("png", "pdf"), save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ggwrite-formats-canvas-1.png)

``` r


## Two canvas sizes from one call -> chickweight_lines5_small.png, chickweight_lines5_large.png
ggwrite(p1, script = script, file = "output/chickweight_lines5.png",
        canvas = list(small = "standard", large = "wide"),
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ggwrite-formats-canvas-2.png)

### Lists of plots

A named list of plots can be written either as separate files (one per
element) or combined into a single multi-page PDF.

``` r

plots <- list(lines = p1, points = p2)

## Separate files: chickweight_lines.png, chickweight_points.png
ggwrite(plots, script = script, file = "output/chickweight.png", use.names = TRUE, save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ggwrite-list-1.png)![Example
plot of ChickWeight data saved with tracee, with a stamp showing output
file, script and time
underneath.](writing-outputs_files/figure-html/ggwrite-list-2.png)

``` r


## Single multi-page PDF: chickweight.pdf (2 pages)
ggwrite(plots, script = script, file = "output/chickweight.pdf", onefile = TRUE, save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ggwrite-list-3.png)![Example
plot of ChickWeight data saved with tracee, with a stamp showing output
file, script and time
underneath.](writing-outputs_files/figure-html/ggwrite-list-4.png)

## 2. `ftwrite()`: saving flextable objects

[`ftwrite()`](https://nmautoverse.github.io/tracee/reference/ftwrite.md)
writes `flextable` tables to common document/image formats: `png`,
`html`, `docx`, `pptx`, or `rds`. Like
[`ggwrite()`](https://nmautoverse.github.io/tracee/reference/ggwrite.md),
it accepts a single `flextable` object or a named list of them.

``` r

## Format inferred from the file extension
ftwrite(ft1, script = script, file = "output/chickweight_table.docx", save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ftwrite-single-1.png)

``` r


## Multiple formats
ftwrite(ft1, script = script, file = "output/chickweight_table_2.docx",
        formats = c("docx", "html"), save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ftwrite-single-2.png)

``` r


## A list of tables -> chickweight_tables_3_raw.docx, chickweight_tables_3_summary.docx
ftables <- list(raw = ft1, summary = ft2)
ftwrite(ftables, script = script, file = "output/chickweight_tables_3.docx", save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/ftwrite-single-3.png)![Example
plot of ChickWeight data saved with tracee, with a stamp showing output
file, script and time
underneath.](writing-outputs_files/figure-html/ftwrite-single-4.png)

Note: writing to `png` requires a working headless-browser backend
(`webshot2`/`chromote`). If that is not available in your environment,
prefer `html` or `docx` output, which rely only on pure-R packages.

## 3. `lwrite()`: writing a list of mixed objects in one call

Often an analysis produces a *mixture* of outputs - some plots, some
tables - that you want to save together.
[`lwrite()`](https://nmautoverse.github.io/tracee/reference/lwrite.md)
takes a named list and dispatches each element to the appropriate writer
([`ggwrite()`](https://nmautoverse.github.io/tracee/reference/ggwrite.md)
for plots,
[`ftwrite()`](https://nmautoverse.github.io/tracee/reference/ftwrite.md)
for `flextable` objects, and so on), using the list names to generate
file names.

``` r

outputs <- list(
  weight_trajectories = p1,
  weight_by_time      = p2,
  summary_table       = ft2
)

lwrite(outputs,
       script = script, time = time, model = model,
       dir = "output", save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/lwrite-example-1.png)![Example
plot of ChickWeight data saved with tracee, with a stamp showing output
file, script and time
underneath.](writing-outputs_files/figure-html/lwrite-example-2.png)![Example
plot of ChickWeight data saved with tracee, with a stamp showing output
file, script and time
underneath.](writing-outputs_files/figure-html/lwrite-example-3.png)

This is particularly useful at the end of an analysis script: collect
every plot and table you want to export into a single named list, then
call
[`lwrite()`](https://nmautoverse.github.io/tracee/reference/lwrite.md)
once instead of calling
[`ggwrite()`](https://nmautoverse.github.io/tracee/reference/ggwrite.md)/[`ftwrite()`](https://nmautoverse.github.io/tracee/reference/ftwrite.md)
separately for each object.

## 4. Stamping

A stamp is a short text added to a plot or table that shows where it
came from: the output file, the script, the model, and the time it was
created. Anyone looking at a saved figure or table can immediately trace
it back to the code that produced it.

Stamping works the same way for plots and tables, and with
[`ggwrite()`](https://nmautoverse.github.io/tracee/reference/ggwrite.md),
[`ftwrite()`](https://nmautoverse.github.io/tracee/reference/ftwrite.md),
[`lwrite()`](https://nmautoverse.github.io/tracee/reference/lwrite.md),
and
[`writer()`](https://nmautoverse.github.io/tracee/reference/writer.md).
The only difference is the styling (section 4.3), because plots and
tables are drawn differently.

### 4.1 What goes into the stamp: `script`, `time`, `model`, and `file`

- `script`: the script that generated the output. A stamp is added when
  `script` (or `model`) is provided.
- `time`: a timestamp. If omitted while `script` is supplied, the
  current time is used; pass `time = ""` to leave it out.
- `model`: a model name or identifier. It is included in the stamp and
  can also be used in `path.format` to organize output directories
  (section 5).
- The output file path is included automatically.

``` r

ggwrite(p1, script = script, file = "output/chickweight_lines2.png",
        canvas = "wide", save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-basic-1.png)

``` r


ggwrite(p1, script = script, time = time, model = model,
        file = "output/chickweight_lines3.png", save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-basic-2.png)

``` r


ftwrite(ft1, script = script, time = time, model = model,
        file = "output/chickweight_table_1.docx", save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-basic-3.png)

### 4.2 Customizing the content: `stamp.format` and `stamp.funs`

The content of the stamp is controlled by two arguments, which work the
same for plots and tables:

- `stamp.format`: a template with the placeholders `%file`, `%script`,
  `%model`, and `%time`, using `"\n"` for line breaks. The default is
  `"%file\n%script\n%model\n%time"`, i.e. one line per component.
  Components that are not provided (e.g. no `model`) are left out.
- `stamp.funs`: a named list of functions (elements `file`, `script`,
  `model`, `time`) used to format each value before it is inserted into
  `stamp.format`. By default, values are labelled (`"Output: ..."`,
  `"Script: ..."`, `"Model: ..."`, `"Time: ..."`). Only the elements you
  supply are replaced; the others keep their defaults.

``` r

## Show the script path without the "Script:" label
ggwrite(p1, file = "output/res/chickweight_lines6.png", script = "scripts/myscript.R",
        stamp.funs = list(script = identity),
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-content-1.png)

``` r


## Use a custom label for the script
ggwrite(p1, file = "output/res/chickweight_lines7.png", script = "scripts/myscript.R",
        stamp.funs = list(script = function(x) sprintf("Generated by: %s", x)),
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-content-2.png)

``` r


## Put script and output file on one line, without labels
ggwrite(p1, file = "output/res/chickweight_lines8.png", script = "scripts/myscript.R",
        stamp.funs = list(script = identity, file = identity),
        stamp.format = "%script  ---  %file",
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-content-3.png)

``` r


## The same arguments work for tables
ftwrite(ft1, file = "output/res/chickweight_table_5.docx", script = "scripts/myscript.R",
        stamp.funs = list(script = identity, file = identity),
        stamp.format = "%script  ---  %file",
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-content-4.png)

To use the same stamp everywhere in a script, define the arguments once
and reuse them, e.g. `my.funs <- list(file = basename)` and pass
`stamp.funs = my.funs` to every call.

### 4.3 Styling the stamp: `stamp.gg.style` and `stamp.ft.style`

Plots and tables are drawn differently, so they have separate styling
arguments. Both are lists, and only the elements you supply replace the
defaults.

**Plots: `stamp.gg.style`.** The stamp is drawn in a small panel
underneath the plot. Elements:

- `position`: where the stamp is placed - `"left"`, `"center"`,
  `"right"` (default) or a number between 0 (left) and 1 (right).
- `hjust`: justification of the lines within the stamp; 0 (default) is
  left-justified, 1 is right-justified.
- `size` (default 6), `colour` (default `"#666666"`), and other
  arguments of
  [`ggplot2::element_text()`](https://ggplot2.tidyverse.org/reference/element.html)
  such as `family`, `face`, and `lineheight`.

``` r

## Stamp in the bottom-left corner, larger and darker
ggwrite(p1, script = script, time = time, model = model,
        file = "output/chickweight_lines9.png",
        stamp.gg.style = list(position = "left", size = 8, colour = "black"),
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-gg-style-1.png)

``` r


## Stamp on the right, with right-justified lines
ggwrite(p1, script = script, time = time, model = model,
        file = "output/chickweight_lines10.png",
        stamp.gg.style = list(position = "right", hjust = 1),
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-gg-style-2.png)

**Tables: `stamp.ft.style`.** The stamp is added as footer lines of the
flextable. Elements:

- `align`: `"left"`, `"center"`, or `"right"` (default).
- `size`: font size (default 4).
- `color`: text colour (default `"#666666"`).
- `bg`: background colour (default `"#ffffff"`).
- `space`: line spacing (default 1).

``` r

ftwrite(ft1, script = script, time = time, model = model,
        file = "output/chickweight_table_6.docx",
        stamp.ft.style = list(align = "left", size = 6, color = "black"),
        save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-ft-style-1.png)

**Mixed lists.**
[`lwrite()`](https://nmautoverse.github.io/tracee/reference/lwrite.md)
and
[`writer()`](https://nmautoverse.github.io/tracee/reference/writer.md)
accept both arguments at once and pass each to the right writer, so
plots and tables in one list can be styled independently:

``` r

lwrite(outputs,
       script = script, time = time, model = model,
       dir = "output/styled",
       stamp.funs = list(file = basename),
       stamp.gg.style = list(position = "left"),
       stamp.ft.style = list(align = "left"),
       save = writeOutput)
```

![Example plot of ChickWeight data saved with tracee, with a stamp
showing output file, script and time
underneath.](writing-outputs_files/figure-html/stamp-lwrite-style-1.png)![Example
plot of ChickWeight data saved with tracee, with a stamp showing output
file, script and time
underneath.](writing-outputs_files/figure-html/stamp-lwrite-style-2.png)![Example
plot of ChickWeight data saved with tracee, with a stamp showing output
file, script and time
underneath.](writing-outputs_files/figure-html/stamp-lwrite-style-3.png)

## 5. Controlling output location

[`ggwrite()`](https://nmautoverse.github.io/tracee/reference/ggwrite.md),
[`ftwrite()`](https://nmautoverse.github.io/tracee/reference/ftwrite.md),
[`writer()`](https://nmautoverse.github.io/tracee/reference/writer.md),
and
[`lwrite()`](https://nmautoverse.github.io/tracee/reference/lwrite.md)
accept `path.format` (and `subdir`). These let you organize outputs into
a structured directory tree (e.g. grouped by model or script) rather
than a single flat folder. A path format is a template using the
placeholders `%model`, `%script` and `%name`, where `/` separates
directory levels. See
[`?pathFormat`](https://nmautoverse.github.io/tracee/reference/pathFormat.md)
for details and for how to supply a custom path function.

``` r

ggwrite(p1, file = "output/chickweight_lines_06.png",
        script = script, time = time, model = model,
        subdir = "exploratory",
        path.format = "%model-%name", save = writeOutput)

lwrite(outputs, dir = "output",
       script = script, time = time, model = model,
       path.format = "%model/%model-%name")
```

## Summary

| Function | Object type(s) | Formats |
|----|----|----|
| `ggwrite` | `ggplot`, `gtable`, list thereof | `png`, `pdf` |
| `ftwrite` | `flextable`, list thereof | `png`, `html`, `docx`, `pptx`, `rds` |
| `lwrite` | Named list of mixed objects | Dispatches to `ggwrite`/`ftwrite` |

| Stamp argument            | Applies to | Controls                          |
|---------------------------|------------|-----------------------------------|
| `script`, `time`, `model` | all        | What is traced                    |
| `stamp.format`            | all        | Layout of the stamp text          |
| `stamp.funs`              | all        | Formatting of each component      |
| `stamp.gg.style`          | plots      | Position, justification, font     |
| `stamp.ft.style`          | tables     | Alignment, font, colours, spacing |

Using a single `writeOutput` flag (or similar) to control the
`save`/`show` arguments across all functions lets you switch seamlessly
between interactive exploration and reproducible batch output
generation.

# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value                     | Flag when        |
|:-------------------------|:--------------------------|:-----------------|
| Source files             | 19                        |                  |
| Source lines of code     | 1395                      |                  |
| Comment %                | 34                        | \< 15            |
| Test:Code                | 0.4                       | \< 0.5           |
| Untested functions       | 7/17                      | \> 30%           |
| Complexity per 100 SLOC  | 6.2                       |                  |
| Top 20% complexity share | 53%                       |                  |
| Most complex file        | `get_stock_prices.R` (16) | complexity \> 60 |
| Files over 300 SLOC      | 1                         | \> 0             |
| DRYness                  | 0.71                      | \< 0.6           |

Flags: thin tests; untested functions; split large files.

## Most complex files

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File                    | Code | Comments | Complexity | DRYness |
|:------------------------|-----:|---------:|-----------:|--------:|
| get_stock_prices.R      |   62 |       27 |         16 |    0.79 |
| ModOutputs.R            |  488 |       44 |         14 |    0.54 |
| mod_hoverinfo.R         |   48 |       40 |          9 |    0.87 |
| ModDownload.R           |  130 |       26 |          7 |    0.79 |
| .get_demo_prices.R      |   30 |       12 |          7 |    0.88 |
| get_stock_returns.R     |   24 |       10 |          7 |    0.74 |
| mod_tooltip.R           |   93 |       91 |          6 |    0.78 |
| summarise_performance.R |   25 |       12 |          6 |    0.80 |
| app_ui.R                |  203 |       19 |          5 |    0.65 |
| compute_rolling_vol.R   |   24 |       11 |          5 |    0.79 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `stocktipr6_reactable_theme`
- `launch`
- `stocktipr6_theme`
- `app_server`
- `get_stock_prices`
- `app_ui`
- `.get_demo_prices`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with `testServer()` under a different name. Use
`covr::package_coverage()` to measure line coverage.

The [Tests](https://mjfrigaard.github.io/stocktipr6/articles/tests.md)
article describes what the test suite covers.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.

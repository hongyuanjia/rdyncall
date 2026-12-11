# AGENTS.md

## Generated Package Files (`NAMESPACE` and `man/*.Rd`)

- Update exports, imports, and documentation through roxygen2 comments
  in `R/`, then run `devtools::document()` to regenerate `NAMESPACE` and
  `man/*.Rd` (never hand-edit generated files).

## Compiled Test Fixtures

- Copy C fixture sources under `inst/tinytest/` into a
  [`tempdir()`](https://rdrr.io/r/base/tempfile.html) subdirectory
  before invoking `R CMD SHLIB`, so installed package directories remain
  read-only.

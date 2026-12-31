# Changelog

## scoredec 0.1.4

### Major changes

- Set `loops = "twice"` where needed. Thanks to Szabolcs Horvát
  ([@szhorvat](https://github.com/szhorvat)) for the suggestion.

## scoredec 0.1.3

### Major changes

- Update `s_coreness` code and tests for complying with the upcoming
  `igraph` 3.0.0 version
  ([\#1](https://github.com/cadam00/scoredec/issues/1)). Thanks to David
  Schoch ([@schochastics](https://github.com/schochastics)) for the
  suggestion and speeding up `as_adjacency_matrix(sparse = FALSE)`
  ([igraph/rigraph#3254](https://github.com/igraph/rigraph/pull/3254)).
  Now some helper `Rcpp` functions are removed and so the compiling is a
  little faster as well.

### Minor changes

- Update text and references in Introduction.Rmd, s_coreness.Rd, and
  README.md.

## scoredec 0.1.2

CRAN release: 2024-11-20

### Minor changes

- Update DESCRIPTION.

## scoredec 0.1.1

CRAN release: 2024-10-20

### Minor changes

- Update README.md and Introduction.Rmd.

- Update s_coreness.Rd example comments.

## scoredec 0.1.0

CRAN release: 2024-09-19

### Major changes

- Initial package version.

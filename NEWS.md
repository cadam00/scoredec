# scoredec 0.1.4

## Major changes

- Set `loops = "twice"` where needed. Thanks to Szabolcs Horvát (\@szhorvat) for
the suggestion.

# scoredec 0.1.3

## Major changes

- Update `s_coreness` code and tests for complying with the upcoming `igraph`
3.0.0 version (#1). Thanks to David Schoch (\@schochastics) for the suggestion 
and speeding up `as_adjacency_matrix(sparse = FALSE)`
([igraph/rigraph#3254](https://github.com/igraph/rigraph/pull/3254)). Now some
helper `Rcpp` functions are removed and so the compiling is a little faster as
well.

## Minor changes

- Update text and references in  Introduction.Rmd, s_coreness.Rd, and README.md.

# scoredec 0.1.2

## Minor changes

- Update DESCRIPTION.

# scoredec 0.1.1

## Minor changes

- Update README.md and Introduction.Rmd.

- Update s_coreness.Rd example comments.

# scoredec 0.1.0

## Major changes

- Initial package version.
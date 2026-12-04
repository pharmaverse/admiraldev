# admiraldev <img src="man/figures/logo.png" align="right" alt="" width="120" />

Utility Functions and Development Tools for the {admiral} Package Family

*Explore all the other packages in the [{admiral}
ecosystem](https://pharmaverse.org/e2eclinical/adam/) to learn more
about ADaM programming in R.*

<!-- badges: start -->

[![CRAN
status](https://www.r-pkg.org/badges/version/admiraldev)](https://CRAN.R-project.org/package=admiraldev)
[![Test
Coverage](https://raw.githubusercontent.com/pharmaverse/admiraldev/badges/main/test-coverage.svg)](https://github.com/pharmaverse/admiraldev/actions/workflows/common.yml)

<!-- badges: end -->

## Purpose

Functions, tools and documentation for developing core `{admiral}` and
extension package functions. Most functions in `{admiraldev}` are around
testing inputs going into functions. There are also additional quality
of life functions to assist developers of `{admiral}` or
`{admiral}` extension packages, functions to help with rendering
documentation, Developer Guides on developing function and using GitHub,
GitHub Actions.

**NOTE:** This package is not intended for standalone use but rather as
a central dependency for `{admiral}` and its extension packages

## Installation

The package is available from CRAN and can be installed by running
`install.packages("admiraldev")`.

To install the latest development version of the package directly from
GitHub use the following code:

    if (!requireNamespace("remotes", quietly = TRUE)) {
      install.packages("remotes")
    }

    remotes::install_github("pharmaverse/admiraldev")

## Release Schedule

`{admiraldev}` is to be released to CRAN at the same time as an official
release of `{admiral}`. You can find the release schedule for
`{admiral}` packages
[here](https://pharmaverse.github.io/admiral/#release-schedule).

## Acknowledgments

Along with the authors, thanks to the following people for their
sustained contributions to the core development team:

Ross Farrugia, Sadchla Mascary, Thomas Neitmann, Eric Simms, Daniel Sjoberg,
Stefan Thoma, Kangjie Zhang, and Zelos Zhu.


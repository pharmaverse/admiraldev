# admiraldev (development version)

## New Features

## Updates of Existing Functions

- The `rdx_roclet()` was updated such that the unicode character "Heavy
  Multiplication X" is replaced with "x" in the output of `@code` examples.
  (#591)

## Breaking Changes

## Documentation

## Various

<details>
<summary>Developer Notes</summary>


</details>

# admiraldev 1.6.1

## Updates of Existing Functions

- The `rdx_roclet()` was updated such that the unicode characters "Box Drawings
  Light Horizontal" and "Heavy Check Mark" are replaced with "-" and "v"
  respectively in the output of `@code` examples. (#591)

# admiraldev 1.6.0

## New Features

- New `roxygen_float_comparison()` added for writing roxygen docs to provide standardized 
text about comparing floating point numbers in conditions. (#578)

## Updates of Existing Functions

- The error message of `assert_vars()` now includes a hint to use `chr2vars()`
if a character vector is passed. (#581)

- `rdx_roclet()` now escapes backslashes in the output of `@code` examples. This
prevents Rd code in the output (e.g., `\alias{}`) from being picked up as Rd
markup, which caused "Aliases documented in multiple Rd files" warnings. (#583)

- `capture_output()` now appends a trailing new line to outputs if it is not present. (#586)

## Breaking Changes

- The following functions are entering the next phase of the [deprecation 
process](https://pharmaverse.github.io/admiraldev/articles/programming_strategy.html#deprecation): (#574)

    **Phase 1 (message)**

    - `expr_c()` - Please use `c()` instead.
    
    **Phase 2 (warning)**
    
    No functions or arguments in this Phase.
    
    **Phase 3 (error)**

    No functions or arguments in this Phase.
    
    **Phase 4 (removed)**

    No functions or arguments in this Phase.

## Documentation

- The "Unit Test Guidance" vignette was updated to include a section about how to
properly test errors and warnings using `testthat::expect_snapshot()` or the
`class` argument of `testthat::expect_error()`/`testthat::expect_warning()`. (#479)

- The `{admiral}` manifesto was moved from the `{admiral}` package README to
`{admiraldev}`. It is accessible through the "Developer Guides" section of the
navigation bar. (#575)

## Various

<details>
<summary>Developer Notes</summary>

- Updated to `{roxygen2}` 8.1.2. (#588)

</details>

# admiraldev 1.5.0

## New Features

- Moved over roxygen helper functions from `{admiral}` to `{admiraldev}`. (#517)

## Updates of Existing Functions

- `is_valid_dtc()` was enhanced with the argument `check_dtc` to allow users
to check whether the input date/datetime is a real date/datetime. (#505)

- `capture_message()` was updated to strip off all control sequences from the
 message. (#543)
 
- `assert_list_of()` and `assert_vars()` were updated with a clearer message to users on how to fix
  a string versus symbol issue, e.g "If a variable was provided as a string, 
  please provide it as a symbol, e.g. use `exprs(AVISIT)` instead of 
  `exprs("AVISIT")`". (#538)

## Documentation

- Updated links in documentation for AI coding `AGENTS.md` files. (#552)

- Updated vignettes for AI coding `AGENTS.md` files. (#545)

- The website navigation bar has been updated to: (#539)
  - Add a night mode option. This can be be toggled using the sun/moon icon in the top right corner of the navigation bar. 
  - Add a link to the "Get Started" vignette for developers.
  - Add icon links to report a bug and join the pharmaverse Slack.
  - Add tooltips for each of the icons.
  - Increase the maximum height of the drop-down menus to ensure all items are visible without scrolling.

- Added a brief section on using AI in the programming strategy. (#547)

- Updated the function name prefixes in the programming strategy. (#472)

- Aligned the definition of "Experimental functions" in the programming strategy with the definition 
in the [admiral reference page](https://pharmaverse.github.io/admiral/cran-release/reference/#experimental). (#561)

## Various

- Updated existing assertion unit tests. (#550)

<details>
<summary>Developer Notes</summary>

- Updated to `{roxygen2}` 8.0.0. (#557)

</details>

# admiraldev 1.4.1

* Maintainer switched from Ben Straub to Edoardo Mancini.

# admiraldev 1.4.0

## New Features

- Added custom `{admiral}` linter configuration function `admiral_linters()` under `inst/lintr/linters.R` to enable consistent 
lint programming standards across the `{admiral}` family of packages. New configurations include, for instance, enforcing the use 
of `cli::cli_abort()` over `stop()` and enforcing the use of `cli::cli_warn()` over `warning()`. (#506)

## Updates of Existing Functions

- The `rdx_roclet()` was updated such that it no longer fails if the
documentation contains an R6 class. (#512)

- `assert_data_frame()` was enhanced with the addition of a new argument `check_is_rowwise` which checks whether the input dataset is rowwise.
This is set as `TRUE` by default, so may constitute a breaking change if rowwise datasets were being passed to `assert_data_frame()`. (#475)

## Breaking Changes

- Removed custom join functions (`anti_join()`, `inner_join()`, `left_join()`) from `{admiraldev}`. 
These functions were originally created to suppress warnings about different attributes on LHS and RHS of joins. 
With `{dplyr}` >= 1.1.1, this warning is no longer issued, making these wrapper functions redundant. 
Users should now use the standard `{dplyr}` join functions directly. The minimum required version of `{dplyr}` 
has been updated from 1.0.5 to 1.1.1. (#530)

- The following function arguments are entering the next phase of the [deprecation process](https://pharmaverse.github.io/admiraldev/articles/programming_strategy.html#deprecation): (#2487) (#2595)

    **Phase 1 (message)**
    
    - `%or%` - Please get in touch if you are using this function!
    - `valid_time_units()` - Please get in touch if you are using this function!
  
    **Phase 2 (warning)**
    
    No functions or arguments in this Phase.
    
    **Phase 3 (error)**
    
    - `arg_name()` - Use `rlang::caller_arg()` instead
    - `enumerate()` - Use `cli` functionality instead, e.g., `cli::cli_abort('{.val {letters[1:3]}}')`
    - `what_is_it()` - Use `cli` functionality instead, e.g., `cli::cli_abort('{.obj_type_friendly {letters}}')`
    - `friendly_type_of()` - Use `cli` functionality instead, e.g., `cli::cli_abort('{.obj_type_friendly {letters}}')`
    
    **Phase 4 (removed)**

    No functions or arguments in this Phase.

## Documentation

- Added the "Ask AI" widget to the the bottom right of each page. It enables users to ask questions about `{admiraldev}` and the
rest of the `{admiral}` ecosystem and receive answers from an LLM. It is trained on the documentation of all `{admiral}` packages
and provided by [kapa.ai](https://docs.kapa.ai/kapa-for-open-source). (#120)

- Added a new "Writing Custom Examples" vignette containing directives on how to build the "Examples" sections
for functions which use the custom `rdx_roclet()`. (#503)

- The "Release Strategy" vignette was updated to remove inconsistencies in the "Hot Fix Release section", 
and to improve its formatting. (#365)

- Added a note to the "Writing Vignettes" vignette to encourage users to include the 
full title of all linked resources to ensure that resources can be found if links
become defunct or broken. (#463)

- Removed use of CODEOWNERS and discussion in Pull Request Guidance (#486)

## Various

- Added various unit tests to improve the test coverage of `{admiraldev}`. (#524)

# admiraldev 1.3.1

- Replace unicode characters in .Rd files. (#499)

# admiraldev 1.3.0

## New Features

- The `rdx_roclet()` extends the standard `{roxygen2}` roclet by the `@permitted`
and `@default` tags to specify the permitted and default values and the
`@caption`, `@info`, and `@code` tags for examples with a caption and a
description. (#484)

- `replace_symbol_in_expr()` and `add_suffix_to_vars()` no longer fail if the
expression contains `NA`. (#490)

## Updates of Existing Functions

## Breaking Changes

- The following function arguments are entering the next phase of the [deprecation process](https://pharmaverse.github.io/admiraldev/articles/programming_strategy.html#deprecation): (#2487) (#2595)

    **Phase 1 (message)**
  
    **Phase 2 (warning)**
    
    **Phase 3 (error)**
    
    **Phase 4 (removed)**

## Documentation

## Various

# admiraldev 1.2.0

## New Features

- New Function `deprecate_inform()` is a wrapper around 
  `lifecycle::deprecate_soft()` to allow for more control over messaging. (#466)

## Updates of Existing Functions

- Objects passed to `assert_list_element()` via the `...` argument can now be
used in the glue expression specified for the `message_text` argument. (#469)

- The `required_unit` argument of `assert_unit()` has been enhanced. It is now
possible to specify more than one unit or not specify it at all. In the latter
case only the uniqueness of the unit is checked. (#468)

- The `assert_numeric_vector()` function gained an optional `length` argument to
check whether the vector has a specific length. (#473)

## Breaking Changes

  - `{admiraldev}` is only compatible with R version >=4.1 (#456)
  
  - The following function arguments are entering the next phase of the [deprecation process](https://pharmaverse.github.io/admiraldev/articles/programming_strategy.html#deprecation): (#459)

      **Phase 1 (message)**
      
      No functions or arguments in this Phase.

      **Phase 2 (warning)**
      
      No functions or arguments in this Phase.

      **Phase 3 (error)**
      
      No functions or arguments in this Phase.

      **Phase 4 (removed)**
      - The argument `quosures` was removed in the functions `vars2chr(quosures)`, `replace_values_by_names(quosures)`, and `get_source_vars(quosures)`
      - Removed at v1.0.0 `assert_named_expr()`
      - Removed at v1.0.0 `assert_has_variables()`
      - Removed at v1.0.0 `assert_function_param()`

## Documentation
  - Deprecation Strategy updated for the long haul! (#466)

## Other
  - `devcontainer` files removed (#480)

# admiraldev 1.1.0

## Updates of Existing Functions

* Updated `arg_name` parameter in `assert_filter_cond`, `assert_symbol`, and `assert_expr` with  `gsub("^enexpr\\((\\w+)\\)$", "\\1", rlang::caller_arg(arg))` argument so that  error messages return a quoted argument without `enexpr()`, e.g. `filter_add` instead of `enexpr(filter_add)`. (#2404)

* Error messaging throughout the package have been updated from `rlang::abort()` to `cli::cli_abort()`. As a part of the update, each of the `assert_*()` functions have new arguments `assert_*(message, arg_name, call, class).` (#367)

* Warning messaging has also been updated to use `{cli}` messaging.

## Breaking Changes

* `renv` and related files have been removed. (#360)

* No longer exporting `is_named()` function. (#401)

* `pharmaversesdtm` removed as a dependency. (#434)

* As a part of the error messaging update, the following changes were made.

    - The `assert_s3_class(class)` argument has been renamed to `assert_s3_class(cls)`. (#367)

    - Functions `arg_name()`, `enumerate()`, `what_is_it()`, and `friendly_type_of()` have been deprecated and a warning is returned to any developer using these functions. As these are developer functions (as opposed to functions for typical admiral users), we will use a short deprecation cycle.

## Documentation

- The "Release Strategy" vignette was updated with respect to the new branching
strategy. (#353)

- The "Release Strategy" vignette now contains a short new "Release Tracking" section linking to an external dashboard for CRAN packages that are awaiting release. (#358)

## Other

- Removed dependencies not needed to build package or package documentation. (#426)

- Increased minimum R version required to 4.0 to match {admiral}. (#382)

- `addin_format_testthat` addin has been moved to `{pharmaverse4devs}` package. (#419)


# admiraldev 1.0.0

## New Features

## Updates of Existing Functions

- `assert_function()` now accepts all function arguments if ellipsis, `...` is in the function formals (#339)

## Breaking Changes

- The following functions have been deprecated from previous admiral versions using the next phase of the deprecation process
  - `assert_function_param()`
  - `assert_named_expr()`
  - `assert_has_variables()`

## Documentation

- New documentation in programming strategy around quoting/expressions and standardizing roxygen texts (#233, #332)
- New documentation on how to use footnotes when writing vignettes (#324)
- Updated language and images to adopt GitHub Flow Strategy (#349)

## Various

# admiraldev 0.5.0

## New Features

- Calls for `admiral.test` have been swapped with `pharmaversesdtm` (#321)
- New vignette for package writing extensions is now available (#295, #312)
- New vignette for creating test data is now available (#282)

## Updates of Existing Functions

- The messaging for `warn_if_invalid_dtc()` was updated to align with what the date/datetime functions in `admiral` currently do. (#316)

## Breaking Changes

- The following functions/arguments have been deprecated from previous admiral versions using the next phase of the deprecation process: (#288)
  - `assert_order_vars()`
  - `quo_c()`
  - `quo_not_missing()`
  - `replace_symbol_in_quo()`
  - The `quosures` argument was replaced by the `expressions` argument in `replace_values_by_names()`, `get_source_vars()`, and `vars2chr()`. (#288)
- `assert_function_param()` was deprecated in favor of `assert_function()`. (#264)
- `assert_named_expr()` was deprecated in favor of `assert_expr_list()`. (#264)
- `assert_has_variables()` was deprecated in favor of `assert_data_frame()`. (#264)

## Documentation

- Guidance around issues and merging updated (#286)
- Common R CMD troubleshooting made into separate vignette (#286)
- Documentation of `get_dataset()` was improved. (#271)
- Minor updates to programming strategy were added (#213, #240, #260)
- Updated unit testing vignette with snapshot testing guidance. (#302)
- Documentation of `friendly_type_of()` was provided (#22)
- Minor updates to pull request review guidance were added (#201, #292)
- Documentation of singular versus plural function argument names was added into the programming strategy vignette. Also documentation on the common arguments `missing_value` and `missing_values` was added. (#296)
- Documentation highlighting the difference between `set_values_to` and `keep_source_vars` (#318)
- List of common arguments was updated (#306)

## Various

# admiraldev 0.4.0

## New Features

- New function `assert_named()` to check if all elements of an argument are
named (#241)
- New function `assert_expr_list()` to check if an argument is a list of
expressions (#241)

- Added a **Report a bug** link on `admiraldev` website (#257)

## Updates of Existing Functions

## Breaking Changes

- `assert_order_vars()` was deprecated in favor of `assert_expr_list()`. (#241)
- The following functions have been deprecated from previous admiral versions using the next phase of the deprecation process: (#272)

  - `quo_c()`
  - `quo_not_missing()`
  - `replace_symbol_in_quo()`
- The `quosures` argument was replaced by the `expressions` argument in `replace_values_by_names()`.

## Documentation

- The deprecation strategy was updated regarding unit tests for deprecated
functions/arguments in phase 1. (#247)

- The programming strategy was updated regarding permitted values and calling functions from package dependencies (#72, #253)

# admiraldev 0.3.0

## New Features
  - New function `process_set_values_to()` for creating the variables specified
  by the `set_value_to` argument and catching errors (#70)
  
## Updates of Existing Functions
  - Using testthat3e (testthat 3rd edition) for unit testing. This is stricter 
  in that messages must be addressed and deprecated functions throw errors. 
  (#230)
  - Slight boost to test coverage for `dev_utilities` (#102)
  - Fix datatable styling for documentation (#197)
  - The `assert_character_vector()` function gained a `named` argument to check
  that all elements of the vector are named. (#70)
  - The `assert_list_of()` function gained a `named` argument to check that all
  elements of the list are named. (#203)
  - The `quote_fun` argument of `enumerate()` was extended such that `NULL` can
  be specified to request no quoting of the elements. (#203)
  - The `assert_list_of()` function was enhanced such that it also considers the
  type of the element, e.g., to check if a value is a list of symbols. (#208)

## Breaking Changes
- The default value of the `optional` argument in `assert_date_vector()`,
`assert_list_of()`, and `assert_s3_class()` was changed from `TRUE` to `FALSE`
to make the default behavior consistent. (#87)
- admiral functions no longer expect list of quosures created by `vars()` but
list of expressions created by `exprs()`. Thus the following functions and
arguments were deprecated:
    - `quo_c()` and `replace_symbol_in_quo()`
    - the `quosures` argument in `get_source_vars()`,
    `replace_values_by_names()`, and `vars2chr()`

## Documentation
  - New section in programming strategy regarding comments (#71)
  - Removed requirement to add `@author` tags to code scripts from programming 
  strategy, as we will only be tracking authors in the DESCRIPTION file. Authors
  have been removed from function documentation in line with this update. 
  (#206, #210)
  - Removed On-boarding Issue Template (#225)
  - Increased clarity for the scope of the package (#232)

# admiraldev 0.2.0

## New Features
  - Developer addin for formatting tests to admiral programming standards (#73)
  - New functions `replace_symbol_in_quo()` and `add_suffix_to_vars()` (#106)
  - New function `assert_atomic_vector()` (#98)
  - New keyword/family `create_aux` for functions creating auxiliary datasets (#126)
  - New function `assert_date_vector()` (#129)
  - New function `assert_same_type()` (#176)
  - Remove dependency on `{assertthat}` (#149)
  - Test coverage for `admiraldev` have increased from 45% to approximately 100% (#94, #95, #96, #98, #101, #103)
  - _Environment_ objects were consolidated into a single `admiraldev_environment` object under `R/admiraldev_environment.R`. (#179)

## Updates of Existing Functions
  - `expect_names` argument added to `assert_vars()` to check if all variables are named (#117)
  - Remove `dplyr` function exports and migration of user facing function `negate_vars()` to admiral  (#83)
  
## Breaking Changes
  - No longer compatible with admiral (<0.9)
  
## Documentation
  - New vignette for our package release strategy (#79) 
  - Updated multiple roxygen headers (#116, #133, #134, #141, #145, #172)
  - Description on how admiral options work for certain function inputs, i.e `subject_keys` (#133)

## Various
  - PR Checklist Template updated (#172)
  - New authors/contributors (#158)

# admiraldev 0.1.0

## New Features

  - Developer specific functions brought over from `{admiral}`
  - Developer specific vignettes brought over from `{admiral}`
  - New `{admiraldev}` website created

## Updates of Existing Functions
  - NA
  
## Breaking Changes
  - NA

## Documentation
  - NA

## Various
  - NA


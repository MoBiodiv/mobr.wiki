# Notes on R packages by Hadley Wickham - Testing

Information for these notes can be found at the following 2 links, both by Hadley Wickham:

Link 1: https://journal.r-project.org/archive/2011/RJ-2011-002/RJ-2011-002.pdf

Link 2: http://r-pkgs.had.co.nz/tests.html 


***

## Set Up 

### _All information for Set Up can be found at Link 2_

* Package Name: ‘testthat’

* Run the following code in the console to initialize the package

`devtools::use_testthat()`

* By running the above code:
 
> * a **tests/testthat** directory is created

> * **testthat** is added in the DESCRIPTION file under ‘Suggests’

> * the file **tests/testthat.R** is added to the tests folder

> **Note**: the tests/testthat.R file is NOT where the tests are added

## Adding Tests 

### _All information for Adding Tests can be found at Link 1 unless specified otherwise_

* tests are added in the testthat folder (within the tests folder)

* they are .R files that begin with ‘test’ so that they are recognized by the software

### The .R test files are arranged in the following hierarchy:

### 1. Contexts:

* **highest** level of the test structure

* typically a single context line per file though there can be more

* contexts are defined as “group tests together into blocks that test re-lated functionality”

* example: 

`context(“Descriptive Name for Testing File Function”)`

### 2. Tests:

* secondary level of the test structure

* there can be multiple groups of tests per file

* each test groups together expectations and tests the functionality of a **SINGLE** function

* example: 

`test_that(“Description of what is being tested”, {expectation functions})`

### 3. Expectations

* expectations are used to test whether a packages function produces the correct value given specified parameters/input values

* there are 11 types of expectation functions: (function descriptions provided by Link 2)

> * **expect_true(x)**

> * **expect_false(x)**

> * **expect_is(x, y)**: checks to make sure an object is of a specified class

> * **expect_equal(x, y)**: checks equality within numerical tolerance (uses the all.equal() function)

> * **expect_equivalent(x, y)**: more linnet version of expect_equal()

> * **expect_identical(x, y)**: checks for exact equivalence between given numerical values

> * **expect_matches(x, y)**: checks a character vector verses a regular expression

> * **expect_output(x, y)**: checks printed output of functions

> * **expect_message(x, y)**: checks output messages of functions

> * **expect_warning(x, y)**: checks warning statements 

> * **expect_error(x, y)**: checks error statements
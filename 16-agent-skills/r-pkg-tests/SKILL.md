---
name: r-pkg-tests
description: Writes testthat tests for a function in an R package and runs them. Use when the user asks to add, write, or improve tests for a function, asks what a function's tests are missing, or wants to know whether a function handles edge cases. Only for R packages (folders with a DESCRIPTION file) that already use testthat. Not for fixing the function itself.
---

# Write tests for an R package function

Use this skill inside an R package that already has a `tests/testthat/` folder. If it does not, stop and ask me to run `usethis::use_testthat()` first.

## Steps

1. Read the function and its roxygen documentation. If it is not clear which function I mean, ask.
2. Read the existing tests for it in `tests/testthat/test-<name>.R`, if there are any. Do not repeat what they already test.
3. Before writing any code, list the cases you plan to test and the expected result for each. Then stop and wait for me to confirm the list. Cover:
    - At least one known answer: a small input where the right result can be worked out by hand. Show how you worked it out.
    - Edge cases that apply to this function, such as an input of length 0 or 1, `NA` values, ties, or extreme values.
    - Invalid input: does the function stop with a clear error message?
4. Add the tests to `tests/testthat/test-<name>.R`, creating the file if needed. Use one `test_that()` block per case, with a description that says what is being tested.
5. Run `Rscript -e 'devtools::test()'`.

## Report

- A table with one row per new test: what it checks, and whether it passed.
- For each failing test: the message exactly as R printed it, and whether you think the test or the function is wrong, and why.
- What you chose not to test, and why.

## Rules

- Never change the function or any other file in `R/` or `src/`. If a test fails, report it. Do not make it pass by changing the code or by weakening the test.
- Expected values must come from reasoning about the input, never from running the function and copying its output. A test that copies the output only checks that the function does what it already does.
- Do not change my existing tests.

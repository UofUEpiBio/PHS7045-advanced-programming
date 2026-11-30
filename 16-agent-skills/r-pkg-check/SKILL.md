---
name: r-pkg-check
description: Runs the R package check cycle (document, test, R CMD check) and summarizes the problems it finds. Use when the user asks whether an R package is ready to share or submit, wants to run R CMD check or the package tests, or asks why a package check or its GitHub Actions check is failing. Only for folders that contain a DESCRIPTION file.
---

# R package check

Use this skill inside an R package, that is, a folder with a `DESCRIPTION` file. If there is no `DESCRIPTION` file, stop and say so.

## Steps

Run each step from the package root, in this order. Stop at the first step that fails and report what you have.

1. `Rscript -e 'devtools::document()'` updates `man/` and `NAMESPACE` from the roxygen comments. For packages with C++ code, it also compiles the code.
2. `Rscript -e 'devtools::test()'` runs the tests in `tests/testthat/`. If the package has no tests, say so and go on to step 3.
3. `Rscript -e 'devtools::check()'` runs `R CMD check`. This can take a few minutes.

## Report

Start with one line: `Errors: N | Warnings: N | Notes: N`.

Then list each problem, most serious first:

- Quote the message exactly as R printed it.
- Name the file and line if the message gives one.
- Explain in one or two sentences what it means.
- Suggest a fix, but do not apply it.

## Rules

- Do not edit files yourself. This skill reports; I decide what to change.
- `devtools::document()` may rewrite files in `man/` and `NAMESPACE`. List the files it changed so I can review them with `git diff`.
- Only report counts and messages you read in the output. If a step did not finish, say so instead of guessing.

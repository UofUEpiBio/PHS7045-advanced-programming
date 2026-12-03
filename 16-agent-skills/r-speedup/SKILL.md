---
name: r-speedup
description: Speeds up a slow R function and checks that the faster version returns the same result. Use when the user says their R code is slow or takes forever, asks to make a function faster, or wants to know where the time goes or to profile it. Not for code that stops with an error, and not for choosing Slurm resources.
---

# Speed up an R function

Use this skill for one R function at a time. A faster version only counts if it returns the same result as the original.

## Steps

1. Find the function and a realistic input. If it is not clear which function I mean, ask. If I did not give an input, build a small one and show it to me before going on.
2. Profile before changing anything. Run the function on the input under `Rprof()` and read `summaryRprof()`. Tell me which lines or calls take most of the time. Then stop and wait for me to confirm before you write any code.
3. Choose **one** strategy and say why it fits what the profile showed:
    - The time goes into an R loop that grows an object or repeats work: preallocate or vectorize.
    - The loop cannot be vectorized: rewrite it in C++ with Rcpp.
    - The work splits into independent pieces: run them in parallel.
4. Write the faster version as a new function, `<name>_fast()`, in a new file next to the original.
5. Check the result, then time it, in one R script:
    - Call both functions on the same input. If the function uses random numbers, set the same seed before each call.
    - Compare with `isTRUE(all.equal(original, fast))`. If this is not `TRUE`, print the difference and stop.
    - Only if the results match, time both with `bench::mark()`. If `bench` is not installed, use `system.time()` over repeated calls instead, and say so.

## Report

- Where the time went, in one or two sentences.
- The strategy you chose, and why.
- A table with the median time of each version and the speedup.
- The line `Results identical: yes` or `Results identical: no`.

## Rules

- Never edit the original function.
- Do not install R packages. If one is missing, use the fallback in the steps or ask me.
- If the results differ, report that and stop. Never report a speedup for a version that gives a different result.
- In parallel code, use the number of cores the job was given (`Sys.getenv("SLURM_CPUS_PER_TASK")` in a Slurm job), never `parallel::detectCores()`.
- Keep timing runs short (under a minute). If a realistic run takes longer, write a Slurm script for it and let me submit it.

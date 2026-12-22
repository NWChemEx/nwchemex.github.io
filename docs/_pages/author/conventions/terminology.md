---
title: "Terminology Conventions"
layout: single
permalink: /author/conventions/terminology/
toc: true
toc_sticky: true
---

Many words in programming and chemistry have more than one accepted spelling.
NWChemEx uses one spelling for each, so that the documentation, comments, and
code of the organization read as if one author wrote them. This page lists
those spellings. It applies to everything NWChemEx authors write: code,
comments, documentation, and design documents.

This page does not need to be cited when the words are used. New work should
follow them. Existing work will be brought in line before the next major
release, and does not need to be changed piecemeal.

## Run Time, Run-Time, and Runtime

Which spelling to use depends on how the word is used:

| Spelling | Used as | Meaning | Example |
|---|---|---|---|
| run time | noun | the period while a program runs, as opposed to compile time | "The type is only known at run time." |
| run-time | adjective, before a noun | happening, or known, while a program runs | "a run-time error", "run-time type information" |
| runtime | noun | the system or library a program runs on | "the C++ runtime", "the Python runtime" |

The same pattern applies to "compile time" and "compile-time".

## Wavefunction

Write "wavefunction", as one word, not "wave function". Since it is one word,
identifiers do not split it: `wavefunction` in snake_case, and `Wavefunction`
in CamelCase, not `wave_function` or `WaveFunction`.

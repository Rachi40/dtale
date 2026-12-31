Fix the exported code of created columns

"Code Export" can't be run after creating a column with most of the column builders. I ran the exported code of 150 configurations against the same data, and in 75 of them the builder works but its code doesn't. Some of the reasons:

- `data` instead of `df`: transform, winsorize, z-score, similarity, standardize, replace, string, random dates
- syntax errors: datetime conversions, cumulative sum, shift, expanding, substring, split, random strings and booleans, text to int or float
- undefined names: `colling_vals` in rolling, `s` when converting floats and booleans, a missing `import numpy` or `import time`
- values without quotes, or with a quote inside: concatenate, replace, split, random choices
- other: similarity is computed by column instead of by row, the label encoder uses `OrdinalEncoder`, and bins and datetime conversions use the name of the new column as a variable, which fails for a name with a space

One such column makes the whole export fail, also for everything done after it.

**What changes**

The exported code of these builders, and of the partial replacement, runs and gives the same column as the grid, also with quotes, backslashes or emojis in the text you enter.

The columns themselves are built as before, with one exception. The fill value of a shifted column is text when it comes from the popup, so a fill value of `0` put empty text into a column of integers, and `1.5` put the text `"nan"` into a column of floats. It is now converted to the type of the column.

I left the previews in the "Create Column" popup alone, because they have their own code in the frontend.

**Tests**

The new tests are like the ones in `test_reshape_code_export.py`: they create a column through `/dtale/build-column`, run the code from `/dtale/code-export` and compare the result with the data in the grid, with a simple name and a name with a space. For random columns they check the type, the length and the limits. In `test_winsorize_missing_values` I replaced `data` with `df`, since an exported script only has `df`. The Python tests pass with pandas 3.1 on Python 3.12 and pandas 1.3 on Python 3.9, apart from the ones that fail on master in my environment too.

Assisted by Claude Code

Keep missing values when cleaning text columns

Five of the text cleaners fail if the column has a missing value: Remove Punctuation, Drop Stop Words, Keep Only Alpha, Drop Repeated Words and Remove Repeated Chars. For example, Remove Punctuation on `["a, b", None]`:

```
AttributeError: 'float' object has no attribute 'translate'
```

Two more change the missing values: Normalize Accent Characters turns them into the text `"nan"` (or `"None"`), and Drop NLTK Stop Words turns them into empty text. After that they are no longer counted as missing.

The cleaners in the chart builder use the same functions, so a chart with a missing value in a text column fails as well.

**What changes**

All cleaners keep missing values as they are, which is what the other cleaners already do. The exported code and the preview in the "Create Column" popup do the same.

**Tests**

The existing test of the exported code, which covers each cleaner and all of them together, now also runs with `None` and `NaN`. The Python tests pass with pandas 3.1 on Python 3.12 and pandas 1.3 on Python 3.9, apart from the ones that fail on master in my environment too. I updated the two lines of the frontend test that contain the changed code, and compared the previews of all cleaners except the NLTK one with the backend by running them, but I haven't run the frontend test suite.

Assisted by Claude Code

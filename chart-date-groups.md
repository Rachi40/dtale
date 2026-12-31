Fix charts grouped by a date frequency

In the chart builder a date column can be used as a group with a frequency, like `date (Monthly)`. The groups are selected automatically if there aren't too many, and then the chart fails:

```
name 'date' is not defined
```

This happens for each frequency. The filter for the selected groups is built from the column `date`, but it runs on the chart data, which only has the column `date||M`.

**What changes**

- The filter uses the column of the chart data. This also makes the filter in the exported code work.
- Weekly groups used `.dt.week`, which pandas 2 removed, and hourly groups compared `.dt.date` with text, which never matches. Both now compare with the start and the end of the period.
- The label of a weekly group uses the ISO year that belongs to the week. The week from December 28, 2026 to January 3, 2027 was shown as week 53 of 2027.
- Hourly frequencies work with pandas 3, which only accepts `h`. This also fixes them for the x-axis.
- If the date column has missing values, weekdays and hours are floats. They were put into bins, now they stay groups.
- The title of a map with such a group can be built (`KeyError: 'date||M'` before).

**Tests**

The new test groups by each frequency, with and without missing dates, and checks that each group has its own rows, that all groups together have all rows, and that the filter in the exported code finds the same rows. It fails without the change. The Python tests pass with pandas 3.1 on Python 3.12 and pandas 1.3 on Python 3.9, apart from the ones that fail on master in my environment too.

Assisted by Claude Code

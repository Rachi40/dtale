Fix maps with an aggregation

Every map (choropleth, scattergeo and mapbox) fails as soon as an aggregation other than "No Aggregation" is selected. For example, this data with a choropleth of `val` and the aggregation "Mean" shows the error `'val'` instead of a map:

```python
pd.DataFrame(dict(code=["USA", "USA", "CAN"], val=[1, 2, 3]))
```

A choropleth with "No Aggregation" doesn't accept several rows for a location and says "please select a different aggregation", so there is currently no way to map such data.

The aggregated column is called `val||mean`, but the map builders still look for `val`.

**What changes**

- The three builders use one helper, which aggregates and then gives the values their column name back. The exported code does the same.
- Scattergeo and mapbox passed the unfiltered data to the aggregation, so a selected group would have been ignored. They now aggregate the selected groups only.
- In an animated map, each frame has the locations with data in that frame. Without this, a scatter map would get a zero for each combination of a latitude and a longitude in the data, also where there is no such place.
- Animating by a date frequency, like `date (Monthly)`, no longer fails with a `KeyError`.
- `map_dropna` gets its default. The result of `_replace` wasn't used.

**Tests**

New tests build the three map types with mean, sum and count, with and without a group, with animations, and run the exported code. They fail without the change. The Python tests pass with pandas 3.1 on Python 3.12 and pandas 1.3 on Python 3.9, apart from the ones that fail on master in my environment too.

Not changed: the exported code of the "Percentage Sum" and "Keep First" aggregations differs from the chart. That comes from the shared chart code and applies to all chart types.

Assisted by Claude Code

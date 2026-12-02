# From CSV Rows to Reliable Numerical Pictures

A CSV file can look reassuringly simple: one row per measurement, one column per variable. But a plot built from it can quietly mislead. A blank cell may disappear, a text value may break a calculation, or a mismatched pair of columns may turn two variables into unrelated points. The path from rows to a useful picture runs through a few foundational ideas: arrays, data types, shapes, and explicit handling of invalid values.

A passage in *Numerical Python: Scientific Computing and Data Science* introduces those ideas through NumPy's multidimensional array. It emphasizes that arrays represent collections of homogeneous, typed values, and that operations on whole arrays can replace many Python-level loops. It also explains how shape and memory layout describe an array, and how views can share data with their source. These details are more than implementation trivia. They help us build visualizations whose inputs and behavior we can inspect.

## Think in arrays, not isolated numbers

Suppose a sensor records temperature and power draw at each time point. A row is one paired observation. A scatter plot needs two aligned sequences: temperatures $x_1, x_2, \ldots, x_n$ and power values $y_1, y_2, \ldots, y_n$. The point $(x_i, y_i)$ only makes sense if both values come from the same observation.

A NumPy array gives such data a uniform representation. An array has a `shape`, describing the length of each axis, and a `dtype`, describing the type of every element. For example, a two-dimensional array with shape `(3, 2)` has three rows, two columns, and six elements. If each element occupies eight bytes, its data buffer occupies $6 \times 8 = 48$ bytes.

Shape is a useful check on meaning, not just storage. A table with three rows and two columns is not interchangeable with one containing two rows and three columns, even though both have six values. Likewise, two separate columns used in a scatter plot should have the same number of usable observations and should preserve row correspondence.

The chapter's broader point about vectorization is that a computation can often be expressed as an operation on an array rather than a Python loop over elements. Array libraries can carry out many operations in optimized low-level code. This can make code shorter and faster, especially when repeated calculations would otherwise incur interpreter overhead. Vectorization does not guarantee that every operation is faster, nor does it settle whether a calculation is scientifically appropriate. It is a way to express work over collections of values.

## Types determine what calculations mean

A numerical array is homogeneous: all its elements share a data type. That differs from a Python list, which can hold objects of different types. Numerical types include integers, floating-point values, and complex values. The choice matters. An integer array cannot represent fractional values without conversion, and a real-valued square root of a negative number does not produce a real result. A complex-valued calculation can represent that result, but only if the data and operation use the complex domain.

Operations can also promote types. Combining real and complex arrays yields complex-valued results so the imaginary component is not discarded. This is a useful safety feature, but it makes inspecting types part of good numerical practice. Type conversion is not merely cosmetic: converting floating-point values to integers can lose fractional information.

Data read from a CSV begins as text. Before plotting or calculating, software must parse selected fields as numbers. Parsing can fail for blanks, labels, malformed numbers, or special values such as `nan` and `inf`. A sound workflow decides what to do with those rows and reports that decision. Silently pretending every cell is a valid number is not a data-cleaning strategy.

## A worked example: paired measurements

Consider a small experiment measuring a material's temperature rise and its measured electrical response. The CSV contains these rows:

```text
run,temperature_c,response
A,10,2
B,12,3
C,14,5
D,16,8
E,18,
F,20,inf
```

For a scatter plot, we need both selected values to be present and finite. Rows A through D qualify. Row E has no response, and row F has a non-finite response. The usable paired arrays are therefore:

$$
x = [10, 12, 14, 16], \qquad y = [2, 3, 5, 8].
$$

They have equal length, four, and their row alignment is intact. The points are $(10,2)$, $(12,3)$, $(14,5)$, and $(16,8)$. The arithmetic average temperature is

$$
\bar{x} = \frac{10 + 12 + 14 + 16}{4} = \frac{52}{4} = 13.
$$

The average response is

$$
\bar{y} = \frac{2 + 3 + 5 + 8}{4} = \frac{18}{4} = 4.5.
$$

These values describe the four retained observations. They do not establish that temperature causes the response, and they do not provide a test of statistical significance. A scatter plot can reveal a pattern worth investigating, but it cannot by itself account for experimental design, confounders, measurement uncertainty, or sampling variation.

If a workflow reports six input rows and two omitted rows, that count gives readers an important piece of context. It still does not explain why values were missing, whether the missingness is systematic, or whether excluding those observations is acceptable for the scientific question. Those are decisions to document and justify.

## Memory layout, views, and reproducibility

An array's logical shape does not fully describe how its elements are laid out in memory. In a two-dimensional array, row-major (C-style) layout stores rows consecutively; column-major (Fortran-style) layout stores columns consecutively. For a C-order array with shape `(2, 3)` and 32-bit integer elements, each element uses four bytes. Its strides are `(12, 4)`: advancing one row moves 12 bytes, and advancing one column moves four. The total buffer size is $2 \times 3 \times 4 = 24$ bytes.

Strides describe the byte step for each axis. They also explain how some operations can change an array's interpretation without moving its data. A transpose can often be represented as a view with adjusted shape and strides. A view refers to the same underlying data as another array, so changing an element through the view may also change the original. Other operations allocate copies. When code relies on modifying an array, knowing which behavior applies prevents surprising side effects.

For visualization work, it is usually more important to preserve the meaning and pairing of observations than to optimize memory order. Still, awareness of views matters when a preprocessing step modifies data, and awareness of type and shape matters whenever arrays pass between libraries. These are practical checks in a reproducible pipeline: record what columns were selected, what rows were omitted, and how the plotted values were derived.

## Histograms answer a different question

A scatter plot preserves pairs and can show whether two variables vary together. A histogram takes one variable and groups its values into bins, reporting a count for each interval. Binning makes a distribution easier to inspect, but the result depends in part on bin boundaries and bin count. A histogram is not a list of the raw observations, and its bars do not establish a probability model.

Both plot types are descriptive. Axes should be labeled with units where available, and titles should identify the subset or measurement context. A plot that omits invalid values should say so, either in a caption or accompanying report. If the omitted observations cluster in a particular condition, a clean-looking plot could hide an important feature of the data collection process.

## Common pitfalls to catch early

**Mismatched pairs.** Dropping invalid values independently from two columns can scramble correspondence. For a scatter plot, retain a row only when both selected values are valid.

**Uninspected types.** A column that looks numeric may include units, decimal commas, or sentinel strings. Check parsing and investigate omissions rather than assuming the data are clean.

**Overinterpreting a picture.** A visible association is descriptive, not proof of causation. A histogram's shape is also sensitive to binning and sample size.

**Forgetting provenance.** Save the input identity, selected columns, filtering rule, software environment, and output artifact alongside the figure. A plot without its preparation record can be hard to reproduce.

## A compact workflow

A reliable sequence is straightforward: inspect the table's headers and dimensions; select variables that answer a defined question; parse them into suitable numerical types; apply an explicit validity rule; verify retained counts and alignment; then create a labeled plot. Keep the original file unchanged, and write outputs to a distinct path. Review the figure before using it in a report, including axis labels, units, range, and excluded-data notes.

This is where the array ideas become useful engineering habits. Shape checks catch structural mistakes. Dtype checks catch representation mismatches. Vectorized operations provide a natural way to process batches of values. Clear filtering rules make the resulting visualization easier to audit. None of these steps replaces scientific judgment, but together they make that judgment more visible.

## Exercises

1. A C-order array has shape `(4, 5)` and 8-byte elements. What is its size in elements and its data-buffer size?
2. A scatter plot has 100 rows in its source table. Six rows have a missing x value and five have a missing y value. Can we conclude that 89 paired observations remain?
3. Why might modifying a transposed array affect the original array?

**Short answers:** 1. It has $4 \times 5 = 20$ elements and $20 \times 8 = 160$ bytes. 2. No. Some rows may be missing both values, so count rows where both selected values are valid. 3. A transpose may be a view that shares the original data buffer.

---

Published 2026-12-02.

**Source:** Numerical Python - Scientific Computing and Data Science, section **19 http://pep8.readthedocs.org**.

This is an original explanatory note; the source book is not redistributed.

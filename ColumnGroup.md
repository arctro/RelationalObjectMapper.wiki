# Documentation

## `public class ColumnGroup`

Holds columns and information about them

 * **Author:** Ben McLean
 * **Version:** 1.0

## `public ColumnGroup(Column[] columns)`

Construct a column group selecting specific columns

 * **Parameters:** `columns` — The columns to select

## `public ColumnGroup()`

Construct a column group selecting all columns

## `public boolean isAll()`

Returns if all columns are to be selected

 * **Returns:** If all columns are to be selected

## `public Column[] getColumns()`

Returns specific columns to select. returns null if all columns are to be selected.

 * **Returns:** Specific columns to select.
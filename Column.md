# Documentation

## `public class Column`

A class for holding column data

 * **Author:** Ben McLean
 * **Version:** 1.0

## `public Column(String table, String column)`

Create a foreign column object

 * **Parameters:**
   * `table` — The table name
   * `column` — The column name

## `public Column(String column)`

Create a non-foreign column object

 * **Parameters:** `column` — The column name

## `public String getTable()`

Returns the column's tablename. Is null if the column is not foreign

 * **Returns:** The column's tablename

## `public String getColumn()`

Returns the column name.

 * **Returns:** The column name

## `public String get()`

Gets the full column table and name.

 * **Returns:** The full column table and name.

## `public boolean isForeign()`

Returns if the column is foreign

 * **Returns:** If the column is foreign
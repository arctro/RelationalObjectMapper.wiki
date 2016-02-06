# Documentation

## `public interface Structure`

An object designed to describe the structure of a database.

 * **Author:** Ben McLean
 * **Version:** 1.0

## `public int count()`

Returns the number of non-foreign columns.

 * **Returns:** The number of non-foreign columns.

## `public int foreignCount()`

Returns the number of foreign columns.

 * **Returns:** The number of foreign columns.

## `public Column getColumn(String name)`

Get a column by index

 * **Parameters:** `name` — The column name
 * **Returns:** The column

## `public Column getForignColumn(String name)`

Get a foreign column by index

 * **Parameters:** `name` — The column name
 * **Returns:** The column

## `public Column getJoiningColumn(String table)`

Returns the joining column for a foreign table

 * **Parameters:** `table` — The table to get the joining row of
 * **Returns:** The column that joins the tables
# Documentation

## `public abstract class DatabaseObject`

An abstract class designed for mapping database values to an object

 * **Author:** Ben McLean
 * **Version:** 1.0

## `protected HashMap<String, Object> data`

Holds object values

## `public DatabaseObject()`

An empty constructor, intended for use with a constructor that uses direct variable input

## `public DatabaseObject(Connection conn, int id, ColumnGroup columns) throws SQLException`

Constructor selects and maps values from a row

 * **Parameters:**
   * `conn` — A database connection
   * `id` — The id of the row to select
   * `columns` — The columns to select
 * **Exceptions:** `SQLException` — Thrown when an SQL error occurs

## `protected String generateSelect(ColumnGroup columns)`

Generates a select statement. Do not allow user inputed columns, as column tables or names are not sanitized and result in a huge security hole when improperly handled.

 * **Parameters:** `columns` — The columns to select
 * **Returns:** A select statement

## `protected abstract Structure getStructure()`

Returns the structure of the table

 * **Returns:** The structure of the table

## `protected abstract String getTablename()`

Returns the tablename

 * **Returns:** The tablename

## `protected abstract String getIdentifierColumn()`

Returns the identifier column

 * **Returns:** The identifier column

## `protected abstract void mapValues(ResultSet rs, ColumnGroup columns)`

Maps values from a result set to the data <tt>HashMap</tt>.<br/> It is suggested that the function be written similarly to this: <pre><code> if(columns.isAll()){ &lt;Set Data&gt; return; } 

Column[] c = columns.getColumns(); int s = c.length; 

for(int i = 0; i&lt;s; i++;){ switch(c.getColumn()){ case("&lt;Example&gt;"){ data.set("&lt;Example&gt;", &lt;Get Variable&gt;); break; } etc... } } </code></pre>

 * **Parameters:**
   * `rs` — The result set to get values from
   * `columns` — The columns that have been selected

## `public Object get(String key)`

Gets a value. It is recommended that this generic function is replaced with a getter for every possible variable, for robustness and ease of use.<br/> A typical function would look similar to this:<br/> <pre><code> public String getUsername(){ return (String) data.get("username"); } </code></pre>

 * **Parameters:** `key` — The key to get
 * **Returns:** A value

## `public void put(String key, Object value)`

Sets a value. It is recommended that this generic function is replaced with a setter for every possible variable, for robustness and ease of use.<br/> A typical function would look similar to this:<br/> <pre><code> public void setUsername(String value){ data.set("username", value); } </code></pre>

 * **Parameters:**
   * `key` — The key to set
   * `value` — The value to set

## `public boolean set(String key)`

Returns if a key/value is null or not

 * **Parameters:** `key` — The key to check
 * **Returns:** If a key/value is null or not
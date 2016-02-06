# Instructions
Using RelationalObjectMapper requires a fine attention to detail to do correctly, an incorrect implementation may be slow, insecure or may not work at all.

To start you must define a new _Structure_. _Structure_ tells the _DatabaseObject_ how the table is designed and linked.

Before defining a _Structure_ you must know how the _Column_ class works

## Column
The column class is very easy to use, to define a local column you do as such:
```java
//Define a new column with the name column_name
Column col = new Column("column_name");
```
To define a foreign column you do as such:
```java
//Define a new column with the name column name in the table table_name
Column foreign = new Column("table_name", "column_name");
```

## Structure
A standard implementation of _Structure_ would be as follows:
```java
public static class StructureImplementation implements Structure{
	
	//Local Columns
	public static Column id = new Column("id");
	public static Column user = new Column("user_id");
	public static Column thread = new Column("thread_id");
	
	//Foreign Columns	
	public static Column username = new Column("users", "id");
	public static Column threadTitle = new Column("threads", "title");
	
	//Value Maps	
	HashMap<String, Column> columns;
	HashMap<String, Column> foreign;
	HashMap<String, Column> linking;
		
	public StructureImplementation(){
		columns = new HashMap<String, Column>();
		foreign = new HashMap<String, Column>();
		linking = new HashMap<String, Column>();
			
		columns.put(id.getColumn(), id);
		columns.put(user.getColumn(), user);
		columns.put(thread.getColumn(), thread);
			
		foreign.put(username.getColumn(), username);
		foreign.put(threadTitle.getColumn(), threadTitle);
			
		linking.put("users", user);
		linking.put("threads", threadTitle);
	}

	public int count() {
		return columns.size();
	}

	public int foreignCount() {
		return foreign.size();
	}

	public Column getColumn(String name) {
		return columns.get(name);
	}

	public Column getForignColumn(String name) {
		return foreign.get(name);
	}

	public Column getJoiningColumn(String table) {
		return linking.get(table);
	}
}
```

Notice that the columns are defined statically at the top so they may be accessed later on.
This implementation is the most basic of all, simply using three _HashMaps_ to hold the columns and their linking values.

Next you must define the _DatabaseObject_ itself

## DatabaseObject
A _DatabaseObject_ should be capable of accepting both raw value input and input in the form of fetching a specified row from the table it represents. It should then offer access to these values through the form of getters and setters that provide them all in their non-primitive forms (e.g int would be Integer).
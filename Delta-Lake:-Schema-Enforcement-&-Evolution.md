* With Delta Lake, the table's schema is saved in JSON format inside the transaction log.

* Delta Lake uses schema validation on write, which means that all new writes to a table are checked for compatibility with the target table's schema at write time. 

* To determine whether a write to a table is compatible, it checks the following. The DataFrame to be written:
   * Cannot contain any additional columns that are not present in the target table's schema. Conversely, it's OK if the incoming data doesn't contain every column in the table - those columns will simply be assigned null values.
   * Cannot have column data types that differ from the column data types in the target table.
   * Can not contain column names that differ only by case

# Schema Evolution
* Schema evolution is activated by adding  .option('mergeSchema', 'true') 
* Alternatively, you can set this option for the entire Spark session by adding spark.databricks.delta.schema.autoMerge = True to your Spark configuration.
* Data engineers and scientists can use this option to add new columns
* The following types of schema changes are eligible for schema evolution during table appends or overwrites:
   Adding new columns (this is the most common scenario)
   Changing of data types from NullType -> any other type, or upcasts from ByteType -> ShortType -> IntegerType
* Other changes, which are not eligible for schema evolution, require that the schema and data are overwritten by adding .option("overwriteSchema", "true"). 
* You can change a column’s type or name or drop a column by rewriting the table. To do this, use the overwriteSchema option:
* For example, in the case where the column "Foo" was originally an integer data type and the new schema would be a string data type, then all of the Parquet (data) files would need to be re-written.  Those changes include:
  Dropping a column
  Changing an existing column's data type (in place)
  Renaming column names that differ only by case (e.g. "Foo" and "foo")
* By including the mergeSchema option in your query, any columns that are present in the DataFrame but not in the target table are automatically added on to the end of the schema as part of a write transaction. Nested fields can also be added, and these fields will get added to the end of their respective struct columns as well.
1. Using dropDuplicates() function: This is the simplest and most straightforward method to deduplicate data in Spark. You can use the dropDuplicates() function to remove duplicate rows from a DataFrame based on one or more columns. Here's an example:

               df.dropDuplicates(["col1", "col2"])

2. Using distinct() function: Another way to deduplicate data is to use the distinct() function. This function returns a new DataFrame containing distinct rows based on all columns. Here's an example:

                df.distinct()

This will return a new DataFrame containing only distinct rows.


3. Using groupBy() and agg() functions: You can also use the groupBy() and agg() functions to deduplicate data. Here's an example:

              df.groupBy(["col1", "col2"]).agg(F.max("col3"))

This will group the DataFrame by "col1" and "col2" columns and return the maximum value of "col3" for each group.

4. Using window functions: Spark also provides window functions to deduplicate data. Here's an example:

from pyspark.sql.window import Window

              window = Window.partitionBy(["col1", "col2"]).orderBy("col3")

              df.withColumn("row_number", F.row_number().over(window)).filter("row_number == 1").drop("row_number")

This will partition the DataFrame by "col1" and "col2" columns, order by "col3" column, and assign row numbers to each row. Finally, it will filter out all rows except the first row in each partition.
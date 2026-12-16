# Distributed Data Processing and PySpark

Before reading this chapter, readers are advised to first learn SQL query statements, as this will make it easier to understand the example programs in the text.

PySpark is the Python API for Apache Spark, a powerful distributed data processing engine designed for large-scale data analytics and machine learning. With PySpark, Python developers can perform large-scale data analysis and data mining efficiently, utilizing distributed computing without needing to manage its low-level complexities.

PySpark consists of several key components:

* **Spark SQL**: A library for executing SQL queries and reading data, supporting multiple data formats and storage systems.
* **DataFrame API**: Provides a distributed data collection, making data processing and analysis more intuitive and efficient.
* **MLlib**: A library for machine learning.
* **Structured Streaming**: The library for real-time data stream processing (the older Spark Streaming/DStream API has been superseded; do not start new work on it).
* **GraphX**: A graph-processing library, but it has no Python API; from PySpark it is reachable only through third-party libraries such as GraphFrames, and everyday data work rarely needs it.

Because querying datasets is the most common use case, this chapter focuses primarily on data queries and manipulations.

## Setting Up the PySpark Environment

### Installing PySpark

To use PySpark, you can install the package using `pip`:

```sh
pip install pyspark

```

But the pip package alone will not run — this is where most beginners get stuck. The Spark engine itself is a Scala program running on the JVM, and the pip package does not bundle a Java runtime; without Java on the machine, creating a SparkSession fails with errors like `JAVA_GATEWAY_EXITED`. Spark 4.x requires **Java 17 or 21**, and the `JAVA_HOME` environment variable must point at your JDK. For local practice, create the session with `master("local[*]")` to simulate a small cluster on your own cores. One more piece of advice: Spark is built for large-scale data. If your data fits comfortably in one machine's memory, the previous chapter's pandas is the right tool — do not use Spark just for its own sake.

A few Spark 4.x changes are worth knowing: ANSI SQL mode is on by default (dividing by zero now raises an error instead of quietly returning NULL — the classic migration surprise), and Spark Connect is a first-class citizen, letting a client without Java execute against a remote Spark service (there is even a lightweight Java-free client, pyspark-client).

Connecting PySpark to relational databases is typically done via JDBC (Java Database Connectivity). Spark itself is written in Scala and runs on the JVM; PySpark is a Python wrapper around it. So besides PySpark and Java, connecting to a specific database also requires that database's JDBC driver on Spark's classpath (for example, the MySQL driver for MySQL).

### Managing a SparkSession

Introduced in Spark 2.0, `SparkSession` is the main entry point for Spark applications. It is used to configure Spark settings, manage resources, and interact with Spark APIs:

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("DatabaseTableExample") \
    .config("spark.some.config.option", "some-value") \
    .getOrCreate()

```

With the `SparkSession` instantiated, you can load data, execute queries, and perform analytical tasks.

Be sure to stop the SparkSession when your program finishes to release resources:

```python
spark.stop()

```

### Running PySpark on AWS

AWS integrates PySpark across many of its serverless analytics tools. The two most common options are AWS Glue (for data integration and ETL pipelines) and AWS Athena (for interactive data analysis). Both services provide notebook environments based on [Jupyter Notebook](ide.md#web-based-programming-environments) where the `SparkSession` is pre-configured. In these notebooks, a global `spark` object is automatically initialized and ready to use. Note that Athena actually has two engines: a Trino-based SQL query engine and a Spark engine. The `spark` object and Spark SQL exist only in Athena's Spark notebooks; ordinary Athena Query runs Trino-dialect SQL, and the two dialects are not interchangeable. The examples below were debugged in an Athena Spark notebook.

### Connecting to Databases and Tables

If you are running within AWS Athena, you can query registered tables directly. For example, if you have a database `my_db` and a table `my_table` in your data catalog, you can run:

```python
spark.sql("use my_db")  # Open the database named my_db
spark.sql(              # Call SQL statement to query the contents of my_table
    """
    SELECT *
    FROM my_table 
    """
).show()                # Call the show method to print the data in the table

```

The `sql()` method executes SQL queries, while `.show()` prints the resulting DataFrame. By default, `.show()` displays the first 20 rows. You can display more rows by passing an integer, such as `.show(30)`.

Under the hood, AWS databases store data in Amazon S3. Instead of defining formal table catalogs, you can read files directly from S3 paths. For example, to read a dataset stored in the optimized Parquet format:

```python
df = spark.read.parquet("s3://my_bucket/my_db/my_table/")

```

If you are running Spark locally or on-premise, you can load tables from a relational database using Spark's JDBC reader. You must specify the database URL, driver class, and access credentials:

```python
# Database connection parameters
jdbc_url = "jdbc:mysql://my_database_host:port/database_name"
connection_properties = {
    "user": "my_database_username",
    "password": "my_database_password",
    "driver": "com.mysql.jdbc.Driver"
}

# Read database table
df = spark.read.jdbc(url=jdbc_url, table="my_table_name", properties=connection_properties)

```

## Spark SQL vs. DataFrame API

PySpark code can be written in two distinct styles: using raw SQL queries with Spark SQL, or using Pythonic method calls with the DataFrame API. Let's compare these approaches using a simple example. Suppose we have two datasets: `student_info` (student metadata) and `quiz_score` (exam results). We want to join them on student ID to retrieve student names and their respective scores.

The program written with Spark SQL statements is as follows:

```python
spark.sql("""
    SELECT student_info.name, quiz_score.score
    FROM student_info
    JOIN quiz_score
    ON student_info.student_id = quiz_score.student_id
""").show()

```

The code implementing the same functionality using the PySpark API is as follows:

```python
student_info.join(
    quiz_score, student_info.student_id == quiz_score.student_id
).select(
    student_info.name, quiz_score.score
).show()

```

SQL is direct and quick to write if you know it; the DataFrame API is more flexible for building queries programmatically. But clear up a common misconception: Spark does not "translate SQL into API calls" before running it, and API-written programs are not inherently better optimized. SQL and the DataFrame API both feed the same Catalyst optimizer and produce equivalent execution plans, with no systematic performance difference. The choice is purely about readability and maintainability. Nor should you expect Spark SQL to run unchanged in Athena Query: Athena's SQL engine speaks the Trino dialect, which is not interchangeable with Spark SQL.

## Common DataFrame Operations

If you are familiar with SQL, transitioning to the DataFrame API is straightforward. Almost every SQL clause has a corresponding DataFrame method. Here are the most common operations:

### Selecting Columns

The `.select()` method projects specific columns from a DataFrame, equivalent to the `SELECT` clause in SQL:

```python
selected_data = df.select("name", "age")
selected_data.show()

```

### Filtering Data

The `.filter()` and `.where()` methods are aliases and perform identical conditional filtering, equivalent to the SQL `WHERE` clause:

```python
filtered_data = df.filter(df["age"] > 30)
# Or filtered_data = df.where(df["age"] > 30)
filtered_data.show()

```

### Data Transformations

You can apply transformations and rename columns during selection using functions and column aliases:

```python
from pyspark.sql import functions as F

transformed_data = df.select("name", "age", (F.col("age") + 10).alias("age_plus_ten"))
transformed_data.show()

```

### Joining Tables

Joins combine columns from two DataFrames based on a matching key. PySpark supports all standard join types:

* Inner Join (JOIN): Returns only the rows where the join keys match in both tables
* Left Outer Join (LEFT OUTER JOIN): Returns all rows from the left table, even if there are no matching rows in the right table. If there is no match in the right table, the right table's columns will return null
* Right Outer Join (RIGHT OUTER JOIN): Returns all rows from the right table, even if there are no matching rows in the left table
* Full Outer Join (FULL OUTER JOIN): Returns all rows from both tables. If there is no match on one side, the columns on that side will return null
* Cross Join (CROSS JOIN): Returns the Cartesian product of both tables, with each row from the left table combined with every row from the right table

For example, to perform an inner join on the `id` column:

```python
inner_join_df = df1.join(df2, df1.id == df2.id, how='inner')
inner_join_df.show()

```

### Basic Aggregation Operations

The `.groupBy()` method groups rows by one or more columns so you can calculate group-level metrics using aggregation functions (e.g., `count`, `sum`, `avg`, `max`):

```python
from pyspark.sql import functions as F

# Group by department and calculate average salary
department_avg = df.groupBy("department").agg(F.avg("salary").alias("avg_salary"))
department_avg.show()

# Multi-column aggregation: calculate total employees and max salary per department
department_stats = df.groupBy("department") \
                     .agg(F.count("*").alias("total_employees"),
                          F.max("salary").alias("max_salary"))
department_stats.show()

```

The equivalent SQL query is often more concise for complex aggregations:

```python
spark.sql("""
    SELECT department, 
           AVG(salary) AS avg_salary,
           COUNT(*) AS total_employees,
           MAX(salary) AS max_salary
    FROM employees
    GROUP BY department
""").show()

```

### Window Functions

Window functions calculate values across a partition of rows associated with the current row, without collapsing the dataset. They are ideal for ranking, cumulative sums, and moving averages:

```python
from pyspark.sql.window import Window

# Define window: partition by department and order by salary descending
window_spec = Window.partitionBy("department").orderBy(F.desc("salary"))

# Calculate salary rank within department
ranked_df = df.withColumn("rank", F.rank().over(window_spec))
ranked_df.show()

# Calculate cumulative salary (adjust window range from first row to current row)
cumulative_window = window_spec.rowsBetween(Window.unboundedPreceding, Window.currentRow)
cumulative_df = df.withColumn("cumulative_salary", F.sum("salary").over(cumulative_window))
cumulative_df.show()

```

The equivalent SQL syntax uses the standard `OVER` clause:

```python
spark.sql("""
    SELECT department, 
           salary,
           RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rank,
           SUM(salary) OVER (PARTITION BY department ORDER BY salary DESC 
                             ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cumulative_salary
    FROM employees
""").show()

```

### Exploding Arrays

The `explode()` function transforms a column containing arrays into individual rows, flattening the dataset while repeating the values of non-array columns:

```python
from pyspark.sql import Row
from pyspark.sql.functions import explode

# Create a DataFrame with an array-type column
data = [Row(name="Alice", items=["apple", "banana", "orange"]),
        Row(name="Bob", items=["watermelon", "peach"])]
df = spark.createDataFrame(data)
df.show()

```

Running the above program will show the data in df:

```
+-----+-----------------------+
| name|                  items|
+-----+-----------------------+
|Alice|[apple, banana, orange]|
| Bob |    [watermelon, peach]|
+-----+-----------------------+

```

Applying `explode()` on the `items` column yields:

```python
exploded_df = df.select(df.name, explode(df.items).alias("item"))
exploded_df.show()

```

The exploded result is as follows:

```
+-----+----------+
| name|      item|
+-----+----------+
|Alice|     apple|
|Alice|    banana|
|Alice|    orange|
| Bob |watermelon|
| Bob |     peach|
+-----+----------+

```

### Data Sorting and Deduplication

Sorting and removing duplicates are fundamental to data preparation:

```python
# Sort by multiple columns: first by department ascending, then by salary descending
sorted_df = df.orderBy(F.asc("department"), F.desc("salary"))

# Remove duplicate records (all columns identical)
distinct_df = df.distinct()

# Deduplicate by specific column
deduplicated_df = df.dropDuplicates(["employee_id"])

```

## User-Defined Functions

Get the order right first: PySpark's and SQL's built-in functions are extensive, and **UDFs (User-Defined Functions) should be a last resort, not a routine weapon**. A Python UDF serializes data row by row and bypasses the Catalyst optimizer, often costing an order of magnitude in performance; if built-in functions can express it, do not write a UDF. When custom logic is truly needed, prefer Arrow-based `pandas_udf`, which moves data in batches. The small example below demonstrates the mechanics so you recognize a UDF — not to encourage everyday use.

For example, suppose you want to reverse a full name into `LastName·FirstName` form. Built-in functions such as `split` and `concat_ws` can already do this; purely for demonstration, we will use a UDF instead, wrapping a standard Python function with the `@udf` decorator. (See the [decorator](decorator.md) chapter for details on decorators).

Below is the demonstration code for implementing this functionality:

```python
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType
from pyspark.sql.functions import initcap

columns = ["id", "name"]
data = [("1", "john jones"), ("2", "tracey smith"), ("3", "AMY sanders")]
df = spark.createDataFrame(data=data, schema=columns)

@udf(returnType=StringType())               # Using the @udf decorator requires specifying the return data type
def format_name(name):                      # First define the udf function name, then implement the specific functionality
    if not name:                            # Guard against null/empty, or the whole job crashes
        return name
    parts = name.split()
    if len(parts) < 2:                      # A single word comes back unchanged
        return name
    first_name, last_name = parts[0], parts[-1]
    return f"{last_name}·{first_name}"

# The program calls two functions on the name data: initcap capitalizes the first letter of each word, and the udf format_name adjusts the display format
df = df.withColumn("name", format_name(initcap(df["name"])))

df.show(truncate=False)

```

Running the above example yields the following result:

```
+---+------------+
|id |name        |
+---+------------+
|1  |Jones·John  |
|2  |Smith·Tracey|
|3  |Sanders·Amy |
+---+------------+

```

You can also register UDFs to make them accessible inside SQL query strings:

```python
# Register the plain Python function — do not double-wrap the already-decorated UDF
def format_name_py(name):
    if not name:
        return name
    parts = name.split()
    if len(parts) < 2:
        return name
    first_name, last_name = parts[0], parts[-1]
    return f"{last_name}·{first_name}"

spark.udf.register("format_name", format_name_py, StringType())

```

## Data Writing and Persistence

After processing, you can write the results back to database systems, file systems, or register them for further queries.

### Writing to a Database

Write DataFrames back to relational databases via JDBC:

```python
# Overwrite mode to write to database
df.write.mode("overwrite") \
        .jdbc(url=jdbc_url, table="processed_data", properties=connection_properties)

# Append mode (the truncate option only applies to overwrite mode, so it is removed here)
df.write.mode("append") \
        .jdbc(url=jdbc_url, table="partitioned_data", properties=connection_properties)

```

### Saving to a File System

Save DataFrames directly to cloud storage (like Amazon S3) or local filesystems in optimized formats:

```python
# Parquet format write (auto-partitioned)
df.write.partitionBy("year", "month") \
        .parquet("s3://my_bucket/analytics/output/")

# CSV format write (with compression specified)
df.write.option("compression", "gzip") \
        .csv("s3://my_bucket/csv_output/")

```

### Registering Temporary Views

For multi-step analysis, register a DataFrame as a temporary view so you can query it in subsequent SQL statements:

```python
df.createOrReplaceTempView("processed_view")

spark.sql("""
    SELECT department, MAX(salary) 
    FROM processed_view 
    GROUP BY department
""").show()

```

## Performance Optimization Tips

### Caching Data

If you query or reuse the same DataFrame multiple times, caching keeps it in memory, bypassing expensive recomputations:

```python
# Cache to memory (default storage level)
df.cache()

# Spill to disk when memory runs out (note: this level is NOT serialized)
from pyspark import StorageLevel
df.persist(StorageLevel.MEMORY_AND_DISK)

# The serialized variant is MEMORY_AND_DISK_SER: smaller, but deserialized on read
# df.persist(StorageLevel.MEMORY_AND_DISK_SER)

# Release cache
df.unpersist()

```

One more common misunderstanding: `cache()` and `persist()` are lazy. Calling them computes nothing; the data is materialized only when the first action (`show`, `count`, ...) runs. "I cached it and nothing got faster" usually means the data was never used a second time.

### Partitioning and Reshuffling

Managing partitions is crucial for optimizing parallel processing speed and network overhead. But get the order right: since Spark 3.0, Adaptive Query Execution (AQE) automatically coalesces small shuffle partitions and is on by default. Confirm AQE is doing its job before reaching for a hand-copied magic number:

```python
# Manually adjust shuffle partitions (default 200); with AQE auto-coalescing, this is a last resort
spark.conf.set("spark.sql.shuffle.partitions", "100")

# Repartition an existing DataFrame
repartitioned_df = df.repartition(100, "department")

# Write with column-based partitioning (improves subsequent query performance)
df.write.partitionBy("country") \
        .parquet("s3://my_bucket/partitioned_by_country/")

```

### Broadcast Joins

First, separate two easily confused concepts. A **broadcast variable** (`spark.sparkContext.broadcast(...)`) ships a read-only Python object to every executor — good for lookup tables and configuration. A **broadcast join** ships the entire small table to every node so the large table does not have to shuffle to align keys. The example below is the latter. It avoids shuffle cost; it does not fix data skew, which calls for salting or AQE's skew handling instead.

```python
small_df = spark.read.parquet("s3://my_bucket/small_dataset/")
broadcast_df = F.broadcast(small_df)

# Broadcast join (automatically handles tables smaller than 10MB; threshold can be adjusted via parameters)
joined_df = large_df.join(broadcast_df, "key_column")

```

## Debugging and Error Handling

### Execution Plan Analysis

Inspect the execution plan using `.explain()` to diagnose bottlenecks and ensure Spark is optimizing your queries correctly:

```python
df.groupBy("department").count().explain(extended=True)

```

The output will show detailed information such as the logical plan and physical plan, helping to identify performance bottlenecks.

### Exception Handling

Because Spark jobs run on a distributed cluster, catch exceptions and log failures explicitly using standard Python logging libraries:

```python
import logging
logging.basicConfig(level=logging.INFO)

try:
    df.write.parquet("s3://my_bucket/output/")
except Exception as e:
    logging.error(f"写入失败: {str(e)}")
    # Perform rollback or retry logic

```
